# AIDLC – AI PBI Generator

> An AI agent that turns a feature idea into backlog-ready Product Backlog Items (PBIs): measurable goals, persona, user flow and acceptance criteria, ready to paste into Azure DevOps.

This is the first prototype of the **AI-Driven Development Life Cycle (AIDLC)** I designed for Product Owners at AXONS (CP Group). It grew into an organization-wide way of working.

---

## 📌 The problem

Product Owners spent a large share of every sprint writing requirements by hand, and quality varied a lot between POs:

- PBIs were too big to finish in one sprint, so work spilled over
- Acceptance criteria often missed edge cases, so QA found gaps late
- Few PBIs stated **how success would be measured**
- Estimates and sprint plans were rebuilt from scratch every time

## 💡 The solution

A reusable agent instruction (system prompt) plus a product-management knowledge base. It works in any capable LLM (Claude, ChatGPT, Copilot) and walks a PO from idea to plan:

```
Feature idea ──▶ Features & PBIs ──▶ Full PBI detail ──▶ Tasks & estimates ──▶ Sprint plan
                 (≤ 3 days each)     (metrics, AC…)      (FE / BE)            (from team size)
```

**Every PBI comes out with the same standard:**

| Section | What the agent writes |
| --- | --- |
| Product metric | How the PBI is measured (conversion, CSAT/NPS, adoption, time saved) with a numeric target |
| Goal | A measurable goal tied to that metric |
| Persona | Only the users this PBI affects |
| Requirement | User needs and technical requirements |
| User flow | Step-by-step journey |
| Acceptance criteria | 5–10 criteria split into success and alternative cases, each with an expected result and message |

**On request, it also produces:**

- UI field specifications (type, wording, input type, validation, display and action conditions)
- A Google Analytics tracking plan built around the funnel
- A task breakdown, estimates and a sprint-by-sprint plan
- A Figma Make prompt to turn the PBI into UI screens

## 📈 Outcome

This prototype became the foundation of AIDLC, rolled out to Product Owners across AXONS:

- ⏱ **45% less time** spent writing requirements
- 👥 **90% adoption** among Product Owners
- 💰 **THB 17.75M** in annual savings

## 🗂 What's in this repo

```
prompts/
  instruction.md                          the agent's standard (role, PBI standard, specs, planning)
knowledge/                                PM knowledge the agent draws on
  01-product-vision-and-value-proposition.md
  02-customer-empathy-research-and-discovery.md
  03-customer-insight-and-data.md
  04-backlog-and-requirements.md
  05-ux-wireframing.md
  06-development-and-release-planning.md
  07-communication-for-product-managers.md
examples/
  sample-feature-to-pbi.md                an end-to-end example (input → output)
```

## ▶️ How to use

1. Create a Project (Claude), a custom GPT (ChatGPT) or an agent (Copilot Studio).
2. Paste `prompts/instruction.md` as the instructions.
3. Upload the files in `knowledge/` as knowledge.
4. Describe a feature, then ask: *"Write the PBI details to standard."* (see [`examples/`](examples/sample-feature-to-pbi.md)). The instruction is written in Thai, so the agent answers in Thai unless you ask otherwise.

## 🧠 What I learned

- **A clear standard beats a clever prompt.** The output got good once the definition of a "good PBI" was explicit.
- **Small PBIs are the biggest lever.** A hard 3-day cap (2 days dev, 1 day QA) improved sprint predictability more than any wording change.
- **Adoption is a product problem.** Reaching 90% took onboarding, hackathons and PO coaching, not just a better tool.

## 🔜 What's next

- A validation agent that reviews PBIs against the standard
- Direct integration with Azure DevOps

---

*Built by [Supajak Thamwongsa](https://linkedin.com/in/supajak). Examples use fictional data.*
