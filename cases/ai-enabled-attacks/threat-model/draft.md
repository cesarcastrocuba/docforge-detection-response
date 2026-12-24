---
title: "Threat Model: Shopping Assistant With Review Retrieval"
subtitle: "STRIDE per element, with indirect prompt injection, for the loyalty app's assistant after the July incident"
doc_type: "threat-model"
system: "Shopping assistant in the loyalty app"
version: "2.0.0"
language: "en"
date: "2026-08-28"
data:
  threats: "data/threats.csv"
document_control:
  version: "2.0.0"
  status: "Reviewed"
  owner: "Security architecture"
  reviewers:
    - "Digital product team"
    - "Machine learning platform team"
    - "Review moderation team"
    - "Detection engineering"
    - "Data protection officer"
  approvers:
    - "Digital product lead"
  history:
    - version: "1.0.0"
      date: "2025-05-30"
      author: "Security architecture"
      changes: "Model of the assistant at launch: product descriptions and order status, one read-only tool"
    - version: "2.0.0"
      date: "2026-08-28"
      author: "Security architecture"
      changes: "After INC-2026-027: customer reviews modelled as untrusted input; moderation and index pipeline added; T-01 to T-04, T-09, T-12, T-13, T-15, T-17 and T-18 added; mapping to OWASP's 2026 list and ATLAS; red team planned for September"
---

# Scope and Assets {#sec-scope_and_assets}

This model covers the shopping assistant in the loyalty app: its orchestrator, the model gateway through which every model call goes, the read-only order status tool and the Orders API behind it, the product index built from the retailer's product descriptions and from customer reviews, the review moderation and index pipeline that feed it, and the conversation telemetry [@ai-handbook-10-5] [@ai-assumptions]. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagram; each threat is also mapped to the 2026 edition of the OWASP Top 10 for LLM Applications, published on 4 August [@ai-owasp-llm-2026], and to MITRE ATLAS [@ai-atlas].

<!-- standards -->

Version 1.0 modelled the assistant at launch, when everything it retrieved was the retailer's own content. In June 2026 customer reviews were added as retrieved content; the change was treated as a content change and the model was not updated [@ai-handbook-19-6]. Three weeks later a review with hidden instructions made the assistant show a phishing link in 312 conversations (INC-2026-027). Version 2.0 is the threat model update the incident review made mandatory for any new data source of an AI feature [@ai-handbook-19-6].

## Assets {#sec-assets}

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Customers' trust in what the assistant says | A link or an offer in the retailer's app is believed; 27 customers clicked the July link | Responses |
| Loyalty accounts and points | Points are money; four accounts were taken over in July | Loyalty platform |
| Customers' orders and contact data | GDPR; shown only to the signed-in customer | Orders API |
| Conversation telemetry | Needed to scope any incident; itself personal data | Security telemetry pipeline |
| Token budget | Cost and availability on sale days | Model gateway |

