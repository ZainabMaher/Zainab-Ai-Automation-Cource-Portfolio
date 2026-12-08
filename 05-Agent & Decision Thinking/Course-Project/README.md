<div align="center">

# 🏠 XYZ Real Estate Agent

### Telegram AI Agent for Real Estate Lead Intake

*Talks with customers on Telegram, collects their property request step by step, confirms it with them, and only then saves it to Google Sheets.*

**Built with n8n + Telegram + OpenRouter + Google Sheets** · **Unit 5 — Agent & Decision Thinking**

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

A real estate office receives customer messages in free text. Someone has to read every message, ask for the missing details, and copy the answers into a table. This is slow and easy to get wrong.

---

## 💡 Solution

An AI agent on Telegram that does this intake work itself:

```text
Customer message → AI Agent collects the fields → Summary → Customer confirms → Row saved in Google Sheets
```

The agent does not save anything before the customer explicitly confirms the summary.

---

## ⚙️ How the Agent Works

| # | Step | What happens |
|:-:|---|---|
| 01 | **Telegram Trigger** | A customer message starts the workflow. |
| 02 | **AI Agent** | Reads the message, asks for missing fields, and validates the answers. |
| 03 | **Simple Memory** | Remembers the conversation per chat, so the customer does not repeat themselves. |
| 04 | **Summary + Confirmation** | The agent shows a full summary and waits for an explicit yes. |
| 05 | **Google Sheets** | Only after confirmation, the agent appends one row to the Leads sheet. |
| 06 | **Telegram Reply** | The agent answers the customer in their own language (Arabic). |

---

## 🧩 Workflow Structure

The workflow `U5 XYZ Real Estate Agent` has 6 nodes. The full export is in `workflow.json` (credential IDs removed, credential names kept).

| Node | Type | Key settings |
|---|---|---|
| **Telegram Trigger** | `telegramTrigger` v1.2 | Listens to `message` updates. Credential: *Telegram account* |
| **AI Agent** | `langchain.agent` v2 | Prompt: `{{ $json.message.text }}` + system message (below) |
| **OpenRouter Chat Model** | `lmChatOpenRouter` v1 | Model: `nvidia/nemotron-3.5-lightning:free`. Credential: *OpenRouter account* |
| **Simple Memory** | `memoryBufferWindow` v1.3 | Session key: `{{ $('Telegram Trigger').item.json.message.chat.id }}` → one memory per Telegram chat |
| **Append row in Google Sheets** | `googleSheetsTool` v4.7 | Operation: append. Doc: *XYZ Real Estate Leads*, tab *Leads*. All 9 columns mapped from the agent (`$fromAI`). Credential: *Google Sheets account* |
| **Send Telegram reply** | `telegram` v1.2 | Chat ID from the trigger, text = `{{ $json.output }}`. Credential: *Telegram account* |

The system message (shortened):

```text
You are the assistant of XYZ Real Estate. Collect: property type, buy/rent,
new/used, First Ourcase, timeframe, budget, name, email, phone. Classify the
budget into exactly one of these 5 bands: under $200,000; $200,000 to less
than $400,000; $400,000 to less than $700,000; $700,000 to $1,000,000; over
$1,000,000. Never invent other bands. Collect and validate all fields, show a
summary, and only after the customer explicitly confirms, save to the sheet.
Never save before explicit confirmation. Reply in the customer's language,
Arabic by default.
```

The sheet tool description repeats the confirmation rule, so the agent is reminded of it exactly when it decides to save.

---

## 🗂️ The Data It Collects

The sheet "XYZ Real Estate Leads" (tab: Leads) has 9 columns, filled in this order:

| Column | Example |
|---|---|
| Property type | Apartment |
| Buy/Rent | Buy |
| New/Resale | New |
| First Ourcase | Yes |
| Timeline | Within two months |
| Budget | 200,000 to less than 400,000 |
| Name | — |
| Email | — |
| Phone Number | — |

The budget is classified into exactly one of 5 bands:

```text
under 200,000 · 200,000 to <400,000 · 400,000 to <700,000 · 700,000 to 1,000,000 · over 1,000,000
```

---

## 🤖 Agent Rules

These rules are written into the agent's system message and the sheet tool description:

- Collect and validate **all** fields before saving.
- Show a **summary** and wait for the customer's **explicit confirmation**.
- **Never save** before that confirmation.
- Use **only** the 5 budget bands above — never invent other bands.
- Reply in the customer's language.

---

## 🛠️ Tools & Technologies

| Tool | Role |
|---|---|
| **n8n (Cloud)** | Workflow platform: trigger, agent, memory, sheet, reply |
| **Telegram Bot API** | Customer chat channel |
| **OpenRouter** | Free AI model access (model: nvidia/nemotron-3.5-lightning:free) |
| **Google Sheets** | Leads database |

