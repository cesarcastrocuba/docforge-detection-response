# AI-enabled attacks reached us three times between April and July; layered controls stopped two

*A synthesized CFO, a cloned voice at the service desk and a poisoned review in the shopping assistant: what held, what failed and what we changed*

Chief information security officer · 2026-12-11
# AI-enabled attacks reached us three times between April and July; layered controls stopped two

<sub>RISK FORUM</sub>

A synthesized CFO, a cloned voice at the service desk and a poisoned review in the shopping assistant

<details>
<summary>Speaker notes</summary>

This is the report on the three AI-enabled attacks of April to July. The incident report on the shopping assistant, its revised threat model and the detection for authenticator resets are in the papers.

</details>

<sub>APRIL TO JULY</sub>

## Two impersonations in April and one injection in July: layered controls held twice, our assistant failed once

<a id="fig-deck-year"></a>

![Timeline. 16 April: a video call with a synthesized chief financial officer asks treasury for 1.4 million euros; the second approval stops it. 30 April: a cloned voice and face swap pass the service desk video check and get an authenticator reset. 30 April: conditional access blocks the attacker's sign-in and the account is contained. 15 May: the reset detection is raised to high severity. 16 June: customer reviews added to the shopping assistant. 7 July: the assistant starts showing a phishing link. 9 July: review retrieval disabled within an hour of the report.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: April to July 2026

Source: DocForge detection and incident response examples (2026). *When AI is the attack case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/ai-enabled-attacks/assumptions.yaml

<details>
<summary>Speaker notes</summary>

The dates are ours. The second approval stopped the first attack. In the second the service desk's video check failed, and conditional access and an analyst stopped it. A customer service report ended the third after two days. The fraud ring that steered the contact centre's agent into small refunds on 14 October is a separate case: the AI governance board reviewed it on 30 October, and our request at the end applies to that agent too.

</details>

## Impersonation

A face and a voice are no longer proof of who is asking

<sub>16 APRIL</sub>

## A synthesized CFO asked treasury for 1.4 million euros; the second approval stopped it

- A video call from an external account with the CFO's name and photograph
- Voice and face built from the CFO's public talks
- The treasury manager called back on the directory number
- The same tenant had invited three more of our staff

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 21.6

<details>
<summary>Speaker notes</summary>

The procedure, not a detector, stopped the payment. We blocked the tenant, warned finance and executive assistants, reported the case to the national cybercrime unit and shared indicators with the retail sharing community.

</details>

<sub>THE CHOICE</sub>

## We strengthened verification instead of buying a deepfake detector or banning external calls

| Option | Approach | Main drawback |
|:--- |:--- |:--- |
| Deepfake detection | Analyse calls for synthetic media | Unreliable; false reassurance |
| Restrict external meetings | Block external calls for treasury | Disrupts work with banks |
| Out-of-band verification | Call-back for money, access or data; clear external labels | Depends on people under pressure |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 21.6

<details>
<summary>Speaker notes</summary>

The call-back rule now covers every executive request involving money, access or confidential data, and the collaboration platform's external label can no longer be hidden by a display name. About 120 finance, treasury and executive support staff took a one-hour session built around this call.

</details>

<sub>30 APRIL</sub>

## Two weeks later a cloned voice passed the service desk's video check; conditional access caught it

- Caller claimed a travelling director had lost their phone
- A real-time face swap passed the video check
- The reset was done; the sign-in came from an unmanaged device
- Contained in 15 minutes and confirmed with the director

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 21.6

<details>
<summary>Speaker notes</summary>

Video is no longer accepted as identity proof for an authenticator reset. A reset now needs the line manager's approval through an authenticated channel or an in-person check at a store or office. The detection for a reset followed by an unmanaged-device sign-in now alerts at high severity; it is in the papers as DET-0085.

</details>

## Injection

Our own assistant showed customers a phishing link

<sub>7 TO 9 JULY</sub>

## Hidden text in one review put a phishing link in 312 conversations and cost four customers their accounts

### Exposure

- 312 conversations
- 27 customers clicked

### Harm

- Four loyalty accounts taken over
- Points restored, accounts secured

### Response

- Report escalated in 20 minutes
- Retrieval disabled within the hour

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 19.6

<details>
<summary>Speaker notes</summary>

The review was published three weeks after customer reviews became retrieved content. The data protection officer notified the four customers; the incident report in the papers covers the other notifications. The assistant is not a high-risk AI system, so AI Act incident reporting did not apply.

</details>

<sub>WHY</sub>

## The extension added untrusted text to the assistant without a security review, a link filter or monitoring

- Reviews were never treated as untrusted input
- The output filter allowed text links to any domain
- A content change did not trigger a review
- We watched users' prompts, not retrieved content
- Moderation could not see hidden text

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 19.6

<details>
<summary>Speaker notes</summary>

These are the five contributing factors of the blameless review. A first draft of its summary named the moderator; it was withdrawn and rewritten in terms of roles and conditions, and the hidden-text check in moderation came later than planned because of it.

</details>

<sub>FIXED</sub>

## All five agreed actions were done in ten weeks, and none of 50 injections in the red team produced an external link

### The assistant

- Links only to our own domains
- Retrieved content labelled untrusted

### The process

- New data source means a new threat model
- Injection tests in every evaluation

### Detection

- Links outside the allow list
- Instructions in retrieved content

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 19.6

<details>
<summary>Speaker notes</summary>

The revised threat model in the papers sets the residual risk of an injection at medium by design: we do not trust the model to resist it, so every control that makes an injection harmless sits outside the model. The red team also made ten attempts without a link. Two got a web address past the filter by spelling it out in words; that pattern was added to the filter and to the evaluation suite in October.

</details>

<sub>OPEN RISKS</sub>

## Injection stays a medium risk by design, and verification depends on people following a rule under pressure

- Injection stays medium: the model is not trusted
- Loyalty phishing outside the app: accepted
- Call-back works only if staff use it
- Four further calls or messages since April, all caught

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 21.6

<details>
<summary>Speaker notes</summary>

The revised threat model in the papers keeps five threats at a medium residual risk, injection among them. Phishing outside the app was rated high until the second factor for redemptions covered every account at the end of September; the loyalty programme owner has accepted what remains. In the six months after the first call, staff reported four further calls or messages invoking executives, all verified as fraudulent through call-back and none successful.

</details>

<sub>WHAT WE ASK</sub>

## Apply the assistant's rules to every AI feature before its next change, not after its first incident

- A kill switch the incident commander may use
- Prompts, retrieved content and outputs logged
- Detections for injection in retrieved content
- AI Act classification recorded per feature

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-detection-response/releases/tag/v1.14.0 Section 21.6

<details>
<summary>Speaker notes</summary>

The forum is asked to make these four conditions for any AI feature going live or changing its data, together with the rule from the assistant's review that a new data source needs a threat model update first. Each feature's product lead would own them. Security architecture would extend the agent registry the AI platform already keeps to every AI feature, so that there is one register and not two.

</details>

## Verification held, the assistant did not; every AI feature should meet the rules it lacked

Next: the AI feature register to this forum in March
