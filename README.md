# **Unbias AI**
*Built for GirlScript Summer of Code (GSSoC) 2026 — Smartly Infra / AgentHub*

https://infra.smartlylabs.ai/agents/cmteqtzas006e04jut6liaskt

Unbias AI is a neutral, conversational AI mediator built to de-escalate interpersonal arguments. Instead of letting heated back-and-forth escalate stress, users can offload a disagreement to the agent to get an objective summary, an explanation of the unmet psychological needs on both sides, and three practical compromises.

---

## **How It Works**

* **Psychological Framework:** Grounded in clinical psychologist **Marshall Rosenberg’s Nonviolent Communication (NVC)** model—separating facts from judgments, identifying core feelings, uncovering unmet universal needs, and suggesting clear requests.
* **Agent Architecture:** Built on AgentHub (`ADVANCED V3` runtime) using a 2-step workflow (`config/workflow.json`) that gathers context via web search (`config/tools.json`) and synthesizes a structured, neutral response.
* **Ethical Guardrails:**
  * Strictly refuses to declare a "winner" or take sides.
  * Strips out hostile or blaming phrasing before analyzing the conflict.
  * Includes a clear, natural disclaimer noting it provides psychological perspective rather than licensed therapy.

---

## **Design Iteration: `v1` → `v2` → `v3` Prompt Evolution**

| Version | Focus | Key Change | Problem It Solved |
| :--- | :--- | :--- | :--- |
| **`v1`** | Initial Prototype | Analytical prompt listing cognitive biases (*confirmation bias*, *loss aversion*) and formal headings (*Psychological Breakdown*). | Established core neutrality guardrails, but sounded too clinical and textbook-like for stressed users. |
| **`v2`** | UX & Tone Overhaul | Introduced **Marshall Rosenberg’s Nonviolent Communication (NVC)** model, peer-like warmth, and simpler headings (*The Situation*, *The Psychology Behind It*, *Steps Forward*). | Lowered cognitive load and made the agent feel empathetic rather than robotic. |
| **`v3`** | Constraint Enforcement | Replaced impersonal labels (*"Party A and Party B"*) with *"each person"* and enforced a strict `You MUST explicitly write...` rule tying NVC to specific unmet needs. | Fixed output inconsistency where soft instructions caused the model to skip naming the NVC framework or sound formulaic. |

---

## **Repository Structure**

* `prompt.md` — Final `v3` system instructions and behavioral guardrails (see Git commit history for `v1` → `v2` → `v3` diffs).
* `config/workflow.json` — Two-step execution pipeline (`step-search` → `step-summarize`).
* `config/tools.json` — Tool configuration enabling `web_search` context lookup.
* `config/output-schema.json` — Response schema configuration.



<img width="1917" height="737" alt="image" src="https://github.com/user-attachments/assets/0896f5cd-c744-41d2-bf02-b9723784c194" />

<img width="1085" height="912" alt="image" src="https://github.com/user-attachments/assets/a30c5729-e06c-4cd0-b1b7-7ea633f60c96" />

<img width="1023" height="862" alt="image" src="https://github.com/user-attachments/assets/7905aae6-b5bc-4f48-9dc4-90ee74df5394" />

<img width="1053" height="832" alt="image" src="https://github.com/user-attachments/assets/5745b59e-4db4-4490-a3d7-e72244144d5c" />


