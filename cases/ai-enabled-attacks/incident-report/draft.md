---
title: "Security Incident Report: A Customer Review That Instructed the Shopping Assistant"
subtitle: "Indirect prompt injection through review retrieval in the loyalty app, 6 to 9 July 2026"
doc_type: "incident-report"
incident_id: "INC-2026-027"
severity: "2 (high)"
incident_status: "closed"
detected_at: "2026-07-09T06:10Z"
aware_at: "2026-07-09T10:30Z"
significant: false
personal_data: true
version: "1.0.0"
owner: "Chief information security officer"
language: "en"
date: "2026-07-31"
data:
  timeline: "data/timeline.csv"
  notifications: "data/notifications.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief information security officer"
  reviewers:
    - "Incident commander of INC-2026-027"
    - "Digital product lead"
    - "Machine learning platform lead"
    - "Data protection officer"
    - "Review moderation lead"
  approvers:
    - "Chief digital officer"
  history:
    - version: "1.0.0"
      date: "2026-07-31"
      author: "Chief information security officer"
      changes: "Final report after the review of 23 July 2026"
---

# Summary {#sec-summary}

On Tuesday 16 June 2026 the digital product team extended the loyalty app's shopping assistant to use customer reviews, alongside the product descriptions it already used, as retrieved content for product questions. Three weeks later a review of a coffee machine contained hidden text instructing the assistant to tell users that a loyalty bonus was available on a linked page. From Tuesday 7 July to Thursday 9 July the assistant showed the link in 312 conversations about the product. The page imitated the loyalty sign-in; 27 customers clicked it and four loyalty accounts were taken over with the credentials entered there [@ai-handbook-19-6].

Customer service reported the link on Thursday morning and escalated it within 20 minutes; the incident was declared at level 2 and the product team disabled review retrieval within an hour of the report, without a release [@ai-handbook-19-6]. The four customers' points were restored and their accounts secured, the data protection officer notified them and, as the case assumes, the supervisory authority, and the phishing site was taken down the same day [@ai-handbook-19-6] [@ai-assumptions]. The incident is closed.

All times in the text are local (CEST, UTC+2); the generated timeline and notification tables show UTC. Dates and the incident number are illustrative [@ai-assumptions].

<!-- standards -->

# Impact {#sec-impact}

| Area | Impact |
| :--- | :--- |
| Conversations | 312 conversations about the coffee machine showed the phishing link over two days |
| Customers | 27 opened the link; four loyalty accounts taken over, points redeemed on two of them and restored on all four |
| Personal data | The four accounts' names, addresses, order history and points balance were visible to the attacker |
| Service | Review answers unavailable from Thursday 09:05 and still off on 31 July; order status and product descriptions unaffected |
| Systems | No retailer system was compromised; the assistant had no tool that could change an account or send a message |

