---
title: "Detection Specification: A Service Account Creates a Service Where It Never Does"
subtitle: "Remote service creation by non-human identities, across every site"
doc_type: "detection-spec"
detection_id: "DET-0112"
status: "stable"
level: "high"
attack:
  - "T1543.003"
  - "T1569.002"
  - "T1021.002"
  - "T1078.002"
data_sources:
  - "Windows Security event log from every server: service installation (4697, audit subcategory Security System Extension) and network logon (4624 type 3)"
  - "Directory: service account inventory with owners"
  - "Security data lake: 90 days of service installation history"
owner: "Detection engineering"
version: "1.1.0"
language: "en"
date: "2025-08-22"
data:
  cases: "data/cases.csv"
document_control:
  version: "1.1.0"
  status: "Stable"
  owner: "Detection engineering"
  reviewers:
    - "Detection and response operations"
    - "Identity team"
    - "MDR provider's detection lead"
  history:
    - version: "1.0.0"
      date: "2025-07-04"
      author: "Detection engineering"
      changes: "First version after INC-2025-018; status test; enters seven days of monitoring mode"
    - version: "1.1.0"
      date: "2025-08-22"
      author: "Detection engineering"
      changes: "Ten validation cases passed in the lab, one of them documenting a blind spot; baseline declared by owners for deployment accounts; collection gap companion rule; status stable"
---

# Goal {#sec-goal}

Detect, within minutes and at any site, a service account that creates a Windows service on a host where it has never done so. In INC-2025-018 the adversary used the carrier file exchange's service account to create a remote service on a second warehouse server minutes after stealing credentials, and later used a compromised administrator account to install a remote access tool at a second distribution centre [@dc-handbook-12-6]. The first step was found by an analyst's triage, not by an alert; the second by a hunt two days after containment. This detection covers the service-account step and runs every day across the whole estate; the administrator step is covered by the administrator rules, which compare remote service creation with change tickets (see Blind Spots).

<!-- standards -->

# Categorization {#sec-categorization}

Installing a service is MITRE ATT&CK technique T1543.003, Create or Modify System Process: Windows Service, under Persistence and Privilege Escalation, and running a program through it is T1569.002, System Services: Service Execution, under Execution [@dc-attack]. Doing it on another host over the administrative shares is T1021.002, Remote Services: SMB/Windows Admin Shares, under Lateral Movement. The account is a valid directory account used by the adversary, T1078.002, Valid Accounts: Domain Accounts [@dc-attack]. The detection keys on the account and the technique, not on the tool, because tools change between hosts while the stolen accounts and the way they are used do not [@dc-handbook-12-6].

<!-- detection-summary -->

# Strategy Abstract {#sec-strategy_abstract}

Non-human identities behave regularly, which makes deviations from their baseline among the most precise signals a detection can use [@dc-handbook-8-5]. The detection has three parts:

1. **Selection.** Every service installation event from every Windows server, at every site, where the installing account is a service account in the directory inventory and the installation came over the network. The event itself does not name the source host, so the pipeline joins it to the network logon with the same logon session and adds the source; installations made on the account's own host are left out.
2. **Baseline.** For each service account, the set of hosts where it installed a service in the last 90 days, learned from the security data lake, plus the hosts its owner declares for deployment accounts. Most service accounts have an empty baseline: they never install services.
3. **Decision.** An alert when the host is not in the account's baseline. A binary path that runs a command shell, a script interpreter or a file from a user-writable folder raises the alert to critical whatever the baseline.

The baseline is recomputed nightly. A host enters a deployment account's baseline only by the owner's declaration, so an adversary cannot teach the detection by repeating the behaviour for a few days [@dc-assumptions].

This rule extends the behavioural baselines that cover the 300 most privileged non-human identities, which alert on interactive sign-in, new source networks and new resource types [@dc-handbook-8-5]. The file exchange account was not among them: it was not privileged in the directory, only on the hosts it served.

# Technical Context {#sec-technical_context}

The selection is written as a Sigma rule and converted for the SIEM [@dc-sigma]. The log pipeline enriches each event with the account type from the directory inventory (`SubjectUserType`), the source host from the joined network logon (`SourceHost`, empty for a local installation) and the baseline decision (`InBaseline`), so the rule stays readable. Service installation events require the Security System Extension audit subcategory on every server; the System log's service installation event is collected as a fallback:

