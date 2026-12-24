---
title: "AI-enabled attacks reached us three times between April and July; layered controls stopped two"
subtitle: "A synthesized CFO, a cloned voice at the service desk and a poisoned review in the shopping assistant: what held, what failed and what we changed"
author: "Chief information security officer"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-11"
topic: "AI-enabled impersonation and an indirect prompt injection in the loyalty app's shopping assistant, April to July 2026"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Risk forum
# AI-enabled attacks reached us three times between April and July; layered controls stopped two
A synthesized CFO, a cloned voice at the service desk and a poisoned review in the shopping assistant

Note:
This is the report on the three AI-enabled attacks of April to July. The incident report on the shopping assistant, its revised threat model and the detection for authenticator resets are in the papers.

---

<!-- layout: content -->
Kicker: April to July
# Two impersonations in April and one injection in July: layered controls held twice, our assistant failed once

```diagram
type: incident-timeline
id: fig-deck-year
title: "April to July 2026"
alt: "Timeline. 16 April: a video call with a synthesized chief financial officer asks treasury for 1.4 million euros; the second approval stops it. 30 April: a cloned voice and face swap pass the service desk video check and get an authenticator reset. 30 April: conditional access blocks the attacker's sign-in and the account is contained. 15 May: the reset detection is raised to high severity. 16 June: customer reviews added to the shopping assistant. 7 July: the assistant starts showing a phishing link. 9 July: review retrieval disabled within an hour of the report."
phases: [{id: imp, label: Impersonation}, {id: inj, label: Injection}]
events: [{id: cfo, time: "16 Apr", label: Fake CFO call stopped, kind: milestone, phase: imp}, {id: reset, time: "30 Apr", label: Impostor gets a reset, phase: imp}, {id: block, time: "30 Apr", label: Sign-in blocked, kind: action, phase: imp}, {id: det, time: "15 May", label: Detection raised, kind: action, phase: imp}, {id: live, time: "16 Jun", label: Reviews added to assistant, phase: inj}, {id: link, time: "7 Jul", label: Phishing link shown, phase: inj}, {id: disabled, time: "9 Jul", label: Retrieval disabled, kind: action, phase: inj}]
```

Source: [@ai-assumptions]

Note:
The dates are ours. The second approval stopped the first attack. In the second the service desk's video check failed, and conditional access and an analyst stopped it. A customer service report ended the third after two days. The fraud ring that steered the contact centre's agent into small refunds on 14 October is a separate case: the AI governance board reviewed it on 30 October, and our request at the end applies to that agent too.

---

<!-- layout: section -->
# Impersonation
A face and a voice are no longer proof of who is asking

---

<!-- layout: content -->
Kicker: 16 April
# A synthesized CFO asked treasury for 1.4 million euros; the second approval stopped it

- A video call from an external account with the CFO's name and photograph
- Voice and face built from the CFO's public talks
- The treasury manager called back on the directory number
- The same tenant had invited three more of our staff

Source: [@ai-handbook, Section 21.6]

Note:
The procedure, not a detector, stopped the payment. We blocked the tenant, warned finance and executive assistants, reported the case to the national cybercrime unit and shared indicators with the retail sharing community.

---

<!-- layout: comparison -->
<!-- condensed: keep -->
Kicker: The choice
# We strengthened verification instead of buying a deepfake detector or banning external calls

| Option | Approach | Main drawback |
| :--- | :--- | :--- |
| Deepfake detection | Analyse calls for synthetic media | Unreliable; false reassurance |
| Restrict external meetings | Block external calls for treasury | Disrupts work with banks |
| Out-of-band verification {.highlight} | Call-back for money, access or data; clear external labels | Depends on people under pressure |

Source: [@ai-handbook, Section 21.6]

Note:
The call-back rule now covers every executive request involving money, access or confidential data, and the collaboration platform's external label can no longer be hidden by a display name. About 120 finance, treasury and executive support staff took a one-hour session built around this call.

---

<!-- layout: content -->
Kicker: 30 April
# Two weeks later a cloned voice passed the service desk's video check; conditional access caught it

