# DocForge detection and incident response examples

Worked detection and incident response cases from the *Detection and Incident Response Handbook*, each with the documents a security team writes
for it, built with [DocForge](https://github.com/cesarcastrocuba/docforge) and its
architecture and security packs.

Every case happens in the handbook's reference retailer, Quillmere Retail Group, the same
fictitious company as the
[enterprise](https://github.com/cesarcastrocuba/docforge-enterprise-architecture),
[solutions](https://github.com/cesarcastrocuba/docforge-solutions-architecture) and
[software architecture](https://github.com/cesarcastrocuba/docforge-software-architecture)
examples, so the documents of one case are the context of the next.

The library has a case site for each of its handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and detection and response (this site).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

Seven cases, each with four documents and its own brief.

| Case | The question | Documents |
| --- | --- | --- |
| [Data theft at a distribution centre](cases/distribution-centre-theft/case.md) | How does the retailer account for a data theft to regulators and executives, see the same path next time, and hand the business the risks it now owns? | Incident report, detection specification, risk register, presentation |
| [Halving SIEM ingest without losing coverage](cases/telemetry-half-cost/case.md) | How can the retailer cut what it pays for its SIEM while collecting more of the sources its detections and investigations need, and without silently breaking a detection on the way? | Technology evaluation, total cost of ownership, detection specification, presentation |
| [A hybrid security operations model](cases/hybrid-soc/case.md) | How can the retailer contain intrusions at any hour without a year of hiring, and prove its incident response plan before peak trading? | Operating model, incident response playbook, exercise plan, presentation |
| [Restoring click and collect from the recovery vault](cases/click-and-collect-vault/case.md) | How does the retailer learn from a destructive attack it recovered from in under fourteen hours, stop the next one sooner and make the recovery repeatable without side effects? | Postmortem, incident response playbook, cyber recovery plan, presentation |
| [Seventy-two hours of a ransomware crisis](cases/ransomware-72-hours/case.md) | How should the retailer account for a three-day crisis to its regulators, its board and itself, fix the ransomware playbook where the night exposed it, and learn from a public statement that had to be corrected? | Incident report, postmortem, incident response playbook, presentation |
| [When AI is the attack](cases/ai-enabled-attacks/case.md) | How should the retailer detect the next impersonation that gets past a human check, account for an incident in which its own AI feature attacked its customers, and change the assistant so that untrusted content cannot instruct it? | Incident report, threat model, detection specification, presentation |
| [When the agent is the incident](cases/agent-incident/case.md) | When the retailer's own AI agent acts for an attacker, who switches it off, what must be kept, how is the harm undone, and how does security operations see it within hours rather than a week? | Incident response playbook, exercise plan, detection specification, presentation |

## How the cases fit together

The cases share one calendar and one security team. In order of date:

| When | What happens | Case |
| --- | --- | --- |
| April to November 2024 | The hybrid operating model is approved, its supplier playbook corrected and its response plan exercised twice | Hybrid SOC |
| September 2024 to June 2025 | Log sources are evaluated and moved from the SIEM to a data lake | SIEM ingest |
| June to September 2025 | An adversary steals data at a distribution centre; the report, the risks and a new detection follow | Distribution centre |
| April to July 2026 | Two impersonations and a poisoned review in the shopping assistant | AI as the attack |
| June to October 2026 | The agent playbook is exercised, the behaviour detection goes live and the first agent incident is stopped | Agent incident |
| 18 September to 22 October 2026 | Ransomware in the remaining data centre | Ransomware |
| 4 October to 5 November 2026 | Click and collect is deleted and restored while the ransomware incident is still open; no link is found | Recovery vault |
| November and December 2026 | The two-year review of the hybrid model, and the recovery and AI presentations | Hybrid SOC, recovery vault, AI as the attack |

Some rules are the same in every case:

| Rule | Value |
| --- | --- |
| Severity | One scale of four levels, set by the on-call incident commander; in the agent playbook the analyst declares first, which pages the commander |
| Page not acknowledged | To the security operations manager after 15 minutes; after five in the playbook for destructive cloud actions |
| Notification decision | Recorded within six hours of declaration |
| Stores trading offline | About four hours is the technical limit; the board tolerates two |
| Exercises | The four HSEEP ratings; no player reviews the injects |
| Post-incident review | Within five working days of closure for levels 1 and 2 |
| ATT&CK identifiers | The version in force on the document's date, named in the document |
