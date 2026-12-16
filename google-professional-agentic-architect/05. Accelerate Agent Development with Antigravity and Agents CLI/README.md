# ⚡🛠️ 05. Accelerate Agent Development with Antigravity and Agents CLI

How to build ADK 2.0 agents locally with **Antigravity** (Google's agentic IDE) and **agents-cli** (the lifecycle toolchain and its skills): working as the **architect** in a vibecoding loop, writing **spec-driven** blueprints with **Gherkin** scenarios, installing and maintaining the **seven ADK skills**, and running the local loop of **scaffold → install → build → lint → test → evaluate**. The running example is an **ambient expense-report agent** that auto-approves small expenses in code, sends larger ones to an LLM reviewer, screens for PII and prompt injection before the model, and pauses for human approval.

---

## 📚 **Lessons**

| # | Lesson | What it covers | Quiz |
|---|--------|----------------|------|
| 5.1 | [Antigravity and agents-cli in the ADK development workflow](5.1.%20Antigravity%20and%20agents-cli%20in%20the%20ADK%20development%20workflow.md) | Vibecoding and the architect role, SDD and Gherkin, Antigravity surfaces and artifacts, agents-cli setup and skills, session-start pattern, the local development loop, evaluation | 6 questions |

The lesson has three parts: **the workflow** (Antigravity + agents-cli), **setup** (prerequisites, auth, skills, session start), and **the local development loop** (scaffold to evaluate).

---

## 🎯 **After this chapter you should be able to**

- Explain how Antigravity and agents-cli divide the work, and why the skills matter for ADK 2.0.
- Write architectural prompts that are specific, behavioral, and explicit about boundaries.
- Write a spec with technical design, background, pinned versions, and Gherkin scenarios.
- Install, verify, update, and pin agents-cli and its seven skills.
- Start every build session with the session-start pattern.
- Scaffold, structure, test, lint, and evaluate an ADK project locally.

---

## 🧰 **Command cheat sheet**

| Command | What it does |
|---------|--------------|
| `uvx google-agents-cli setup` | Verify credentials, install agents-cli, download the seven skills to `~/.agents/skills/` |
| `agents-cli --version` / `agents-cli info` | Verify the install and list detected skills |
| `agents-cli scaffold create <name> --prototype --yes` | Scaffold the minimal ADK template with all defaults |
| `agents-cli install` | `uv sync` the pinned dependencies (rerun when dependencies change) |
| `agents-cli scaffold enhance --deployment-target cloud_run` | Add a deployment target without touching `app/agent.py` |
| `agents-cli playground` | Local dev UI with chat, execution trace, and hot reload |
| `agents-cli run '<prompt>'` | Single-turn smoke test from the terminal |
| `agents-cli lint` | Ruff checks |
| `agents-cli eval generate` → `agents-cli eval grade` | Capture traces, then score them (`eval run` chains both) |
| `agents-cli deploy` | Package and deploy to Cloud Run or Agent Runtime |
| `agents-cli update` / `uv tool upgrade google-agents-cli` | Update the skills / the binary (then restart your coding agent) |

---

## 🔢 **Numbers worth remembering**

| Value | What |
|-------|------|
| **3** | Vibecoding loop: Describe, Delegate, Direct |
| **4** | Spec elements: technical design, background, visual aids and versions, scenarios |
| **7** | agents-cli skills installed into `~/.agents/skills/` |
| **7** | Steps in the ADK development loop (this chapter covers 1–6) |
| **40+** | Other products that read agentskills.io-format skills |
| **3.11+ / 18+** | Minimum Python / Node.js versions |
| **$100** | Expense routing threshold: below auto-approves in code, at or above goes to the LLM and a human |
| **5** | Minimum scenario types in the baseline eval dataset |
| **5–10** | Eval iterations before scores usually stabilize |
| **5.0** | Target mean score on every metric before deployment |
| **8080** | Local port for the playground and trigger endpoint |

---

## 🧭 **Study legend**

- `> 📌` — a testable fact; know it cold.
- `> ⚠️` — a gotcha or an inconsistency in the source.
- `> 📝` — a correction made to the source, with the reason.
- `> 💬` — an example prompt from the course.
- **🧠 Quick recall** — cover the answer in parentheses and test yourself.
- **📝 Quiz** — the chapter's knowledge check; click **💡 Reveal Answer** after choosing.

---

>  ⬅️ [Previous: 4.3. Supervise agent development](../04.%20Agentic%20Engineering%20-%20Build%20and%20Ship/4.3.%20Supervise%20agent%20development.md) | ➡️ [Next: 5.1. Antigravity and agents-cli in the ADK development workflow](5.1.%20Antigravity%20and%20agents-cli%20in%20the%20ADK%20development%20workflow.md)

---
