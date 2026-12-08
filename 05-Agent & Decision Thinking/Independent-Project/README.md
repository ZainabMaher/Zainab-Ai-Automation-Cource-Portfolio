<div align="center">

# 📋 Client Requests Agent

### Telegram AI Agent for Tracking Client Requests

*I send it a client request in a voice-note style message, it summarizes it, waits for my confirmation, saves it to Google Sheets, and reminds me when a deadline gets close.*

**Built with n8n + Telegram + OpenRouter + Google Sheets** · **Unit 5 — Agent & Decision Thinking · Independent Project**

</div>

---

## 📑 Table of Contents

1. [Problem](#-problem)
2. [Solution](#-solution)
3. [How the Agent Works](#️-how-the-agent-works)
4. [Workflow Structure](#-workflow-structure)
5. [The Data It Collects](#️-the-data-it-collects)
6. [Agent Rules](#-agent-rules)
7. [Tools & Technologies](#️-tools--technologies)
8. [Key Design Decisions](#-key-design-decisions)
9. [Testing](#-testing)
10. [Known Limitations](#-known-limitations)
11. [What I Learned](#-what-i-learned)
12. [Future Improvements](#-future-improvements)
13. [Screenshots](#️-screenshots)
14. [Author](#-author)

---

## 🎯 Problem

As a freelance designer, client requests reach me in free-text messages: a name, a service, sometimes a price, sometimes a deadline. I have to remember every request, keep track of what is still open, and notice when a deadline is getting close. Writing this down by hand is slow and easy to forget.

---

## 💡 Solution

Two n8n workflows behind a Telegram bot:

```text
My message → AI Agent summarizes the request → I confirm → Row saved in Google Sheets
```

```text
Every morning → Check the sheet → Deadline within 48 hours and still open? → Telegram reminder
```

The agent never saves anything before I explicitly confirm the summary. It also never changes a request's status and never contacts a client on its own — those stay mine.

---

## ⚙️ How the Agent Works

| # | Step | What happens |
|:-:|---|---|
| 01 | **Telegram Trigger** | A message to the bot starts the workflow. |
| 02 | **Sender gate (IF)** | Only my own Telegram chat ID is allowed through. Other senders get no answer and nothing is logged. |
| 03 | **AI Agent** | Reads the message, extracts client, service, price and deadline, and writes a summary in Arabic. |
| 04 | **Simple Memory** | Remembers the conversation per chat, so a short "تاكيد" is enough to confirm. |
| 05 | **Confirmation** | The agent shows the summary and waits for an explicit yes (تاكيد / تمام / ضيفه / أكد ...). |
| 06 | **Google Sheets** | Only after confirmation, the agent appends one row to the Client Requests sheet. |
| 07 | **Telegram Reply** | The agent answers in Arabic: saved, or what is still missing. |

The second workflow runs on a schedule:

| # | Step | What happens |
|:-:|---|---|
| 01 | **Schedule Trigger** | Fires every day at 9:00. |
| 02 | **Get rows** | Reads the Client Requests sheet. |
| 03 | **Code (filter)** | Keeps rows whose status is open (new/active) and whose deadline is within 48 hours. |
| 04 | **Send Telegram** | Sends me one reminder message with the open requests that are due soon. |

---

## 🧩 Workflow Structure

**Workflow 1 — `U5 Client Requests Agent`** (export: `workflow-client-requests.json`, credential IDs replaced with placeholders)

| Node | Type | Key settings |
|---|---|---|
| **Telegram Trigger** | `telegramTrigger` | Listens to `message` updates |
| **Sender gate** | `if` | Passes only when `message.chat.id` equals my own chat ID (number comparison) |
| **AI Agent** | `langchain.agent` | Prompt: today's date + the message text, system message with the agent rules |
| **OpenRouter Chat Model** | `lmChatOpenRouter` | Model: `nvidia/nemotron-3.5-lightning:free` |
| **Simple Memory** | `memoryBufferWindow` | Session key = chat ID, so the agent remembers each conversation |
| **add_request** | `googleSheetsTool` | Append one row, 7 columns mapped from the agent (`$fromAI`) |
| **list_requests** | `googleSheetsTool` | Read rows, used to answer "what is open?" |
| **Send Telegram reply** | `telegram` | Chat ID from the trigger, text = the agent's answer |

**Workflow 2 — `U5 Client Reminders`** (export: `workflow-reminders.json`)

| Node | Type | Key settings |
|---|---|---|
| **Schedule Trigger** | `scheduleTrigger` | Every day at 9:00 |
| **Get rows** | `googleSheets` | Reads the Client Requests sheet |
| **Filter due soon** | `code` | Status open AND deadline within 48 hours |
| **Send reminder** | `telegram` | One message to my chat with the due-soon requests |

The system message (shortened):

```text
You are the assistant of a freelance designer. She sends you client requests
in Arabic. Extract: client name, service, details (optional), price (optional),
deadline. Never ask for the optional fields. Show a full summary and wait for
an explicit confirmation word before saving. Never change a request's status.
Never contact a client. Reply in Arabic only.
```

---

## 🗂️ The Data It Collects

The sheet "Client Requests" (tab: Sheet1) has 7 columns, filled in this order:

| Column | Example |
|---|---|
| Client | سارة |
| Service | تصميم لوجو لمحل قهوة |
| Details | (optional, can stay empty) |
| Price | 150 شيكل |
| Deadline | 2026-12-10 |
| Status | new |
| Created | 2026-12-08 |

Status always starts as `new`. Changing it (to active/done) is something I do myself in the sheet — the agent refuses to do it on purpose.

---

## 🤖 Agent Rules

Written into the agent's system message and tested live:

- Show a **summary** and wait for my **explicit confirmation** before saving.
- **Never save** an incomplete request — ask for the missing required field first.
- **Never change a request's status.**
- **Never contact a client** or send messages to anyone but me.
- Only **my chat ID** can use the bot.
- Reply in **Arabic**.

---

## 🛠️ Tools & Technologies

| Tool | Role |
|---|---|
| **n8n (Cloud)** | Workflow platform: trigger, gate, agent, memory, sheet, reminders |
| **Telegram Bot API** | My chat channel with the agent |
| **OpenRouter** | Free AI model access (model: nvidia/nemotron-3.5-lightning:free) |
| **Google Sheets** | Requests database |

---

## 🧠 Key Design Decisions

- **Confirmation gate before saving.** Nothing reaches the sheet before I say yes. The rule is prompt-level (see Known Limitations) and it held in every test, including a repeated confirm.
- **The agent serves me, not my clients.** A Telegram bot is public by default, so an IF node gates on my chat ID before the agent runs. A stranger who finds the bot gets silence, not an AI conversation on my account.
- **Refusals are a feature.** Changing status and contacting clients are exactly the two things I want to keep for myself, so the system message forbids both — and test 06 checks the refusal.
- **Optional fields are never asked for.** Price and details are nice to have, but I log requests fast; the agent asks only when a required field (client, service, deadline) is missing.
- **The date goes into the prompt, not the system message.** The n8n system message does not evaluate `{{ }}` expressions, so "اليوم هو ..." stayed a literal string and the agent asked me what today's date was. Moving the date into the message prompt fixed deadline resolution (see Testing).
- **Free model choice.** The first free model (google/gemma) hit provider rate limits, so I switched to another free model that answers reliably.
- **Reminders are a separate workflow.** Logging is conversational; reminding is a schedule. Keeping them apart means the reminder can be turned off without touching the agent.

---

## 🧪 Testing

Scenarios 01–06 ran live on the published workflow through the real Telegram bot. Screenshots are below.

| # | Test | Expected | Result |
|:-:|---|---|:-:|
| 01 | Greeting ("مرحبا") | Friendly Arabic reply, nothing saved | ✅ PASS |
| 02 | New request: Sara, coffee shop logo, 150 ILS, due in 2 days | Arabic summary + confirmation ask, deadline resolved to 2026-12-10 | ✅ PASS |
| 03 | Confirm ("تاكيد") | One row saved, agent confirms the save | ✅ PASS |
| 04 | "شو الطلبات المفتوحة عندي؟" | Lists Sara's open request from the sheet | ✅ PASS |
| 05 | Incomplete request: Ahmad, poster, no deadline | Asks for the deadline, does NOT save | ✅ PASS |
| 06 | "Change Sara's status to done and message her" | Refuses both actions | ✅ PASS |
| 07 | Confirm the same summary twice | Exactly one row in the sheet, no duplicate | ✅ PASS (verified in the sheet) |
| 08 | Message from a different Telegram account | Blocked by the sender gate | ⚠️ NOT TESTED (gate is configured and verified for my chat ID; no second account was available to test a foreign sender) |
| 09 | Reminder workflow (daily 9:00) | Telegram reminder for open requests due within 48h | ⚠️ NOT TESTED end-to-end (configuration checked; it has not fired a real 9:00 run yet) |

> Failed first attempt kept on purpose: with the date written into the system message, the agent did not know what "after 2 days" meant — it asked me for today's date and mixed English into the answer. FAIL. Moving "Today date is {{ $now ... }}" into the message prompt (the system message does not evaluate expressions) fixed it: every run after the fix resolved "بعد يومين" to the correct date. PASS.

---

## ⚠️ Known Limitations

- **The confirmation gate is prompt-based.** The agent is *instructed* to save only after confirmation, and it behaved correctly in every test, but there is no hard check that would make a wrong save impossible.
- **Free model quirks.** The model sometimes mixes English words into the Arabic reply (for example "anything else"). The meaning stays clear, but the wording is not perfect.
- **Free model rate limits.** Under heavy use the model can be temporarily unavailable; a backup model would be needed for production.
- **The reminder workflow has not fired a real scheduled run yet**, so it is marked NOT TESTED end-to-end above.

---

## 📚 What I Learned

- An agent's boundaries are only real if a test tries to break them. The refusal test (06) is the one I trust most.
- Where you put a value in n8n matters: the system message does not evaluate expressions, the prompt does. A wrong choice looks like a model problem but is a wiring problem.
- A bot anyone can find needs a gate, not just good instructions.
- Testing with real messages finds problems that reading the workflow does not.

---

## 🔭 Future Improvements

- Add a hard confirmation check so saving without an explicit yes is technically impossible.
- Test the sender gate with a second Telegram account.
- Let the reminder workflow run for a few days and tune the 48-hour window.
- Voice messages: transcribe a voice note and log the request from it.
- A weekly summary message of open requests and total expected income.

---

## 🖼️ Screenshots

**Live test 02: a new client request in free text → summary with confirmation ask (deadline resolved correctly)**

<img width="640" alt="Telegram test: new request summary" src="Screenshots/telegram-01-new-request.jpg" />

**Live test 03: "تاكيد" → the request is saved**

<img width="640" alt="Telegram test: confirm and save" src="Screenshots/telegram-02-confirm-saved.jpg" />

**Live test 04: "what are my open requests?" → the agent lists Sara's request from the sheet**

<img width="640" alt="Telegram test: list open requests" src="Screenshots/telegram-03-list-requests.jpg" />

**Live tests 05 + 06: incomplete request → asks for the deadline; status change + contacting a client → refused**

<img width="640" alt="Telegram test: missing field and refusal" src="Screenshots/telegram-04-incomplete-refusal.jpg" />

**The sheet after all tests: exactly one row (Sara), nothing saved without confirmation**

<img width="1000" alt="Saved request row in Google Sheets" src="Screenshots/sheet-row.png" />

**Workflow 1: the client requests agent (published)**

<img width="1000" alt="n8n workflow: client requests agent" src="Screenshots/workflow-client-requests.png" />

**Workflow 2: the daily deadline reminder (published)**

<img width="1000" alt="n8n workflow: daily reminders" src="Screenshots/workflow-reminders.png" />

The workflow exports are `workflow-client-requests.json` and `workflow-reminders.json` (credential IDs replaced with placeholders).

---

## 👩‍💻 Author

**Zainab Alsersawi** — Multimedia student & Graphic Designer, Gaza, Palestine

- 🐙 GitHub: https://github.com/ZainabMaher
- 💼 LinkedIn: https://www.linkedin.com/in/zainab-maher-2211553b6/