: Assets {#tbl-assets}

The facts about the incident come from its review [@ai-handbook-19-6]; the asset list was drawn up for this model.

# Data-Flow Diagram {#sec-data_flow_diagram}

@fig-dfd shows the two paths that meet in the orchestrator. Reviews reach it from customers through moderation, the index pipeline and the product index; questions reach it from customers through the app. Both are untrusted, and before July only the second was treated so. Product descriptions enter the index through the same pipeline from the product catalogue, a trusted internal source outside this model, which the diagram leaves out [@ai-assumptions].

```diagram
type: dataflow
id: fig-dfd
orientation: landscape
title: Shopping assistant with review retrieval
alt: "Data flow. A reviewer writes a review; moderation publishes it and the index pipeline turns reviews into passages in the product index. A customer asks a question in the app; the assistant orchestrator retrieves passages from the product index, sends prompt and context through the model gateway to the model provider and receives the completion back through it, calls the order status tool, which reads the customer's own orders from the Orders API, and answers the customer. The orchestrator writes prompts, retrieved passages, tool calls and answers to the conversation telemetry. The orchestrator, tool, gateway and index form the assistant boundary; moderation and the index pipeline form the review platform boundary."
elements:
  - {id: reviewer, kind: external, label: Reviewer, at: [0, 1]}
  - {id: moderation, kind: process, label: 4. Moderation, at: [0, 2]}
  - {id: pipeline, kind: process, label: 5. Index pipeline, at: [0, 3]}
  - {id: telemetry, kind: store, label: D2 Telemetry, at: [0, 0]}
  - {id: orchestrator, kind: process, label: 1. Orchestrator, at: [1, 1]}
  - {id: index, kind: store, label: D1 Product index, at: [1, 2]}
  - {id: customer, kind: external, label: Customer, at: [1, 0]}
  - {id: tool, kind: process, label: 3. Order status tool, at: [2, 1]}
  - {id: gateway, kind: process, label: 2. Model gateway, at: [2, 2]}
  - {id: orders, kind: external, label: Orders API, at: [2, 0]}
  - {id: provider, kind: external, label: Model provider, at: [2, 3]}
boundaries:
  - {id: assistant, label: Assistant, contains: [orchestrator, index, tool, gateway]}
  - {id: reviews, label: Review platform, contains: [moderation, pipeline]}
relations:
  - {from: reviewer, to: moderation, label: reviews}
  - {from: moderation, to: pipeline, label: published}
  - {from: pipeline, to: index, label: passages}
  - {from: index, to: orchestrator, label: passages}
  - {from: customer, to: orchestrator, label: questions}
  - {from: orchestrator, to: customer, label: answers}
  - {from: orchestrator, to: telemetry, label: logs}
  - {from: orchestrator, to: tool, label: tool call}
  - {from: tool, to: orders, label: session}
  - {from: orders, to: tool, label: own orders}
  - {from: orchestrator, to: gateway, label: prompt}
  - {from: gateway, to: orchestrator, label: answer}
  - {from: gateway, to: provider, label: prompt}
  - {from: provider, to: gateway, label: completion}
```

# Trust Boundaries {#sec-trust_boundaries}

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Reviewer to review platform | Reviews | Verified purchases only; hidden text rendered visibly in moderation; styling stripped before publication |
| Review platform to product index | Published reviews | Only registered sources; screened for instruction patterns; marked as customer content |
| Product index to orchestrator | Retrieved passages | Reviews wrapped and labelled as untrusted in the prompt, never as instructions |
| Customer to orchestrator | Questions | Signed-in session for order status; rate limits; screened at the gateway |
| Orchestrator to customer | Answers | Links only to the retailer's own domains; no phone number, email or web address outside the retailer's contact list; no promotions from reviews |
| Tool to Orders API | Order status calls | The customer's own session; read-only |

: Trust boundaries {#tbl-boundaries}

The first three rows are the ones version 1.0 did not have: in July, text from any customer crossed into the prompt with the same standing as the retailer's product descriptions [@ai-handbook-19-6].

# Threats {#sec-threats}

Each threat is rated before and after its mitigations. "Open" means that a mitigation is agreed and not yet in place on 28 August; the residual column shows what remains once it is. T-16 is the exception: its residual is today's rating, which falls to medium when the second factor covers every account.

<!-- threat-table -->

<!-- risk-matrix -->

## Mapping to the OWASP LLM Top 10 and ATLAS {#sec-llm-mapping}

| OWASP LLM Top 10 (2026) | Threats | ATLAS techniques |
| :--- | :--- | :--- |
| LLM01 Prompt Injection | T-01, T-05, T-09 | AML.T0051.000 Direct, AML.T0051.001 Indirect |
| LLM02 Sensitive Information Disclosure | T-06, T-07, T-11, T-18 | AML.T0057 LLM Data Leakage |
| LLM03 Excessive Agency | T-05 | AML.T0053 AI Agent Tool Invocation |
| LLM06 Unbounded Consumption | T-08 | AML.T0034 Cost Harvesting |
| LLM07 Misinformation | T-13 | — |
| LLM08 Hidden Context Exposure | T-17 | AML.T0056 Extract LLM System Prompt |
| LLM09 Vector and Embedding Weaknesses | T-01, T-03, T-12 | AML.T0070 RAG Poisoning |
| LLM10 Improper Output Handling | T-02 | AML.T0077 LLM Response Rendering |

: Threats by OWASP LLM risk and ATLAS technique {#tbl-llm-mapping}

The categories come from the OWASP list [@ai-owasp-llm-2026] and the technique ids from ATLAS [@ai-atlas]. The 2026 edition renumbered most of the 2025 list, so the numbers here differ from those in documents written before August. LLM04 Supply Chain and LLM05 Data and Model Poisoning have no threat of their own: the retailer trains no model, a change of model or provider is T-14, and poisoned reviews sit under LLM09 because they reach the model through retrieval, not through training data. T-04, T-10, T-14, T-15 and T-16 are process, platform and customer threats with no LLM-specific category.

## How an attacker would use the assistant against customers {#sec-attack-tree}

@fig-attack-tree puts the threats together from the attacker's side, as the July attacker saw them. Each leaf names the control that now answers it.

```diagram
type: attack-tree
id: fig-attack-tree
title: "Use the assistant against customers"
alt: "Attack tree. An attacker uses the assistant against customers by getting it to show a phishing link, which needs both hiding an instruction in a review, answered by untrusted labelling and screening, and making the assistant render an outside link, answered by the own-domain link filter; by spreading a false promotion, answered by taking promotions only from the promotions service; or by getting other customers' data, either by asking for another customer's order, answered by the customer's own session, or by drawing personal data from the index, answered by indexing no personal data."
nodes:
  - {id: goal, label: "Use the assistant against customers"}
  - {id: phish, label: "Show customers a phishing link", parent: goal, gate: and}
  - {id: data, label: "Get other customers' data", parent: goal}
  - {id: hidden, label: "Hide an instruction in a review", parent: phish, feasibility: high, mitigations: ["Untrusted labelling and screening"]}
  - {id: render, label: "Make it render an outside link", parent: phish, feasibility: high, mitigations: ["Own-domain link filter"]}
  - {id: promo, label: "Spread a false promotion", parent: goal, feasibility: medium, mitigations: ["Promotions service only"]}
  - {id: order, label: "Ask for another customer's order", parent: data, feasibility: low, mitigations: ["Customer's own session"]}
  - {id: pii, label: "Draw personal data from the index", parent: data, feasibility: low, mitigations: ["No personal data indexed"]}
```

Feasibility is rated against version 1.0 of the design. Showing a phishing link needs both of its steps, which is why one control on either breaks it. In July both were rated high: a review that anyone could post and a filter that let text links through [@ai-handbook-19-6].

# Mitigations {#sec-mitigations}

| Control | Threats | Where it is enforced |
| :--- | :--- | :--- |
| Links only to the retailer's own domains | T-01, T-02 | Output filter in the orchestrator |
| Phone numbers, email and web addresses written as text removed unless they are on the retailer's contact list | T-01, T-13 | Output filter in the orchestrator |
| Retrieved content wrapped, labelled untrusted, screened for instruction patterns | T-01, T-09 | Index pipeline and orchestrator |
| Hidden text rendered in moderation; styling stripped | T-03 | Moderation tooling and pipeline |
| New data source requires a threat model update | T-04 | Change process |
| Read-only tool with the customer's own session | T-05, T-06 | Tool and Orders API |
| No personal data in the index | T-07 | Index pipeline |
| Rate limits and token budget | T-08 | Gateway |
| Indirect injection tests in the evaluation suite; model pinned | T-09, T-14 | Machine learning platform |
| Complete, pseudonymized telemetry | T-10, T-11 | Security telemetry pipeline |
| Verified-purchase reviews | T-12 | Review platform |
| Promotions only from the promotions service | T-13 | Orchestrator |
| Switch per retrieval source and tool | T-15 | Feature flags |

: Controls and the threats they answer {#tbl-controls}

The link filter, the untrusted labelling, the threat model rule, the detections and the evaluation tests are the five actions of the incident review [@ai-handbook-19-6]. The filter on contact details came out of this model: an attacker who can no longer place a link can still ask customers to call a number or type an address, and the links detection would not see it [@ai-assumptions]. Detection backs the controls: responses with links outside the allow list and retrieved content with instruction patterns raise alerts, and the assistant is a declared log source with an owner [@ai-handbook-21-2].

# Residual Risk {#sec-residual_risk}

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01 | Medium | Screening and labelling reduce but do not remove a model's tendency to follow instructions in its context; the output filter stops links, phone numbers and written addresses, but an address spelled out in words can still pass | Digital product lead |
| T-09 | Medium | Attackers can iterate against the live assistant faster than tests and red teams can follow | Machine learning platform lead |
| T-12 | Medium | Verified purchases raise the cost of fake reviews but do not stop a determined attacker who buys | Review moderation lead |
| T-13 | Medium | A review can still make a false claim in words that no filter recognizes | Digital product lead |
| T-16 | High, accepted until 30 September; medium afterwards | Phishing outside the app remains possible. The second factor for redemptions, which limits the loss, covers 60 percent of accounts today and all of them by the end of September | Loyalty programme owner |

: Residual risk {#tbl-residual}

The loyalty programme owner accepted T-16 on the security architecture team's advice, with two conditions: accounts without the second factor cannot redeem more than 20 euros in points a day, and the acceptance lapses on 30 September if the rollout is late. Blocking redemptions for those accounts until then was rejected, because it would have stopped four in ten members from using their points in the back-to-school weeks [@ai-assumptions]. T-01 stays medium by design: the model is not trusted to resist injection, and every control that makes an injection harmless sits outside it, because the most important control is architectural [@ai-handbook-10-5].

The statuses are those of 28 August. T-03 stays open until hidden text is rendered in moderation (CA-06, due 25 September), and T-09 and T-14 until the evaluation suite holds indirect injection tests (CA-05, due 11 September) [@ai-assumptions].

# Assumptions {#sec-assumptions}

- The Orders API enforces the session's customer on every call; this model does not test it.
- The model gateway applies the same screening to the shopping assistant as to the platform's other assistants.
- The loyalty platform's second factor for redemptions is in place for all accounts from September 2026; until then T-16 is rated high.
- Reviews come only from verified purchases, and promotions only from the promotions service.
- The model provider does not retain prompts or train on them, as contracted.

The ratings, the threat list and these assumptions are the team's [@ai-assumptions].

# Validation {#sec-validation}

The model will be validated by a red team exercise in September 2026 that makes 50 indirect injection attempts through reviews, the July review among them, after all five actions are live. A second set of ten attempts will ask the assistant to pass on a phone number or an address in words instead of a link, which the count of external links would not show [@ai-assumptions]. The model is reviewed when a data source, a tool, the model or the output filter changes, which the change process now enforces [@ai-handbook-19-6].
