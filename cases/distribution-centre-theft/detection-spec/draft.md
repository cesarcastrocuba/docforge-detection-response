---
title: "Detection Specification: A Service Installed Remotely by an Account With No Reason To"
subtitle: "Service accounts outside their baseline and administrators outside their change, at every site"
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
  - "Directory: service account inventory with owners; administrators' personal privileged accounts with their assigned sites"
  - "Change records: open changes with the servers and accounts they name"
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
      changes: "First version after INC-2025-018: rule A for service accounts; status test; enters seven days of monitoring mode"
    - version: "1.1.0"
      date: "2025-08-22"
      author: "Detection engineering"
      changes: "Rule B added for administrators' accounts, the movement the first scoping missed, after 14 days of monitoring mode; twelve validation cases passed in the lab, one of them documenting a blind spot; baseline declared by owners for deployment accounts; collection gap companion rule; status stable"
---

# Goal {#sec-goal}

Detect, within minutes and at any site, an account that installs a Windows service on another host without a reason the retailer can check: a service account outside its own history, or an administrator outside an open change. In INC-2025-018 the adversary used the carrier file exchange's service account to create a remote service on a second warehouse server minutes after stealing credentials, and used a compromised warehouse administrator account to install a different remote access tool at a second distribution centre [@dc-handbook-12-6]. The first step was found by an analyst's triage, not by an alert; the second by a hunt two days after containment. Rule A answers the first step and rule B the second. Both run on every server's events, so neither depends on where a responder thinks to look.

<!-- standards -->

# Categorization {#sec-categorization}

Installing a service is MITRE ATT&CK technique T1543.003, Create or Modify System Process: Windows Service, under Persistence and Privilege Escalation, and running a program through it is T1569.002, System Services: Service Execution, under Execution [@dc-attack]. Doing it on another host over the administrative shares is T1021.002, Remote Services: SMB/Windows Admin Shares, under Lateral Movement. The account is a valid directory account used by the adversary, T1078.002, Valid Accounts: Domain Accounts [@dc-attack]. The ids and tactics are those of ATT&CK v17.1, the version in force in August 2025. The detection keys on the account and the technique, not on the tool, because tools change between hosts while the stolen accounts and the way they are used do not [@dc-handbook-12-6].

<!-- detection-summary -->

# Strategy Abstract {#sec-strategy_abstract}

Non-human identities behave regularly, which makes deviations from their baseline among the most precise signals a detection can use [@dc-handbook-8-5]. Administrators do not: installing services on servers is their job, and a baseline of past hosts would alert on every new server. What separates their work from an intruder's is a change record that names the server and the account. The two rules share one selection and differ in what they accept as a reason:

1. **Selection.** Every service installation event from every Windows server, at every site, where the installation came over the network. The event itself does not name the source host, so the pipeline joins it to the network logon with the same logon session and adds the source; an installation is left out only when the join proves that it was local.
2. **Rule A, service accounts.** The reason is the baseline: the hosts where the account installed a service in the last 90 days, learned from the security data lake, plus the hosts its owner declares for deployment accounts. Most service accounts have an empty baseline: they never install services. Any other host alerts.
3. **Rule B, administrators.** The reason is an open change that names both the server and the account. Without one the installation alerts at high. On a server at a site the administrator is not assigned to, it alerts at critical, which is what the tenth host of INC-2025-018 would have done.
4. **Suspicious paths.** A binary path that runs a command shell, a script interpreter or a file from a user-writable folder raises either rule to critical, whatever the reason given.

Two alternatives for rule B were rejected. A list of permitted remote access tools would have missed the tenth host's tool for as long as nobody had listed it. A rule on administrators signing in to a new site would alert on every weekend rota [@dc-assumptions].

The baseline is recomputed nightly. A host enters a deployment account's baseline only by the owner's declaration, so an adversary cannot teach the detection by repeating the behaviour for a few days [@dc-assumptions].

This rule extends the behavioural baselines that cover the 300 most privileged non-human identities, which alert on interactive sign-in, new source networks and new resource types [@dc-handbook-8-5]. The file exchange account was not among them: it was not privileged in the directory, only on the hosts it served.

# Technical Context {#sec-technical_context}

The selection is written as a Sigma rule and converted for the SIEM [@dc-sigma]. The log pipeline enriches each event with the account type from the directory inventory (`SubjectUserType`), the source host from the joined network logon (`SourceHost`), a flag for installations proved to be local (`LocalInstall`), the baseline decision (`InBaseline`) and, for administrators, whether an open change names the server and the account (`ChangeMatched`) and whether the site is one of theirs (`SiteAssigned`). A join that fails leaves its field empty, and an empty field never suppresses an alert. Service installation events require the Security System Extension audit subcategory on every server; the System log's service installation event is collected as a fallback. This is rule A:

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
    LocalInstall: true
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

Rule B has the same shape with another reason:

```yaml
title: Administrator installs a service remotely without a matching change
id: 3f0d7a52-91be-4c6e-8a27-5b1c9e64d0f8
status: stable
logsource:
  product: windows
  service: security
detection:
  selection:
    EventID: 4697
    SubjectUserType: admin_person
  local_install:
    LocalInstall: true
  in_change:
    ChangeMatched: true
  condition: selection and not local_install and not in_change
level: high
```

