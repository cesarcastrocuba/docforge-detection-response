# Click and collect back from the vault in under fourteen hours

*What one Sunday showed about the vault, our cloud roles and a restored queue*

Chief information security officer · 2026-12-04
# Click and collect back from the vault in under fourteen hours

<sub>RISK COMMITTEE</sub>

What one Sunday showed about the vault, our cloud roles and a restored queue

<details>
<summary>Speaker notes</summary>

This is the review of the click and collect incident for the risk committee, a month after the incident was closed. The postmortem, the new playbook for destructive actions in cloud accounts and the click and collect recovery plan are in the papers.

</details>

## The Sunday

From a deletion before six to a national reopening in the evening

<sub>4 OCTOBER</sub>

## A stolen session deleted the service; the clean room brought it back the same day

<a id="fig-deck-sunday"></a>

![Timeline. At 05:40 an adversary using a stolen session deletes click and collect's databases, replicas and snapshots. At 05:52 the mass deletion detection alerts. By 06:20 the session is revoked and the incident is level 1. At 06:30 click and collect is suspended. At 07:50 two vault custodians approve and the clean room build starts. At 17:20 the restored notification integration sends wrong messages. At 19:30 click and collect opens nationally, after one store region at 18:30.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: Sunday 4 October

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

This was the second level 1 incident in sixteen days. The retainer worked on both and found no link with September's ransomware: a different way in, different infrastructure, no shared indicators. The clean room was free because the warehouse system had moved back a week before. Home delivery runs on a separate service and kept trading all day.

</details>

<sub>07:30</sub>

## Waiting for clean accounts meant days; the clean room meant hours

| Option | Approach | Main drawback |
|:--- |:--- |:--- |
| Restore in the primary cloud | Verify the accounts, then restore | Two to three days |
| Restore in the clean room | Vault images and code, 02:00 copy | Orders to reconcile; temporary |
| Manual operation in stores | Serve collections by hand | No new orders |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

Stores served the day's existing collections by looking orders up in the order service, which the adversary had not touched. About 1,100 orders placed between the copy and the deletion were rebuilt from the storefront's event stream and checked against the payment provider's records.

</details>

<sub>IMPACT</sub>

## No data lost; one day of click and collect sales and a lot of effort

### Customers

- 13 h 50 min without the service
- Existing collections served

### Money

- About 0.3 million euros
- Lost click and collect sales

### Effort

- About 90 person-days
- 30 retainer hours

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

The effort covers three weeks, including the move back to the primary cloud nine days later, after the retainer's compromise assessment found no further persistence.

</details>

## What went wrong

What let the adversary in, and what made the recovery worse

<sub>ENTRY</sub>

## A copied session cookie carried a standing role that could assign roles

- Malware on an engineer's laptop copied the session
- Nothing bound the session to that laptop
- Order domain engineers kept standing elevated roles
- The role could create users and assign roles

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

The postmortem lists eight contributing factors. Three are in prevention: the session that was not bound to the laptop, the standing role, and clusters without deletion protection. The other five let the attack run longer or made the recovery worse. Two medium-severity alerts on the users the adversary created waited in a queue in the 42 minutes before the deletion.

</details>

<sub>WARNING</sub>

## The clearest warning came 19 minutes early and alerted nobody

- 05:21: deleting the central backups, denied
- 05:27: shortening their retention, left pending
- Both calls were logged; no rule watched for them
- Now: either call pages the on-call commander

Source: DocForge detection and incident response examples (2026). *Click and collect recovery case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/click-and-collect-vault/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The controls on the central backups worked: an organization policy denied the deletion, and the retention change waited for a second administrator who never came. Nobody was told that somebody had tried. The new rule was tested by replaying both calls, and it starts the playbook for destructive cloud actions, which allows 15 minutes from alert to suspension.

</details>

<sub>RECOVERY</sub>

## The restored queue told 4,000 customers to collect orders they already had

- The outbox came back with the database
- Enabling notifications replayed it
- Several hundred calls; disabled in 25 minutes
- Now: drain, check, dry-run count first

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

The runbook already kept integrations disabled until reconciliation. It said when to enable them and nothing about what was waiting in their queues. A dry run that counts the messages each integration would send is now part of reconciliation.

</details>

## What changed

Controls in place and a faster plan

<sub>IN PLACE</sub>

## Sessions bound, standing roles gone, suspension one approval away

### Identity

- Console sessions bound to managed devices
- Just-in-time elevation for all platform engineers

### Detection

- Mass deletion suspends the identity
- After the on-call commander approves

### Recovery

- Queues drained before integrations
- Dry-run count before enabling

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

Just-in-time elevation replaced the standing roles within six weeks. Suspension waits for a person because suspending a platform identity by mistake can stop a deployment; the playbook drills it every month. Cluster deletion outside the pipeline is now denied by organization policy. The pre-approved clean-room decision is in the recovery plan since 26 November; the crisis team's next exercise will test it. Still open: an alert on cookie-store reads, faster evaluation of the deletion detection, the rehearsal with integrations and the event export.

</details>

<sub>RECOVERY PLAN</sub>

## The plan now aims at twelve hours and rehearses with integrations

- Clean room pre-approved when accounts need over six hours
- Targets from the times the incident measured
- Quarterly rehearsal with all three integrations
- First rehearsal by 29 January

Source: DocForge detection and incident response examples (2026). *Click and collect recovery case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/click-and-collect-vault/assumptions.yaml

<details>
<summary>Speaker notes</summary>

On the day the comparison of the three options took most of the 90 minutes between declaration and the custodians' approval. The September test restored database and service without integrations, so it could not find the queue failure.

</details>

<sub>WHAT WE ASK</sub>

## Fund the vault's scope review for the services beyond the minimum viable company

- Click and collect proved a service outside the core can return
- The review: 40 person-days, about 26,000 euros, led by the CISO
- Result by 26 March: next services, ranked by weekend sales at risk
- Keep the vault's own exercises for the core

Source: DocForge detection and incident response examples (2026). *Click and collect recovery case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/click-and-collect-vault/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The vault was built for the minimum viable company. Each service added outside it needs copies, images, a plan and a rehearsal. The money asked for today pays for the review only; its result will put a cost on each service, and the committee should decide which, rather than add them one incident at a time.

</details>

## The vault worked; the next one starts sooner and ends quieter

Next: the first rehearsal with integrations, by the end of January