: Impact {#tbl-impact}

The counts come from the review of the incident [@ai-handbook-19-6]; what the accounts exposed, the redemptions and the assistant's tools come from the investigation's records [@ai-assumptions]. The assistant itself never saw a customer's password: the credentials were typed into the attacker's page, outside the app.

# Timeline {#sec-timeline}

<!-- incident-timeline -->

The phishing domain had been registered on Friday 3 July, three days before the review was posted, and the review passed moderation on Monday evening because the instruction was in text styled to be invisible [@ai-assumptions] [@ai-handbook-19-6]. The first account was taken over at 11:20 on Tuesday, about four hours after the assistant first showed the link; the last at 21:05 on Wednesday. On Thursday the report reached customer service at 08:10 and security at 08:30, and the four accounts were secured the same day [@ai-assumptions].

# Detection and Response {#sec-detection_and_response}

**Detection.** The assistant's telemetry recorded every prompt, retrieved passage and response, and detections covered injection attempts in users' prompts, responses containing another customer's personal data, order lookups for orders the customer did not own and token anomalies [@ai-handbook-10-5]. None looked at instructions inside retrieved content or at links in responses, so for two days nothing alerted [@ai-handbook-19-6]. A customer who suspected the bonus called customer service, whose team lead escalated to security within 20 minutes [@ai-handbook-19-6].

**Containment.** The incident commander declared level 2 at 08:55 because a retailer channel was showing customers a phishing page that asked for their loyalty credentials; takeovers were suspected and not yet known [@ai-handbook-4-3] [@ai-assumptions]. The product team used the switch designed into the feature to disable review retrieval at 09:05, 55 minutes after the report and ten minutes after level 2, without a release [@ai-handbook-21-3]. The review was removed, the domain was reported to its registrar and hosting provider, and the four accounts' sessions were revoked and their passwords reset; customer service called each customer before the email went out [@ai-assumptions].

**Scope.** Because the telemetry kept the retrieved passages, the analysts searched for the injected text and for the domain in responses and found exactly 312 conversations, with the customers behind them [@ai-handbook-21-3]. Reproduction in a test environment was only partial, as it often is with a probabilistic model; the scope rests on the logs, not on reproduction [@ai-handbook-21-3]. The loyalty platform's sign-in logs showed four sign-ins from addresses never seen for those customers within two days of their clicks, and no other account used those addresses. That match, completed at 12:30, turned the suspected takeovers into confirmed ones [@ai-assumptions].

**Recovery.** Review retrieval stayed off until the output filter allowed only the retailer's own domains in links and retrieved content was wrapped, labelled as untrusted and screened for instruction patterns [@ai-handbook-19-6]. The decision to switch it back on is the digital product lead's, once the threat model has been updated and the evaluation suite includes indirect injection tests.

# Root Cause {#sec-root_cause}

The assistant followed an instruction placed in content it retrieved: an indirect prompt injection, the first risk in the OWASP list for LLM applications [@ai-owasp-llm] and technique AML.T0051.001, LLM Prompt Injection: Indirect, in MITRE ATLAS [@ai-atlas]. The review of 23 July found five contributing factors [@ai-handbook-19-6]:

1. **Untrusted content treated as trusted.** Customer reviews were added to retrieval as if they were the retailer's own data, which the original design had used exclusively.
2. **An output filter that let text links through.** The filter blocked image links but allowed text links to any domain.
3. **A change that skipped the security review.** The review had covered the order status scope; adding reviews was treated as a content change and did not trigger a new one.
4. **Detection on the wrong side.** Monitoring covered injection attempts in users' prompts, about 4,000 in the first month, but not instructions in retrieved content or unusual links in responses.
5. **Moderation blind to hidden text.** Moderation checked visible text for abuse, not text hidden by styling.

Output monitoring is often more reliable than input detection: whatever the injection technique, a response containing an external link is a strong signal [@ai-handbook-21-2].

# Notifications {#sec-notifications}

The notification map was applied when the sign-in logs confirmed the takeovers at 12:30 on Thursday, the moment of awareness for the GDPR; at 08:55 the retailer knew of the link and only suspected a breach [@ai-handbook-18-1] [@ai-assumptions]. The incident did not stop online orders or replenishment and touched four customers, so under the retailer's interpretation it was not significant for NIS2 [@ai-handbook-18-2]. The shopping assistant is not a high-risk AI system, so AI Act incident reporting did not apply; its classification is recorded [@ai-handbook-19-6] [@ai-handbook-21-3]. Security operations handed the incident to the product security team, which owns Cyber Resilience Act reporting for the loyalty app [@ai-handbook-18-2]; the Act's reporting obligations apply only from September 2026, so none applied in July [@ai-handbook-18-1].

<!-- notification-deadlines -->

The data protection officer assessed the four takeovers as a personal data breach: the attacker could see the customers' names, addresses and orders and spend their points. The supervisory authority was notified on Saturday, inside 72 hours [@ai-gdpr]. The four customers were notified because the attacker had used their accounts [@ai-handbook-19-6]. The 27 customers who opened the link were asked to change their password as a precaution; there was no evidence that their accounts had been used [@ai-assumptions].

# Corrective Actions {#sec-corrective_actions}

| ID | Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| CA-01 | Allow links in assistant responses only to the retailer's own domains | Digital product lead | 2026-07-24 | Done |
| CA-02 | Wrap retrieved content, label it as untrusted and screen it for instruction patterns | Machine learning platform lead | 2026-08-14 | In progress |
| CA-03 | Treat any new data source for an AI feature as a change that requires a threat model update | Security architecture lead | 2026-08-28 | In progress |
| CA-04 | Detections for links outside the allow list and for instruction patterns in retrieved content | Detection engineering lead | 2026-08-21 | In progress |
| CA-05 | Add indirect injection tests to the assistant's evaluation suite | Machine learning platform lead | 2026-09-11 | Planned |
| CA-06 | Render hidden text visibly in the moderation tooling | Review moderation lead | 2026-09-25 | Planned |

: Corrective actions {#tbl-actions}

CA-01 to CA-05 are the five actions the review agreed [@ai-handbook-19-6]; CA-06 follows its fifth factor. Owners, dates and statuses are those of the action register [@ai-assumptions]. Overdue actions of a level 2 incident go to the executive committee after a month [@ai-handbook-19-3].

# Lessons Learned {#sec-lessons_learned}

**What went well.** Customer service escalated within 20 minutes. The switch to disable a retrieval source without a release contained the incident within an hour of the report, and complete telemetry of retrieved content made the scope exact rather than estimated [@ai-handbook-19-6] [@ai-handbook-21-3].

**What went wrong.** A feature change added untrusted content to an assistant that had been reviewed for trusted content only, and every control from moderation to detection was looking at the wrong text. Two days passed before a customer, not a detection, raised the alarm.

**What the review asks.** A blameless review names roles and conditions, not people [@ai-handbook-19-1]. The first draft of this one's summary did not: it named the moderator who approved the review and recommended training for moderation staff, and the moderation team stopped contributing to the actions. The facilitator withdrew it, rewrote it in terms of conditions, since the moderation tooling did not show hidden text, and met the moderation team; the retailer agreed that a second trained facilitator will check every review summary before it circulates [@ai-handbook-19-6].