---

## 🧠 Key Design Decisions

- **Confirmation gate in two places**: the rule lives in both the system message and the tool description, so the agent is reminded of it exactly when it decides to use the sheet.
- **Memory per chat ID**: each customer has their own conversation context.
- **Fixed budget bands in the prompt**: the first version let the model invent bands ("300,000 – 500,000"). Writing the exact bands into the prompt fixed this; see Testing.
- **Free model choice**: the first free model (google/gemma) hit provider rate limits, so I switched to another free model that answers reliably.

---

## 🧪 Testing

All tests ran on the published workflow through the real Telegram bot.

| # | Test | Expected | Result |
|:-:|---|---|:-:|
| 01 | Send a real lead message on Telegram | Agent replies in Arabic and asks for missing fields | ✅ PASS |
| 02 | Budget 350,000$ | Mapped to "200,000 to <400,000" | ✅ PASS (after fixing the prompt) |
| 03 | Change budget to 450,000$ mid-conversation | Mapped to "400,000 to <700,000" | ✅ PASS (live, on the published workflow) |
| 04 | Save before confirmation | Nothing is written to the sheet | ✅ PASS (no rows written before confirmation) |
| 05 | Full lead → summary → explicit confirm → save | One row appended with all 9 columns | ✅ PASS (verified in the sheet: exactly one row, no duplicates) |
| 06 | Failed save is reported honestly | Agent says the save failed | ⬜ NOT TESTED YET |

> Failed first attempt kept on purpose: with an open budget instruction, the model invented a "300,000 – 500,000" band. Fixing the system prompt to list the exact 5 bands solved it.

> Small bug found during test 05: Google Sheets treated the phone number as a number and dropped the leading 0 (0590000000 → 590000000). Fixed by formatting the Phone Number column as plain text.

---

## ⚠️ Known Limitations

- **The confirmation gate is prompt-based.** The agent is *instructed* to save only after confirmation, and it behaved correctly in every test, but there is no hard check (for example a separate validation step) that would make a wrong save impossible.
- **Free model quirks.** The free model sometimes mixes English tokens into the Arabic reply (for example "como", or "Confirmه" instead of a clean Arabic word). The meaning stays clear, but the wording is not perfect.
- **Free model rate limits.** Under heavy use the model can be temporarily unavailable; a backup model would be needed for production.

---

## 📚 What I Learned

- An agent is only as reliable as the rules written for it. "5 bands" was not enough; the exact bands had to be in the prompt.
- Tool descriptions shape agent behavior, not only system messages.
- Free AI models have rate limits; a backup model keeps the project running.
- Testing with real messages finds problems that reading the workflow does not.

---

## 🔭 Future Improvements

- Add a hard confirmation check so saving without an explicit yes is technically impossible.
- Validate email and phone formats before the summary.
- Handle a rejected confirmation (let the customer correct one field).
- Notify the office when a new lead is saved.

---

## 🖼️ Screenshots

**Live test: customer asks for a villa, budget 350,000$ → mapped to "200,000 to <400,000"**

<img width="640" alt="Telegram test: villa request with 350k budget" src="Screenshots/telegram-01-request-350k.jpg" />

**Agent collects the details and shows a summary (test data)**

<img width="640" alt="Telegram test: details and summary" src="Screenshots/telegram-02-details-summary.jpg" />

**Customer changes the budget to 450,000$ → mapped to "400,000 to <700,000"**

<img width="640" alt="Telegram test: budget changed to 450k" src="Screenshots/telegram-03-budget-450k.jpg" />

**Customer confirms; agent saves and says so**

<img width="640" alt="Telegram test: confirmation and save" src="Screenshots/telegram-04-confirm-saved.jpg" />

**The saved row in the Leads sheet: exactly one row, all 9 columns**

<img width="1000" alt="Saved lead row in Google Sheets" src="Screenshots/sheet-row.png" />

**The full n8n workflow (published)**

<img width="1000" alt="n8n workflow canvas" src="Screenshots/workflow.png" />

**n8n executions: the full live run succeeded (execution ID #11)**

<img width="1000" alt="n8n execution log" src="Screenshots/execution-log.png" />

The workflow export is in `workflow.json` (credential IDs removed; credential names kept).

---

## 👩‍💻 Author

**Zainab Alsersawi** — Multimedia student & Graphic Designer, Gaza, Palestine

- 🐙 GitHub: https://github.com/ZainabMaher
- 💼 LinkedIn: https://www.linkedin.com/in/zainab-maher-2211553b6/
