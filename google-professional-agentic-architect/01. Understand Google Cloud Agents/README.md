# ☁️🤖 01. Understand Google Cloud Agents

What AI agents are, how they differ from chatbots, and which Google Cloud product fits which builder: **Gemini**, **Conversational Agents**, **CX Agent Studio**, **Gemini platform** with **ADK**, and the security and deployment options that take an agent to production. The fictional biotech company **Cymbal Labs** runs through the chapter as a recurring use case.

---

## 📚 **Lessons**

| # | Lesson | What it covers | Quiz |
|---|--------|----------------|------|
| 1.1 | [Technical Foundations](1.1.%20Technical%20Foundations.md) | Foundation models, LLMs, grounding, RAG, evolution to agents | — |
| 1.2 | [Introduction to Agents on Google Cloud](1.2.%20Introduction%20to%20Agents%20on%20Google%20Cloud.md) | Agents vs. chatbots, model/tools/memory, agent patterns, six agent categories, choosing a platform | 4 questions |
| 1.3 | [Gemini Intranet search, AI assistant, and agentic workflows](1.3.%20Gemini%20Intranet%20search,%20AI%20assistant,%20and%20agentic%20workflows.md) | Gemini's core components, agent types, the Gemini workflow, daily-work automation | 3 questions |
| 1.4 | [Conversational Agents](1.4.%20Conversational%20Agents.md) | State machine (flows, pages, routes, forms), CI/CD, generative features, playbooks | 2 questions |
| 1.5 | [Customer Experience (CX) Agent Studio](1.5.%20Customer%20Experience%20%28CX%29%20Agent%20Studio.md) | Generative-first, multi-agent, tool-rich; non-linear customer journeys | 3 questions |
| 1.6 | [Building Agents with Gemini](1.6.%20Building%20Agents%20with%20Gemini.md) | Agent garden, ADK, agent runtime, enterprise connectivity, Model Garden | 3 questions |
| 1.7 | [Agent Development Kit (ADK)](1.7.%20Agent%20Development%20Kit%20%28ADK%29.md) | ADK pillars, A2A, stateless specialists, workflow agents vs. LLM routing | 2 questions |
| 1.8 | [Security, Access Control, and Deployment](1.8.%20Security,%20Access%20Control,%20and%20Deployment.md) | Agent risks, Model Armor, AuthN/AuthZ, Agent Identity, hosting options, monitoring | 3 questions |

---

## 🎯 **After this chapter you should be able to**

- Explain what an AI agent is and how it differs from a rule-based chatbot.
- Name an agent's three components (model, tools, memory) and the basic, sub-agent, and orchestrator patterns.
- Pick the right Google Cloud platform for a given builder and use case.
- Describe the Conversational Agents state machine and its generative features.
- Explain how ADK agents communicate (A2A, MCP) and are orchestrated (workflow agents vs. LLM agent).
- Map agent risks to Google's security principles, Model Armor, and IAM controls.
- Choose a deployment target and the right monitoring tool.

---

## 🤔 **Which platform when?**

| If you need… | Use |
|--------------|-----|
| Out-of-the-box or no-code **employee productivity** agents with chat and search | **Gemini** (Agent Designer for no-code) |
| **Structured, predictable** customer service flows, voice or chat | **Conversational Agents** (formerly Dialogflow CX) |
| **Open-ended** customer conversations across steps, systems, and agents | **CX Agent Studio** (low-code, built on ADK) |
| **Full code control** over agent logic and multi-agent orchestration | **Gemini platform + ADK**, deployed on **agent runtime** |

---

## 🔢 **Numbers worth remembering**

| Number | What |
|--------|------|
| **1** | Active page at any moment in a Conversational Agents session |
| **1** | Parent per sub-agent in an ADK hierarchy |
| **3** | Agent components: model, tools, memory |
| **3** | ADK workflow agents: sequential, parallel, loop |
| **3** | ADK deployment routes: agent runtime, Cloud Run, GKE |
| **3** | Google agent security principles: human controllers, limited powers, observability |
| **4** | Conversational Agents gen AI features: data store agents, generative fallback, generators, playbooks |
| **6** | Agent categories: customer service, employee productivity, creative, code, data, security |
| **90+** | Pre-built enterprise connectors in Gemini platform |
| **800K+** | Custom APIs agents can reach (often managed in Apigee) |

---

## 🧭 **Study legend**

- `> 📌` — a testable fact; know it cold.
- `> ⚠️` — a gotcha or an easily confused pair.
- **🧠 Quick recall** — cover the answer in parentheses and test yourself.
- **📝 Quiz** — the course's knowledge check; click **💡 Reveal Answer** after choosing.
- **🎙️ Transcript** — collapsed video transcripts; the key points are summarized above each one.

---

>  ⬅️ [Previous: Google Professional Agentic Architect](../README.md) | ➡️ [Next: 1.1. Technical Foundations](1.1.%20Technical%20Foundations.md)

---
