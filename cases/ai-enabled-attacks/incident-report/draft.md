# Security Incident Report: A Customer Review That Instructed the Shopping Assistant

*Indirect prompt injection through review retrieval in the loyalty app, 6 to 9 July 2026*

2026-07-31
<a id="sec-summary"></a>

# Summary

On Tuesday 16 June 2026 the digital product team extended the loyalty app's shopping assistant to use customer reviews, alongside the product descriptions it already used, as retrieved content for product questions. Three weeks later a review of a coffee machine contained hidden text instructing the assistant to tell users that a loyalty bonus was available on a linked page. From Tuesday 7 July to Thursday 9 July the assistant showed the link in 312 conversations about the product. The page imitated the loyalty sign-in; 27 customers clicked it and four loyalty accounts were taken over with the credentials entered there [1].

Customer service reported the link on Thursday morning and escalated it within 20 minutes; the incident was declared at level 2 and the product team disabled review retrieval within an hour of the report, without a release [1]. The four customers' points were restored and their accounts secured, the data protection officer notified them and, as the case assumes, the supervisory authority, and the phishing site was taken down the same day [1] [2]. The incident is closed.

All times in the text are local (CEST, UTC+2); the generated timeline and notification tables show UTC. Dates and the incident number are illustrative [2].

This document follows [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final), [NIS2 Directive (EU) 2022/2555 (Article 23)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj), [GDPR (EU) 2016/679 (Articles 33–34)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) and [Commission Implementing Regulation (EU) 2024/2690](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 1.** Impact

| Area | Impact |
| :--- | :--- |
| Conversations | 312 conversations about the coffee machine showed the phishing link over two days |
| Customers | 27 opened the link; four loyalty accounts taken over, points redeemed on two of them and restored on all four |
| Personal data | The four accounts' names, addresses, order history and points balance were visible to the attacker |
| Service | Review answers unavailable from Thursday 09:05 and still off on 31 July; order status and product descriptions unaffected |
| Systems | No retailer system was compromised; the assistant had no tool that could change an account or send a message |

The counts come from the review of the incident [1]; what the accounts exposed, the redemptions and the assistant's tools come from the investigation's records [2]. The assistant itself never saw a customer's password: the credentials were typed into the attacker's page, outside the app.

<a id="sec-timeline"></a>

# Timeline

<a id="fig-incident-timeline"></a>

![Timeline of the incident in 8 entries.](draft_files/diagram-1.svg)

Figure 1. Incident timeline

<a id="tbl-incident-timeline"></a>**Table 2.** Incident timeline

| Time (UTC) | Event | Kind | Phase |
| :--- | :--- | :--- | :--- |
| 2026-07-06 20:14 | A review with hidden instructions is published on a coffee machine | Event | Detect |
| 2026-07-07 05:05 | The assistant first shows the phishing link | Event | Detect |
| 2026-07-07 09:20 | First loyalty account taken over | Event | Detect |
| 2026-07-09 06:10 | Customer service reports the link | Milestone | Detect |
| 2026-07-09 06:55 | Level 2 declared | Milestone | Respond |
| 2026-07-09 07:05 | Review retrieval disabled | Response action | Respond |
| 2026-07-09 12:30 | Phishing site taken down | Response action | Respond |
| 2026-07-11 08:00 | Authority notified | Milestone | Respond |

The phishing domain had been registered on Friday 3 July, three days before the review was posted, and the review passed moderation on Monday evening because the instruction was in text styled to be invisible [2] [1]. The first account was taken over at 11:20 on Tuesday, about four hours after the assistant first showed the link; the last at 21:05 on Wednesday. On Thursday the report reached customer service at 08:10 and security at 08:30, and the four accounts were secured the same day [2].

<a id="sec-detection_and_response"></a>

# Detection and Response

**Detection.** The assistant's telemetry recorded every prompt, retrieved passage and response, and detections covered injection attempts in users' prompts, responses containing another customer's personal data, order lookups for orders the customer did not own and token anomalies [3]. None looked at instructions inside retrieved content or at links in responses, so for two days nothing alerted [1]. A customer who suspected the bonus called customer service, whose team lead escalated to security within 20 minutes [1].

**Containment.** The incident commander declared level 2 at 08:55 because a retailer channel was showing customers a phishing page that asked for their loyalty credentials; takeovers were suspected and not yet known [4] [2]. The product team used the switch designed into the feature to disable review retrieval at 09:05, 55 minutes after the report and ten minutes after level 2, without a release [5]. The review was removed, the domain was reported to its registrar and hosting provider, and the four accounts' sessions were revoked and their passwords reset; customer service called each customer before the email went out [2].

**Scope.** Because the telemetry kept the retrieved passages, the analysts searched for the injected text and for the domain in responses and found exactly 312 conversations, with the customers behind them [5]. Reproduction in a test environment was only partial, as it often is with a probabilistic model; the scope rests on the logs, not on reproduction [5]. The loyalty platform's sign-in logs showed four sign-ins from addresses never seen for those customers within two days of their clicks, and no other account used those addresses. That match, completed at 12:30, turned the suspected takeovers into confirmed ones [2].

**Recovery.** Review retrieval stayed off until the output filter allowed only the retailer's own domains in links and retrieved content was wrapped, labelled as untrusted and screened for instruction patterns [1]. The decision to switch it back on is the digital product lead's, once the threat model has been updated and the evaluation suite includes indirect injection tests.

<a id="sec-root_cause"></a>

# Root Cause

The assistant followed an instruction placed in content it retrieved: an indirect prompt injection, the first risk in the OWASP list for LLM applications [6] and technique AML.T0051.001, LLM Prompt Injection: Indirect, in MITRE ATLAS [7]. The review of 23 July found five contributing factors [1]:

1. **Untrusted content treated as trusted.** Customer reviews were added to retrieval as if they were the retailer's own data, which the original design had used exclusively.
2. **An output filter that let text links through.** The filter blocked image links but allowed text links to any domain.
3. **A change that skipped the security review.** The review had covered the order status scope; adding reviews was treated as a content change and did not trigger a new one.
4. **Detection on the wrong side.** Monitoring covered injection attempts in users' prompts, about 4,000 in the first month, but not instructions in retrieved content or unusual links in responses.
5. **Moderation blind to hidden text.** Moderation checked visible text for abuse, not text hidden by styling.

Output monitoring is often more reliable than input detection: whatever the injection technique, a response containing an external link is a strong signal [8].

<a id="sec-notifications"></a>

# Notifications

The notification map was applied when the sign-in logs confirmed the takeovers at 12:30 on Thursday, the moment of awareness for the GDPR; at 08:55 the retailer knew of the link and only suspected a breach [9] [2]. The incident did not stop online orders or replenishment and touched four customers, so under the retailer's interpretation it was not significant for NIS2 [10]. The shopping assistant is not a high-risk AI system, so AI Act incident reporting did not apply; its classification is recorded [1] [5]. Security operations handed the incident to the product security team, which owns Cyber Resilience Act reporting for the loyalty app [10]; the Act's reporting obligations apply only from September 2026, so none applied in July [9].

<a id="tbl-notification-deadlines"></a>**Table 3.** Notification deadlines

| Obligation | Recipient | Due (UTC) | Sent (UTC) | State | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Other notification | Registrar and hosting provider of the phishing domain | — | 2026-07-09 08:15 | Sent | Takedown request with evidence; site down at 12:30Z |
| GDPR communication to data subjects (Art. 34) | Four customers whose loyalty accounts were taken over | Without undue delay | 2026-07-10 09:00 | Sent | Phone call from customer service then email; points restored |
| Other notification | 27 customers who opened the link | — | 2026-07-10 09:30 | Sent | Email asking them to change their password; no evidence of takeover |
| GDPR notification to the supervisory authority (Art. 33) | Lead supervisory authority | 2026-07-12 10:30 | 2026-07-11 08:00 | On time | Four account takeovers through a phishing link shown by the assistant |

The data protection officer assessed the four takeovers as a personal data breach: the attacker could see the customers' names, addresses and orders and spend their points. The supervisory authority was notified on Saturday, inside 72 hours [11]. The four customers were notified because the attacker had used their accounts [1]. The 27 customers who opened the link were asked to change their password as a precaution; there was no evidence that their accounts had been used [2].

<a id="sec-corrective_actions"></a>

# Corrective Actions

<a id="tbl-actions"></a>**Table 4.** Corrective actions

| ID | Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| CA-01 | Allow links in assistant responses only to the retailer's own domains | Digital product lead | 2026-07-24 | Done |
| CA-02 | Wrap retrieved content, label it as untrusted and screen it for instruction patterns | Machine learning platform lead | 2026-08-14 | In progress |
| CA-03 | Treat any new data source for an AI feature as a change that requires a threat model update | Security architecture lead | 2026-08-28 | In progress |
| CA-04 | Detections for links outside the allow list and for instruction patterns in retrieved content | Detection engineering lead | 2026-08-21 | In progress |
| CA-05 | Add indirect injection tests to the assistant's evaluation suite | Machine learning platform lead | 2026-09-11 | Planned |
| CA-06 | Render hidden text visibly in the moderation tooling | Review moderation lead | 2026-09-25 | Planned |

CA-01 to CA-05 are the five actions the review agreed [1]; CA-06 follows its fifth factor. Owners, dates and statuses are those of the action register [2]. Overdue actions of a level 2 incident go to the executive committee after a month [12].

<a id="sec-lessons_learned"></a>

# Lessons Learned

**What went well.** Customer service escalated within 20 minutes. The switch to disable a retrieval source without a release contained the incident within an hour of the report, and complete telemetry of retrieved content made the scope exact rather than estimated [1] [5].

**What went wrong.** A feature change added untrusted content to an assistant that had been reviewed for trusted content only, and every control from moderation to detection was looking at the wrong text. Two days passed before a customer, not a detection, raised the alarm.

**What the review asks.** A blameless review names roles and conditions, not people [13]. The first draft of this one's summary did not: it named the moderator who approved the review and recommended training for moderation staff, and the moderation team stopped contributing to the actions. The facilitator withdrew it, rewrote it in terms of conditions, since the moderation tooling did not show hidden text, and met the moderation team; the retailer agreed that a second trained facilitator will check every review summary before it circulates [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.6: Worked Example — The Review of the Assistant Prompt-Injection Incident*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
2. DocForge detection and incident response examples (2026). *When AI is the attack case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/ai-enabled-attacks/assumptions.yaml
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 10.5: Abuse of AI Applications*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch10-network-email-application-detection.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 4.3: Severity and Classification*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch04-incident-response-readiness.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 21.3: Incidents Involving AI Systems*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch21-detection-response-ai.qmd
6. OWASP Foundation (2026). *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/llm-top-10/
7. The MITRE Corporation (2026). *MITRE ATLAS*. https://atlas.mitre.org/
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 21.2: Monitoring AI Applications and Agents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch21-detection-response-ai.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.1: The Notification Map*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 18.2: Assessing Significance and Materiality*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch18-regulatory-notification.qmd
11. European Union (2026). *Regulation (EU) 2016/679 (GDPR), Articles 33 and 34*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.3: Tracking Improvements*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.1: Blameless Reviews for Security Incidents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
