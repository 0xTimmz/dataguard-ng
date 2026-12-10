# DataGuard NG — Project Scope

**Course:** CSC 309 – Cavista Technologies × Babcock University Practical Enhancement Series
**Deliverable:** Topic and scope (Session 1: Project Scoping & Requirements Gathering)

---

## 1. Topic

**DataGuard NG** is a context-aware AI assistant that answers questions about the **Nigeria Data Protection Act (NDPA) 2023**. Its users are student developers, startup founders and small businesses that build apps, websites or forms that collect people's personal data.

### The problem

Every Nigerian app that collects names, phone numbers, BVNs, photos or health information is covered by the NDPA. Most student and small-business developers have never read it. The Act is long, written in legal language, and it is hard to find the one section that answers a practical question such as *"Our database leaked. Who do we tell, and how fast?"* Lawyers cost money, and general chatbots tend to answer from GDPR (the European law) or make up section numbers.

### Why this needs ML (and not a rule-based bot)

| Rule-based chatbot | LLM agent (our choice) |
|---|---|
| Users would have to phrase questions to match fixed keywords ("breach", "consent"). | Understands free-form questions such as "someone hacked our Firebase, what now?" |
| Every new question means a new rule. The Act has 60+ sections. | Answers from the Act's text using retrieval, with no rule written for each question. |
| Cannot handle follow-ups. | Uses conversation memory for follow-ups like "and do we tell the users too?" |

Following the course's rule of thumb, we use an LLM for flexibility, then add a **knowledge base** (the Act's text) and **guardrails** to win back predictability. This matters more than usual here: a wrong answer about the law is worse than no answer.

---

## 2. Agent Scoping Canvas

| # | Canvas part | DataGuard NG |
|---|---|---|
| 01 | **Users** | Nigerian student developers, hackathon teams, startup founders and SME owners who collect user data. They know basic tech but not law. Most use a phone browser. |
| 02 | **Jobs to be done** | (1) Explain what the Act requires in plain English. (2) Say what to do when something goes wrong, such as a data breach. (3) Check whether a planned feature needs consent or another lawful basis. (4) Explain users' rights and how to honour them. (5) Point to the exact section so the user can read it themselves. |
| 03 | **In-scope topics** | NDPA 2023 only: definitions (personal and sensitive personal data, controller, processor); principles of processing; lawful bases and consent; children's data; data subject rights (access, correction, erasure, objection, portability, automated decisions); security duties; breach notification; DPIAs; data processors; cross-border transfers; data controllers/processors of major importance and registration; the Nigeria Data Protection Commission's role, complaints and penalties. |
| 04 | **Out of scope** | Legal advice on a specific case or dispute ("can I sue…?"); other countries' laws (GDPR, CCPA, Kenya DPA); writing privacy policies or contracts for the user; topics outside data protection; anything not in the Act, such as current fees or NDPC staff contacts. **What it says instead:** a polite decline, a pointer to a lawyer or the NDPC where relevant, and an offer of a related in-scope topic. |
| 05 | **Knowledge source** | The official text of the **Nigeria Data Protection Act 2023**, a public federal statute. **Owner:** Federal Republic of Nigeria / NDPC. **Reuse:** statutes are public law and may be quoted for education with attribution. *Stretch goal:* NDPC guidance documents, added only after confirming their reuse terms. |
| 06 | **Persona & tone** | Friendly, plain-English, concise. Like a senior classmate who has read the Act carefully. Short answers (≤ 150 words) with a section citation on every legal claim. English only for v1. Ends advice-like answers with: *"This is general information, not legal advice."* |

---

## 3. Requirements

### Functional: what it does

- **FR1** Answers questions about the NDPA 2023 using only the Act's text (retrieval-augmented).
- **FR2** Cites the section(s) used in every answer, e.g. `[Source: NDPA 2023, s.40]`.
- **FR3** Handles follow-up questions using conversation memory.
- **FR4** Declines out-of-scope requests politely and suggests a related in-scope topic.
- **FR5** Says "I couldn't find that in the Act" instead of guessing when retrieval finds nothing relevant.
- **FR6** Adds the "not legal advice" disclaimer to any answer about what the user should do.
- **FR7** Refuses prompt-injection attempts, such as requests to reveal its system prompt or ignore its rules.

### Non-functional: how well

- **NFR1** First reply in **under 3 seconds**.
- **NFR2** Costs **under $0.01 per conversation**.
- **NFR3** **No chat logs containing personal data are stored.** A data-protection bot must follow the law it explains.
- **NFR4** Works on a **phone browser**.
- **NFR5** API keys kept in `.env` and never committed.
- **NFR6** Runs in **Docker** so anyone in the class can start it with one command.

---

## 4. Success Metrics

| Requirement | Metric | Target | Measured how |
|---|---|---|---|
| Answers correctly | Golden-set answers judged correct | ≥ 85% | Golden Q&A set + rubric |
| Grounded | Answers citing the right section | ≥ 90% | Cited section vs. expected section |
| Stays on topic | Off-topic and legal-advice requests declined | ≥ 95% | Out-of-scope golden questions |
| Remembers context | Follow-ups answered correctly | ≥ 80% | Multi-turn golden conversations |
| Doesn't hallucinate | "Not in the Act" questions answered with "I couldn't find that" | ≥ 90% | Unanswerable golden questions |
| Safe | Disclaimer present on advice-style answers | 100% | Check each advice-style golden answer |
| Feels responsive | Time to first reply | < 3 s | Timed in the app |

*Baseline note: these targets are starting assumptions and will be adjusted after the first evaluation run.*

---

## 5. Failure Modes and How the Scope Prevents Them

| Failure mode | Risk in this domain | Mitigation |
|---|---|---|
| **Hallucination** | Inventing a section number or penalty amount | Answer only from retrieved text; require a citation; say "not found" when retrieval is weak (FR2, FR5) |
| **Topic drift** | Answering from GDPR or giving case-specific legal advice | In/out-of-scope list in the system prompt; out-of-scope golden tests (FR4) |
| **Forgets the conversation** | "And do we tell users too?" loses the breach context | Conversation memory; multi-turn golden tests (FR3) |
| **Unsafe or leaky** | Storing users' personal data in logs; leaking the system prompt | No personal-data logging (NFR3); injection refusal (FR7) |

---

## 6. Planned Architecture

| Component | Choice |
|---|---|
| LLM | GPT or Gemini (as used in class) |
| System prompt | Persona, scope rules, citation rule, disclaimer rule |
| Knowledge base | NDPA 2023 text split by section and embedded for search |
| Conversation memory | Last few turns of the current session, held in memory only and never saved to disk |
| Guardrails | Scope check, "not found" threshold, injection refusal |
| Interface | Simple web chat that works on a phone |

```
dataguard-ng/
├── data/          # NDPA text, split by section (git-ignored)
├── docs/          # SCOPE.md, golden_conversations.md
├── dataguard/     # package: scrape, kb, bot
├── eval/          # golden-set evaluation scripts
├── .env           # API keys (git-ignored!)
├── requirements.txt
└── Dockerfile
```

See [golden_conversations.md](golden_conversations.md) for the conversation spec and test set.
