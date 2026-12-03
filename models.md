# Models

Full pricing, request limits, and model list live in the [official Go docs](https://opencode.ai/docs/console/go/). This file tracks routing decisions and budget patterns.

---

<details>
<summary><strong>Routing & models</strong> — expand</summary>

Route implementation work to DeepSeek and use GPT for planning and independent checks. Model IDs below use the OpenCode Go provider.

**Current defaults:**
- **Implementation:** DeepSeek V4.1 Flash (`opencode-go/deepseek-v4.1-flash`)
- **Planning, QA, and checking:** GPT-6 Luna (`opencode-go/gpt-6-luna`)
- **Implementation escalation:** switch the task to GPT-6 Luna if DeepSeek repeatedly misses acceptance criteria after targeted corrections.

**Model Route Quick Reference**

| Task type | Model |
|-----------|-------|
| Planning: grilling, specs, tickets, domain modeling, wayfinder | GPT-6 Luna |
| QA and checking: triage, debugging, architecture scans, code review, final whole-project QA | GPT-6 Luna |
| Prototyping and research | GPT-6 Luna |
| Implementation and TDD coding | DeepSeek V4.1 Flash; switch to GPT-6 Luna if it repeatedly misses acceptance criteria |
| Handoff | GPT-6 Luna |

</details>

---

## Routing feedback

Escalations are data. Track them per task type, and update the routing when: the same task type repeatedly needs escalation, a routed model gets deprecated, or another model is a better fit. Stale routing is worse than no routing. Check the [official Go docs](https://opencode.ai/docs/console/go/) for current model availability and pricing.