- Caller claimed a travelling director had lost their phone
- A real-time face swap passed the video check
- The reset was done; the sign-in came from an unmanaged device
- Contained in 15 minutes and confirmed with the director

Source: [@ai-handbook, Section 21.6]

Note:
Video is no longer accepted as identity proof for an authenticator reset. A reset now needs the line manager's approval through an authenticated channel or an in-person check at a store or office. The detection for a reset followed by an unmanaged-device sign-in now alerts at high severity; it is in the papers as DET-0085.

---

<!-- layout: section -->
# Injection
Our own assistant showed customers a phishing link

---

<!-- layout: cards -->
<!-- condensed: keep -->
Kicker: 7 to 9 July
# Hidden text in one review put a phishing link in 312 conversations and cost four customers their accounts

## Exposure
- 312 conversations
- 27 customers clicked

## Harm
- Four loyalty accounts taken over
- Points restored, accounts secured

## Response
- Report escalated in 20 minutes
- Retrieval disabled within the hour

Source: [@ai-handbook, Section 19.6]

Note:
The review was published three weeks after customer reviews became retrieved content. The data protection officer notified the four customers; the incident report in the papers covers the other notifications. The assistant is not a high-risk AI system, so AI Act incident reporting did not apply.

---

<!-- layout: content -->
Kicker: Why
# The extension added untrusted text to the assistant without a security review, a link filter or monitoring

- Reviews were never treated as untrusted input
- The output filter allowed text links to any domain
- A content change did not trigger a review
- We watched users' prompts, not retrieved content
- Moderation could not see hidden text

Source: [@ai-handbook, Section 19.6]

Note:
These are the five contributing factors of the blameless review. A first draft of its summary named the moderator; it was withdrawn and rewritten in terms of roles and conditions, and the hidden-text check in moderation came later than planned because of it.

---

<!-- layout: cards -->
Kicker: Fixed
# All five agreed actions were done in ten weeks, and none of 50 injections in the red team produced an external link

## The assistant
- Links only to our own domains
- Retrieved content labelled untrusted

## The process
- New data source means a new threat model
- Injection tests in every evaluation

## Detection
- Links outside the allow list
- Instructions in retrieved content

Source: [@ai-handbook, Section 19.6]

Note:
The revised threat model in the papers sets the residual risk of an injection at medium by design: we do not trust the model to resist it, so every control that makes an injection harmless sits outside the model. The red team also made ten attempts without a link. Two got a web address past the filter by spelling it out in words; that pattern was added to the filter and to the evaluation suite in October.

---

<!-- layout: content -->
Kicker: Open risks
# Injection stays a medium risk by design, and verification depends on people following a rule under pressure

- Injection stays medium: the model is not trusted
- Loyalty phishing outside the app: accepted
- Call-back works only if staff use it
- Four further calls or messages since April, all caught

Source: [@ai-handbook, Section 21.6]

Note:
The revised threat model in the papers keeps five threats at a medium residual risk, injection among them. Phishing outside the app was rated high until the second factor for redemptions covered every account at the end of September; the loyalty programme owner has accepted what remains. In the six months after the first call, staff reported four further calls or messages invoking executives, all verified as fraudulent through call-back and none successful.

---

<!-- layout: content -->
Kicker: What we ask
# Apply the assistant's rules to every AI feature before its next change, not after its first incident

- A kill switch the incident commander may use
- Prompts, retrieved content and outputs logged
- Detections for injection in retrieved content
- AI Act classification recorded per feature

Source: [@ai-handbook, Section 21.6]

Note:
The forum is asked to make these four conditions for any AI feature going live or changing its data, together with the rule from the assistant's review that a new data source needs a threat model update first. Each feature's product lead would own them. Security architecture would extend the agent registry the AI platform already keeps to every AI feature, so that there is one register and not two.

---

<!-- layout: closing -->
# Verification held, the assistant did not; every AI feature should meet the rules it lacked
Next: the AI feature register to this forum in March
