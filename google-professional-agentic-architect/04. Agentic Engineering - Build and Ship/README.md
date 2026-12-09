# 🏗️🚀 04. Agentic Engineering - Build and Ship

How to build and ship an agent when an **AI coding agent** writes the code: the shift to supervised autonomy, the anatomy of an agent and its repository, the **six-step lifecycle**, the **Agents CLI + agent skills + ADK** toolkit, and the three turns where you take the wheel — **Plan**, **Evaluate**, and **Observe**. The running case is **Cymbal Outdoor**'s promotional campaign agent, built by Tomo (tech lead) with Clara (Google AI consultant).

---

## 📚 **Lessons**

| # | Lesson | What it covers | Quiz |
|---|--------|----------------|------|
| 4.1 | [Explore agent fundamentals](4.1.%20Explore%20agent%20fundamentals.md) | Three eras of AI engineering, three agentic principles, four building blocks, the ReAct loop, repository structure | — |
| 4.2 | [Navigate the agentic lifecycle](4.2.%20Navigate%20the%20agentic%20lifecycle.md) | The six-step loop, the supervision boundary, the toolkit trio, Agents CLI commands and skills | — |
| 4.3 | [Supervise agent development](4.3.%20Supervise%20agent%20development.md) | Five design decisions and spec codesign, benchmarks and the self-improving loop, deploying and observing | 5 questions (whole chapter) |

---

## 🎯 **After this chapter you should be able to**

- Explain the three eras of AI engineering and the three agentic principles.
- Name an agent's four building blocks, walk through the ReAct loop, and map them to repository files.
- List the six lifecycle steps and say which are human-led and which are AI-driven.
- Describe what Agents CLI, agent skills, and ADK each do, and which command or skill belongs to each step.
- Write a spec around the five design decisions, codesign it with a coding agent, and audit it.
- Set up a benchmark with a practice loop and a held-out final exam, using code metrics and LLM judges.
- Observe production at two zoom levels and feed findings back into tests and the spec.

---

## 🔄 **The lifecycle on one page**

| Step | Owner | Command | Skill | Output |
|------|-------|---------|-------|--------|
| 1. Plan | 👤 You | — | `google-agents-cli-workflow` | `.agents-cli-spec.md` |
| 2. Scaffold | 🤖 AI | `agents-cli create` / `agents-cli scaffold create` | `google-agents-cli-scaffold` | Starter repo (incl. `GEMINI.md`, Dockerfile) |
| 3. Build | 🤖 AI | `agents-cli playground` | `google-agents-cli-adk-code` | `app/agent.py` |
| 4. Evaluate | 👤 You | `agents-cli eval run` | `google-agents-cli-eval` | Evaluation report (`results.html`) |
| 5. Deploy | 🤖 AI | `agents-cli deploy` | `google-agents-cli-deploy` | Live service on Cloud Run |
| 6. Observe | 👤 You | — | `google-agents-cli-observability` | Logs and metrics (Cloud Trace, BigQuery) → next spec |

Setup: `uvx google-agents-cli setup` installs the CLI and all bundled skills.

---

## 🔢 **Numbers worth remembering**

| Number | What |
|--------|------|
| **3** | Eras: chatbot prompting, code assistance, agentic engineering |
| **3** | Agentic principles: AI is your teammate, design is the new code, humans own the outcomes |
| **3** | Toolkit layers: Agents CLI, agent skills, ADK |
| **3** | Supervisor turns: Plan, Evaluate, Observe |
| **4** | Agent building blocks: models, tools, memory, orchestration |
| **4** | ReAct steps: Reason, Act, Observe, Resolve |
| **5** | Design decisions: goal and scope, architecture, tools and data, guardrails, success criteria |
| **6** | Lifecycle steps: Plan, Scaffold, Build, Evaluate, Deploy, Observe |
| **20% / 50 units** | Cymbal Outdoor's max discount / minimum stock for a promo |
| **50 / 100% / < 3 s** | Golden test scenarios / required policy compliance / latency target |
| **8080** | Local port of `agents-cli playground` |

---

## 🧭 **Study legend**

- `> 📌` — a testable fact; know it cold.
- `> ⚠️` — a gotcha, an easily confused pair, or a note on the source.
- `> 💬` — a quote from the course dialog.
- **🧠 Quick recall** — cover the answer in parentheses and test yourself.
- **📝 Quiz** — the chapter's knowledge check, at the end of 4.3; click **💡 Reveal Answer** after choosing.

---

>  ⬅️ [Previous: 3.4. Planning for complex tasks](../03.%20Optimize%20Agent%20Behavior/3.4.%20Planning%20for%20complex%20tasks.md) | ➡️ [Next: 4.1. Explore agent fundamentals](4.1.%20Explore%20agent%20fundamentals.md)

---
