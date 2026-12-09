# 🎛️🤖 03. Optimize Agent Behavior

How to make an ADK `LlmAgent` predictable and production-ready: write **professional instructions**, enforce **structured output** with Pydantic, **choose and configure models** (Pro vs. Flash, temperature, safety, sampling), and add **planning** for complex tasks. Every lesson follows the same arc: the problem with the default agent, the ADK parameter that solves it, and the core concepts behind it.

---

## 📚 **Lessons**

| # | Lesson | What it covers | Quiz |
|---|--------|----------------|------|
| 3.1 | [Advanced instruction writing](3.1.%20Advanced%20instruction%20writing.md) | The `instruction` parameter; identity, mission, methodology, boundaries, few-shot patterns | 2 questions |
| 3.2 | [Structured Output](3.2.%20Structured%20Output.md) | `output_schema` with Pydantic `BaseModel`, `output_key`, complex schemas | 3 questions |
| 3.3 | [Choosing and configuring models](3.3.%20Choosing%20and%20configuring%20models.md) | Pro vs. Flash, `GenerateContentConfig`, temperature ranges, safety thresholds, sampling | 3 questions |
| 3.4 | [Planning for complex tasks](3.4.%20Planning%20for%20complex%20tasks.md) | `planner`, `BuiltInPlanner`, `ThinkingConfig`, `PlanReActPlanner`, when to plan | 2 questions |

---

## 🎯 **After this chapter you should be able to**

- Write an instruction that covers core task, persona, constraints, and output format using the five patterns.
- Enforce and store structured JSON output with `output_schema` and `output_key`.
- Pick Pro or Flash for a task and tune temperature, sampling, token limits, and safety thresholds.
- Decide when an agent needs planning and configure `BuiltInPlanner` or `PlanReActPlanner`.

---

## 🧰 **`LlmAgent` parameters at a glance**

| Parameter | Lesson | What it does | Import |
|-----------|--------|--------------|--------|
| `instruction` | 3.1 | Shapes behavior: task, persona, constraints, format (string, `{key}` template, or `InstructionProvider`) | — |
| `output_schema` | 3.2 | Forces the final response to be JSON matching a Pydantic `BaseModel` **class** | `from pydantic import BaseModel, Field` |
| `output_key` | 3.2 | Saves the final response to `session.state[<key>]` | — |
| `generate_content_config` | 3.3 | Temperature, `top_p`, `top_k`, `max_output_tokens`, `thinking_config`, safety settings | `from google.genai import types` |
| `planner` *(singular)* | 3.4 | Multi-step reasoning before responding | `from google.adk.planners import BuiltInPlanner` |

---

## 🔢 **Numbers worth remembering**

| Value | What |
|-------|------|
| **4** | Elements an instruction should define: core task, personality, constraints, output format |
| **5** | Instruction patterns: identity, mission, methodology, boundaries, few-shot examples |
| **3–5** | Steps in a methodology |
| **2–3** | Common-scenario few-shot examples (plus edge cases) |
| **0.0 – 0.3** | Temperature for extraction, code, factual Q&A, JSON |
| **0.4 – 1.0** | Temperature for summarization, support, general assistance |
| **1.1 – 2.0** | Temperature for creative writing and brainstorming |
| **5** | Safety thresholds: `BLOCK_LOW_AND_ABOVE` (strictest) → `BLOCK_MEDIUM_AND_ABOVE` → `BLOCK_ONLY_HIGH` → `BLOCK_NONE` → `OFF` |
| **512 – 2048** | Typical `thinking_budget` |
| **0** | `thinking_budget` that turns thinking off |
| **4** | PlanReAct phases: PLANNING → ACTION → REASONING → FINAL_ANSWER |

---

## 🧭 **Study legend**

- `> 📌` — a testable fact; know it cold.
- `> ⚠️` — a gotcha, an easily confused pair, or a known issue in the source.
- `> 💬` — a direct quote from the ADK docs.
- **🧠 Quick recall** — cover the answer in parentheses and test yourself.
- **📝 Quiz** — the course's knowledge check; click **💡 Reveal Answer** after choosing.

---

>  ⬅️ [Previous: 2.3. Prototype - Rapid validation with Google AI tools](../02.%20Agentic%20Strategy%20-%20Discover,%20Design,%20and%20Prototype/2.3.%20Prototype%20-%20Rapid%20validation%20with%20Google%20AI%20tools.md) | ➡️ [Next: 3.1. Advanced instruction writing](3.1.%20Advanced%20instruction%20writing.md)

---
