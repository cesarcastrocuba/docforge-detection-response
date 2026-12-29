---
title: When AI is the attack
summary: A synthesized chief financial officer asks the treasury team for 1.4 million euros, a cloned voice talks the service desk into an authenticator reset, and a hidden instruction in a customer review turns the loyalty app's shopping assistant into a phishing channel for two days; the retailer contains all three, reviews the last without blame and closes the gaps they exposed.
source:
  title: Detection and Incident Response Handbook (release v1.14.0)
  url: https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch21-detection-response-ai.qmd
  section: "21.6"
---
# When AI is the attack

This is the brief the CISO gives the incident response lead, the digital product team and
detection engineering. Facts marked *(handbook 19.6)* or similar come from the section of the
*Detection and Incident Response Handbook* named in brackets; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's loyalty app has a shopping assistant that answers product questions and,
for signed-in customers, shows order status *(handbook 10.5)*. It was launched in June 2025 and is
run by the digital product team, separately from the customer service assistant of the
architecture cases *(assumed)*. Its prompts, retrieved content, tool calls and token use are logged
into the security telemetry pipeline *(handbook 10.5, 21.2)*. In June 2026 the team extended it to
use customer reviews as retrieved content *(handbook 19.6; assumed)*.

Finance pays suppliers and deals under a two-person rule: a second approval by the treasury manager
*(handbook 21.6)*. Employees' authenticators are reset by the IT service desk *(handbook 8.1,
21.6)*.

## 2. The incidents

- **April 2026, the deepfake call.** A treasury analyst joined a video call with a synthesized
  chief financial officer asking for an urgent transfer of 1.4 million euros. The second approval
  stopped it *(handbook 21.6)*.
- **April 2026, the service desk.** Two weeks later a cloned voice and a real-time face swap
  passed the service desk's video check and got an authenticator reset; conditional access blocked
  the sign-in *(handbook 21.6)*.
- **July 2026, the poisoned review.** Hidden text in a customer review of a coffee machine told the
  assistant to offer a loyalty bonus on a linked page. Over two days the link appeared in 312
  conversations; 27 customers clicked and four loyalty accounts were taken over through a phishing
  page *(handbook 19.6)*.

## 3. The problem

*How should the retailer detect the next impersonation that gets past a human check, account for
an incident in which its own AI feature attacked its customers, and change the assistant so that
untrusted content cannot instruct it?*

## 4. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Contain AI features fast | Time from report to feature disabled | Under one hour *(handbook 21.3)* |
| No external links from the assistant | Indirect injection attempts producing a link in red team tests | None *(handbook 19.6)* |
| Verify before acting | Executive requests for money, access or data verified by call-back | All *(handbook 21.6)* |
| Catch the reset that slips through | Reset followed by an unmanaged-device sign-in alerting at high severity | Every one *(handbook 21.6)* |

## 5. Scope

In scope: the incident report on the poisoned review, the revised threat model of the shopping
assistant, the detection for authenticator resets and the presentation to the risk forum. Out of
scope: the customer service assistant of the architecture cases, and deepfake detection tools,
which the retailer rejected *(handbook 21.6)*.

## 6. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| CISO | Owns the report, the detection and the presentation |
| Digital product team | Owns the shopping assistant and its kill switches |
| Machine learning platform team | Model gateway, evaluation suite |
| Review moderation team | What reviews may contain |
| Data protection officer | Account takeovers and notifications |
| Chief financial officer, treasury manager | Payment verification |
| IT service desk manager | Identity checks for resets |

## 7. What is asked of the team

1. An **incident report** on the poisoned review.
2. A revised **threat model** of the shopping assistant.
3. A **detection specification** for an authenticator reset followed by a sign-in from an
   unmanaged device.
4. A **presentation** to the risk forum on both events.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Incident report INC-2026-027 | Request 1 |
| Threat model of the shopping assistant | Request 2 |
| Detection specification DET-0085 | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

The retailer chose process and identity controls over detecting synthetic media: call-back to known
numbers, prominent external labels and no video checks for resets, at the cost of friction for
finance staff and employees who lose their authenticator *(handbook 21.6)*.

## Epilogue: what happened

This section is written after the fact. All five actions from the assistant review were completed
within ten weeks, and a red team's 50 indirect injection attempts produced no external link. Staff
reported four further suspicious calls or messages invoking executives in the following six months,
all stopped by call-back *(handbook 19.6, 21.6)*.

## Provenance

The figures come from Sections 4.3, 5.6, 6.3, 8.1, 8.3, 8.4, 10.5, 18.1, 18.2, 19.1, 19.3, 19.6,
21.1, 21.2, 21.3 and 21.6 of the *Detection and Incident Response Handbook* v1.14.0; the rest is listed
in `assumptions.yaml`.