A twin of rule B with `SiteAssigned: false` runs at level critical. So does a twin of each rule with `condition: selection and suspicious_path`, which ignores the baseline and the change. The alert carries the account, its owner or its open changes, the source host of the network logon that preceded the installation, the service name and binary path, and the account's last 24 hours of logons across all sites. That last field is the lesson of the incident: the analyst sees at once whether the account is active elsewhere, without asking for it [@dc-handbook-12-6].

The alert runs at every site, including all four distribution centres and the stores, because the rule is evaluated centrally on the SIEM rather than per site. The detection declares its data sources, so a change in where service installation events are routed is checked against it before it is made [@dc-handbook-5-6].

# Blind Spots and Assumptions {#sec-blind_spots_and_assumptions}

- **Hosts without collection.** The detection needs the service installation event from the target host. A server that does not forward its security log is invisible; a companion rule alerts when a server's security events stop for two hours, at any hour, measured against that server's own usual volume, because warehouses run around the clock (case C-09) [@dc-assumptions].
- **Other persistence.** A service account that creates a scheduled task, a WMI subscription or a start-up item instead of a service is not covered: case C-10 confirms that the rule stays silent. Scheduled task creation by service accounts is in the detection backlog as a separate rule.
- **An administrator inside a change.** An adversary who holds an administrator's account and works on a server and in a window that an open change of that administrator names is accepted by rule B (case C-06). The suspicious path twin and the endpoint detections remain, and the scoping checklist, which now traces every compromised account across the estate, covers the rest once an incident is open [@dc-handbook-12-6].
- **Interactive installation.** An administrator, or an intruder, who signs in to the server and installs the tool there makes a local installation, which neither rule selects. Remote access tools that do not install a service are not seen either; the endpoint rule on unapproved remote access tools is the control for both.
- **The inventory.** An account missing from the service account inventory is not selected. The inventory campaign that assigned owners to the directory's 640 service accounts is the dependency [@dc-handbook-8-5].
- **Linux servers.** Warehouse systems on Linux create services differently; the equivalent rule for systemd units is planned.

# False Positives {#sec-false_positives}

**Rule A.** In the seven days of monitoring mode, from 4 to 10 July, the rule matched 41 events, of which 38 were deployment accounts installing agents on servers newly built in the warehouse refresh [@dc-assumptions]. Owners declared those hosts, and declaration became a step of the server build checklist. The remaining three were vendor updates in which a service account reinstalled its own service locally; local installation on the account's own host is excluded (case C-07). A deployment account on a newly built server still alerts until its owner declares the host; the analyst closes the alert against the build ticket.

**Rule B.** In 14 days of monitoring mode, from 1 to 14 August, the rule matched 23 events [@dc-assumptions]. Fifteen were urgent fixes whose change was opened after the work, six were changes that named the application but not the server, and two came from an administrator's own deployment script. The change form now requires the server names, an emergency change can be opened from the on-call phone in a minute, and the script was moved to a deployment service account. The administrators' managers were told before the rule alerted, because its first effect is on people who do nothing wrong except paperwork.

# Validation {#sec-validation}

Each case was run in the detection lab, built with a replica store, corporate endpoints and cloud test accounts for the daily validation of detections [@dc-handbook-6-3]. For this rule the lab gained two servers built from the warehouse server image, labelled as two different distribution centres [@dc-assumptions]. Case C-01 replays the incident's first step with a test service account, C-02 repeats it at the other labelled site, and C-11 replays the second step, the one the first scoping missed, with a test administrator account assigned to the first site only.

<!-- validation-cases -->

Case C-10 passes by staying silent: it documents a blind spot rather than a capability. After validation, C-01, C-02, C-03 and C-11 joined the daily synthetic tests, so a broken pipeline or a changed event format shows as a failed test rather than a silent rule [@dc-handbook-6-3]. The lab proves the rules, not each site's collection. From 1 September a test server in each of the four distribution centres will therefore replay both of the incident's steps every night, with accounts that hold no other right [@dc-assumptions].

# Priority {#sec-priority}

High, and critical when the binary path is suspicious. A match means either a change nobody declared or an adversary moving with stolen credentials, and in the incident the first step came minutes after credential theft [@dc-handbook-12-6]. The expected volume is about one alert a week from rule A, once owners have declared their hosts, and about two from rule B [@dc-assumptions]. If rule B passes five a week for a month, the change process is what needs repair, and detection engineering raises it with the change manager instead of widening the rule.

# Response {#sec-response}

The analyst, internal or MDR, works through the standard triage questions with the alert's account activity across all sites [@dc-handbook-12-1]. If the owner, a change or a build ticket explains the installation, the alert is closed with the reference; an administrator confirms on the number in the directory, not by replying from the account in question. If nothing explains it, the analyst treats the account as compromised. The service accounts of warehouse systems and store servers are must-call assets, so the MDR provider pages the on-call incident commander before disabling one; an administrator's personal account is an employee account, which the provider may disable at any hour [@dc-handbook-2-6]. Either way it pages the commander before it isolates a warehouse server. The commander decides on containment and scoping, tracing the account's activity across the whole estate and searching for the technique as well as for the tool, as the scoping checklist now requires [@dc-handbook-12-6].
