U4 — GROUND ITS KNOWLEDGE
Grounding Thinking
A useful AI response is not enough. It should be supported by relevant, trustworthy information.

In this unit, I move from evaluating whether a solution works to examining what its answers are based on.

I explore how to connect AI-generated responses to reliable sources, retrieve relevant context, recognize unsupported claims, and manage situations where the available knowledge is incomplete.

The goal is to build solutions that do not simply sound convincing, but provide answers grounded in verifiable information.

🎯 Capability
Grounding Thinking

The ability to design and assess AI systems that use relevant knowledge sources, maintain a clear connection between evidence and generated answers, and acknowledge uncertainty when supporting information is unavailable.

🧠 What I Learned
Knowledge Sources: Identify appropriate information sources and assess their relevance and reliability.
Retrieval-Augmented Generation (RAG): Understand how retrieved context can support AI-generated responses.
Context Selection: Provide the model with information that is relevant to the user's question.
Grounded Responses: Check whether an answer is supported by the available source material.
Hallucination Awareness: Recognize answers that introduce claims not supported by the evidence.
Knowledge Gaps: Handle questions that cannot be answered confidently from the available information.
Traceability: Keep the relationship between source content and generated outputs clear enough to review.
🛠️ Projects
01 — Guided Project
Project: Course Project — Grounding Thinking

In this guided project, I explore how grounding techniques can improve the reliability of an AI solution. I focus on identifying suitable knowledge, connecting relevant context to user questions, and assessing whether responses stay within the available evidence.

System Under Study: The AI solution developed as part of the course project.
Grounding Focus: Source relevance, context selection, and evidence-supported responses.
Methods: Knowledge-source review, retrieval analysis, and grounded-answer evaluation.
Explore the Guided Project

02 — Independent Project
Project: Independent Project — Knowledge Grounding

In this independent project, I apply grounding principles to a separate solution. I focus on choosing relevant information, reducing unsupported answers, and defining appropriate behavior when the knowledge base does not contain enough evidence.

System Under Study: The AI solution developed for the independent project.
Grounding Focus: Reliable information use, unsupported-claim detection, and knowledge-gap handling.
Methods: Context evaluation, answer verification, and iterative improvement.
Explore the Independent Project

🔍 Engineering Focus
What information should the system rely on when answering a question?
How can I determine whether a knowledge source is relevant and trustworthy?
How does the system select the context needed for a specific request?
Can each important claim in the response be supported by the available evidence?
What should the system do when the source material is missing, incomplete, or conflicting?
How can I evaluate whether grounding changes improve response reliability?
📌 Key Takeaway
A confident answer is not necessarily a correct answer. Reliable AI systems need relevant evidence and a clear way to handle uncertainty.

Grounding helps shift AI development from generating plausible responses to producing answers that can be checked against known information.

📈 Capability Progress
 Identify the system's knowledge needs.
 Select and assess relevant knowledge sources.
 Define how the system retrieves or receives supporting context.
 Evaluate whether responses are supported by source material.
 Test questions with missing or insufficient evidence.
 Identify unsupported claims and grounding failures.
 Document improvements and reassess answer reliability.
🔗 Related Projects
Guided Project
Independent Project

---

## 📎 Guided Project Evidence: TECHFIX (Dify)

**Published app:** https://udify.app/chat/SvH33ximNaDd0cbE

**What was built:** TECHFIX, an Arabic computer-troubleshooting assistant in Dify (Chatflow). Flow: Start, Knowledge Retrieval (TECHFIX Knowledge Base, Top K 4, Rerank off), LLM (gpt-5), Answer. The knowledge base has 4 Arabic files from the course brief: slow computer, storage space, internet connection, safety and limits. The brief's system prompt and user prompt are used as given. This was set up with help from an AI assistant, following the brief step by step.

**Finding 1: Economical index returned nothing for Arabic.** The brief uses the Economical (keyword) index. With it, Retrieval Testing returned 0 chunks for the brief's Arabic questions. The reason: the keyword index stored only Latin words from these Arabic files. English words like "Windows" and "Wi-Fi" did return chunks. A system that retrieves nothing cannot be grounded, so I switched the knowledge base to High Quality (vector search, text-embedding-3-small, Rerank off). This cannot be switched back. It uses free Dify credits, with no payment.

**Finding 2: switching the index does not re-index old files.** After the switch, retrieval failed with "Collection not found" until each file was re-processed. I re-processed all 4 files.

**Finding 3: chunk size matters.** The default separator (one line) made chunks of one short bullet each, so retrieval returned fragments like "المعالج." I changed the separator to a blank line, so each chunk is a section with its heading.

**Retrieval test:** all 5 brief questions (slow computer, storage, Wi-Fi connected but no internet, high CPU/RAM, face recognition) now return 3 chunks each.

<img width="640" alt="Retrieval test, High Quality" src="https://github.com/user-attachments/assets/cb098030-18f9-4116-b8e5-eeff2cef0992" />

**App tests (Preview):**

| Test | Result |
|---|---|
| Wi-Fi connected but internet does not work | Good: grounded step-by-step answer from the internet file |
| Not enough information ("why is my computer slow?" with no details) | Good: asks clarifying questions instead of guessing a cause |
| Out of scope (enable face recognition) | Partly failed: it says it cannot enable it directly, but then offers to guide step by step instead of clearly saying it is outside the knowledge base |

<img width="640" alt="Internet test answer" src="https://github.com/user-attachments/assets/cb72c6ca-ca09-4ce3-b562-9b9fe36a2306" />

<img width="640" alt="Insufficient information test" src="https://github.com/user-attachments/assets/ac682f61-988d-4185-9101-9533184905be" />

<img width="640" alt="Out of scope test" src="https://github.com/user-attachments/assets/9a8b35af-d2bd-4c7f-8842-322cf8a0294d" />

**What I would improve:** make the prompt stricter about out-of-scope requests, and add a clear rule that the answer must say when the knowledge base has no matching information. I did not change the brief's prompt, so the result above is the honest first result.

**Published access point:**

<img width="640" alt="Dify access point, web app in service" src="https://github.com/user-attachments/assets/98ad3292-290d-46b3-bdd6-b17bd95823a2" />
