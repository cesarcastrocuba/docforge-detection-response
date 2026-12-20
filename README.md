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

## Cases

The cases are being written; this table lists each one as it is merged.

| Case | The question | Documents |
| --- | --- | --- |
| [Data theft at a distribution centre](cases/distribution-centre-theft/case.md) | How does the retailer account for a data theft to regulators and executives, see the same path next time, and hand the business the risks it now owns? | Incident report, detection specification, risk register, presentation |
| [Halving SIEM ingest without losing coverage](cases/telemetry-half-cost/case.md) | How can the retailer cut what it pays for its SIEM while collecting more of the sources its detections and investigations need, and without silently breaking a detection on the way? | Technology evaluation, total cost of ownership, detection specification, presentation |
| [A hybrid security operations model](cases/hybrid-soc/case.md) | How can the retailer contain intrusions at any hour without a year of hiring, and prove its incident response plan before peak trading? | Operating model, incident response playbook, exercise plan, presentation |
| [Restoring click and collect from the recovery vault](cases/click-and-collect-vault/case.md) | How does the retailer learn from a destructive attack it recovered from in under fourteen hours, stop the next one sooner and make the recovery repeatable without side effects? | Postmortem, incident response playbook, cyber recovery plan, presentation |
| [Seventy-two hours of a ransomware crisis](cases/ransomware-72-hours/case.md) | How should the retailer account for a three-day crisis to its regulators, its board and itself, fix the ransomware playbook where the night exposed it, and learn from a public statement that had to be corrected? | Incident report, postmortem, incident response playbook, presentation |
| [When AI is the attack](cases/ai-enabled-attacks/case.md) | How should the retailer detect the next impersonation that gets past a human check, account for an incident in which its own AI feature attacked its customers, and change the assistant so that untrusted content cannot instruct it? | Incident report, threat model, detection specification, presentation |
| [When the agent is the incident](cases/agent-incident/case.md) | When the retailer's own AI agent acts for an attacker, who switches it off, what must be kept, how is the harm undone, and how does security operations see it within hours rather than a week? | Incident response playbook, exercise plan, detection specification, presentation |