```yaml
title: Service account installs a service outside its baseline
id: 8b6c2f1e-4a1d-4c39-9f0e-2d7a5c3e91b4
status: stable
description: >
  A service account from the directory inventory installs a Windows service
  on a host where it has not installed one in the last 90 days and where its
  owner has not declared it. Critical when the service runs a shell, a script
  interpreter or a file from a user-writable folder.
author: Detection engineering
date: 2025-07-04
modified: 2025-08-22
references:
  - INC-2025-018 post-incident review
tags:
  - attack.persistence
  - attack.privilege-escalation
  - attack.t1543.003
  - attack.execution
  - attack.t1569.002
  - attack.lateral-movement
  - attack.t1021.002
  - attack.t1078.002
logsource:
  product: windows
  service: security
detection:
  selection:
    EventID: 4697
    SubjectUserType: service_account
  local_install:
    SourceHost: null
  in_baseline:
    InBaseline: true
  suspicious_path:
    ServiceFileName|contains:
      - 'cmd.exe'
      - '%COMSPEC%'
      - ' /c '
      - 'powershell'
      - 'rundll32'
      - 'mshta'
      - '\Users\'
      - '\Windows\Temp\'
  condition: selection and not local_install and (not in_baseline or suspicious_path)
falsepositives:
  - A deployment account used on a new server before its owner declares it
  - A vendor agent installed by a service account on its own host
level: high
```

A twin rule with the same selection and `condition: selection and suspicious_path` runs at level critical, so a suspicious binary path raises a critical alert whatever the baseline. The alert carries the account, its owner from the inventory, the source host of the network logon that preceded the installation, the service name and binary path, and the account's last 24 hours of logons across all sites. That last field is the lesson of the incident: the analyst sees at once whether the account is active elsewhere, without asking for it [@dc-handbook-12-6].

The alert runs at every site, including all four distribution centres and the stores, because the rule is evaluated centrally on the SIEM rather than per site. The detection declares its data sources, so a change in where service installation events are routed is checked against it before it is made [@dc-handbook-5-6].

# Blind Spots and Assumptions {#sec-blind_spots_and_assumptions}

- **Hosts without collection.** The detection needs the service installation event from the target host. A server that does not forward its security log is invisible; a companion rule alerts when a server's security events stop for two hours, at any hour, measured against that server's own usual volume, because warehouses run around the clock (case C-09) [@dc-assumptions].
- **Other persistence.** A service account that creates a scheduled task, a WMI subscription or a start-up item instead of a service is not covered: case C-10 confirms that the rule stays silent. Scheduled task creation by service accounts is in the detection backlog as a separate rule.
- **People's accounts.** The compromised warehouse IT administrator account, which installed the remote access tool on the tenth host, was a person's account. Remote service creation by administrators is normal work; it is covered by the administrator rules, which compare it with change tickets, not by this one (case C-06). The scoping checklist, which now traces every compromised account across the estate, covers the rest [@dc-handbook-12-6].
- **The inventory.** An account missing from the service account inventory is not selected. The inventory campaign that assigned owners to the directory's 640 service accounts is the dependency [@dc-handbook-8-5].
- **Linux servers.** Warehouse systems on Linux create services differently; the equivalent rule for systemd units is planned.

# False Positives {#sec-false_positives}

In the seven days of monitoring mode, the rule matched 41 events, of which 38 were deployment accounts installing agents on servers newly built in the warehouse refresh [@dc-assumptions]. Owners declared those hosts, and declaration became a step of the server build checklist. The remaining three were vendor updates in which a service account reinstalled its own service locally; local installation on the account's own host is excluded (case C-07). A deployment account on a newly built server still alerts until its owner declares the host; the analyst closes the alert against the build ticket.

# Validation {#sec-validation}

Each case was run in the detection lab, built with a replica store, corporate endpoints and cloud test accounts for the daily validation of detections [@dc-handbook-6-3]. For this rule the lab gained two servers built from the warehouse server image, labelled as two different distribution centres [@dc-assumptions]. Cases C-01 and C-02 replay the incident's steps with a test service account, one per labelled site.

<!-- validation-cases -->

Case C-10 passes by staying silent: it documents a blind spot rather than a capability. After validation, C-01, C-02 and C-03 joined the daily synthetic tests, so a broken pipeline or a changed event format shows as a failed test rather than a silent rule [@dc-handbook-6-3].

# Priority {#sec-priority}

High, and critical when the binary path is suspicious. A service account creating services where it never does means either a change nobody declared or an adversary moving with stolen credentials, and in the incident the step came minutes after credential theft [@dc-handbook-12-6]. The expected volume after declaration is a few alerts a week [@dc-assumptions].

# Response {#sec-response}

The analyst, internal or MDR, works through the standard triage questions with the alert's account activity across all sites [@dc-handbook-12-1]. If the owner or a build ticket explains the installation, the alert is closed with the reference. If not, the analyst treats the account as compromised: the service accounts of warehouse systems and store servers are must-call assets, so the MDR provider pages the on-call incident commander before disabling one [@dc-handbook-2-6]. The commander decides on containment and scoping, tracing the account's activity across the whole estate and searching for the technique as well as for the tool, as the scoping checklist now requires [@dc-handbook-12-6].
