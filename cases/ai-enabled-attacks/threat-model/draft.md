# Threat Model: Shopping Assistant With Review Retrieval

*STRIDE per element, with indirect prompt injection, for the loyalty app's assistant after the July incident*

2026-08-28
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers the shopping assistant in the loyalty app: its orchestrator, the model gateway through which every model call goes, the read-only order status tool and the Orders API behind it, the product index built from the retailer's product descriptions and from customer reviews, the review moderation and index pipeline that feed it, and the conversation telemetry [1] [2]. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagram; each threat is also mapped to the OWASP Top 10 for LLM Applications [3] and to MITRE ATLAS [4].

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

Version 1.0 modelled the assistant at launch, when everything it retrieved was the retailer's own content. In June 2026 customer reviews were added as retrieved content; the change was treated as a content change and the model was not updated [5]. Three weeks later a review with hidden instructions made the assistant show a phishing link in 312 conversations (INC-2026-027). Version 2.0 is the threat model update the incident review made mandatory for any new data source of an AI feature [5].

<a id="sec-assets"></a>

## Assets

<a id="tbl-assets"></a>**Table 1.** Assets

| Asset | Why it matters | Where it lives |
| :--- | :--- | :--- |
| Customers' trust in what the assistant says | A link or an offer in the retailer's app is believed; 27 customers clicked the July link | Responses |
| Loyalty accounts and points | Points are money; four accounts were taken over in July | Loyalty platform |
| Customers' orders and contact data | GDPR; shown only to the signed-in customer | Orders API |
| Conversation telemetry | Needed to scope any incident; itself personal data | Security telemetry pipeline |
| Token budget | Cost and availability on sale days | Model gateway |

The facts about the incident are the handbook's [5]; the asset list is the model's own.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

[Figure 1](#fig-dfd) shows the two paths that meet in the orchestrator. Reviews reach it from customers through moderation, the index pipeline and the product index; questions reach it from customers through the app. Both are untrusted, and before July only the second was treated so. Product descriptions enter the index through the same pipeline from the product catalogue, a trusted internal source outside this model, which the diagram leaves out [2].

<a id="fig-dfd"></a>

![Data flow. A reviewer writes a review; moderation publishes it and the index pipeline turns reviews into passages in the product index. A customer asks a question in the app; the assistant orchestrator retrieves passages from the product index, sends prompt and context through the model gateway to the model provider and receives the completion back through it, calls the order status tool, which reads the customer's own orders from the Orders API, and answers the customer. The orchestrator writes prompts, retrieved passages, tool calls and answers to the conversation telemetry. The orchestrator, tool, gateway and index form the assistant boundary; moderation and the index pipeline form the review platform boundary.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Shopping assistant with review retrieval

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

<a id="tbl-boundaries"></a>**Table 2.** Trust boundaries

| Boundary | Crossed by | What must hold |
| :--- | :--- | :--- |
| Reviewer to review platform | Reviews | Verified purchases only; hidden text rendered visibly in moderation; styling stripped before publication |
| Review platform to product index | Published reviews | Only registered sources; screened for instruction patterns; marked as customer content |
| Product index to orchestrator | Retrieved passages | Reviews wrapped and labelled as untrusted in the prompt, never as instructions |
| Customer to orchestrator | Questions | Signed-in session for order status; rate limits; screened at the gateway |
| Orchestrator to customer | Answers | Links only to the retailer's own domains; no promotions from reviews |
| Tool to Orders API | Order status calls | The customer's own session; read-only |

The first three rows are the ones version 1.0 did not have: in July, text from any customer crossed into the prompt with the same standing as the retailer's product descriptions [5].

<a id="sec-threats"></a>

# Threats

<a id="sec-llm-mapping"></a>

## Mapping to the OWASP LLM Top 10 and ATLAS

<a id="tbl-llm-mapping"></a>**Table 3.** Threats by OWASP LLM risk and ATLAS technique

| OWASP LLM Top 10 (2025) | Threats | ATLAS techniques |
| :--- | :--- | :--- |
| LLM01 Prompt Injection | T-01, T-05, T-09 | AML.T0051.000 Direct, AML.T0051.001 Indirect |
| LLM02 Sensitive Information Disclosure | T-06, T-07, T-11, T-18 | AML.T0057 LLM Data Leakage |
| LLM07 System Prompt Leakage | T-17 | AML.T0056 Extract LLM System Prompt |
| LLM08 Vector and Embedding Weaknesses | T-01, T-03, T-12 | AML.T0070 RAG Poisoning |
| LLM05 Improper Output Handling | T-02 | AML.T0077 LLM Response Rendering |
| LLM06 Excessive Agency | T-05 | AML.T0053 AI Agent Tool Invocation |
| LLM09 Misinformation | T-13 | — |
| LLM10 Unbounded Consumption | T-08 | AML.T0034 Cost Harvesting |

The categories come from the OWASP list [3] and the technique ids from ATLAS [4]. Poisoned reviews sit under LLM08 because they reach the model through retrieval, not through training data. T-04, T-10, T-14, T-15 and T-16 are process, platform and customer threats with no LLM-specific category.

<a id="sec-attack-tree"></a>

## How an attacker would use the assistant against customers

[Figure 2](#fig-attack-tree) puts the threats together from the attacker's side, as the July attacker saw them. Each leaf names the control that now answers it.

<a id="fig-attack-tree"></a>

![Attack tree. An attacker uses the assistant against customers by getting it to show a phishing link, which needs both hiding an instruction in a review, answered by untrusted labelling and screening, and making the assistant render an outside link, answered by the own-domain link filter; by spreading a false promotion, answered by taking promotions only from the promotions service; or by getting other customers' data, either by asking for another customer's order, answered by the customer's own session, or by drawing personal data from the index, answered by indexing no personal data.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Use the assistant against customers

Feasibility is rated against version 1.0 of the design. Showing a phishing link needs both of its steps, which is why one control on either breaks it. In July both were rated high: a review that anyone could post and a filter that let text links through [5].

<a id="sec-mitigations"></a>

# Mitigations

<a id="tbl-controls"></a>**Table 4.** Controls and the threats they answer

| Control | Threats | Where it is enforced |
| :--- | :--- | :--- |
| Links only to the retailer's own domains | T-01, T-02 | Output filter in the orchestrator |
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

The link filter, the untrusted labelling, the threat model rule, the detections and the evaluation tests are the five actions of the incident review [5]. Detection backs the controls: responses with links outside the allow list and retrieved content with instruction patterns raise alerts, and the assistant is a declared log source with an owner [6].

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 5.** Residual risk

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01 | Medium | Screening and labelling reduce but do not remove a model's tendency to follow instructions in its context; the link filter makes the worst outcome a wrong sentence, not a phishing page | Digital product lead |
| T-09 | Medium | Attackers can iterate against the live assistant faster than tests and red teams can follow | Machine learning platform lead |
| T-12 | Medium | Verified purchases raise the cost of fake reviews but do not stop a determined attacker who buys | Review moderation lead |
| T-13 | Medium | A review can still make a false claim in words that no filter recognizes | Digital product lead |
| T-16 | Medium, accepted | Phishing outside the app remains possible; the second factor for redemptions limits the loss | Loyalty programme owner |

The loyalty programme owner accepted T-16 on the security architecture team's advice. T-01 stays medium by design: the model is not trusted to resist injection, and every control that makes an injection harmless sits outside it, because the most important control is architectural [1].

The statuses are those of 28 August. T-03 stays open until hidden text is rendered in moderation (CA-06, due 25 September), and T-09 and T-14 until the evaluation suite holds indirect injection tests (CA-05, due 11 September) [2].

<a id="sec-assumptions"></a>

# Assumptions

- The Orders API enforces the session's customer on every call; this model does not test it.
- The model gateway applies the same screening to the shopping assistant as to the platform's other assistants.
- The loyalty platform's second factor for redemptions is in place for all accounts from September 2026; until then T-16's residual is high for accounts without it.
- Reviews come only from verified purchases, and promotions only from the promotions service.
- The model provider does not retain prompts or train on them, as contracted.

The ratings, the threat list and these assumptions are the case's own [2].

<a id="sec-validation"></a>

# Validation

The model will be validated by a red team exercise in September 2026 that makes 50 indirect injection attempts through reviews, the July review among them, after all five actions are live [2]. The model is reviewed when a data source, a tool, the model or the output filter changes, which the change process now enforces [5].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 10.5: Abuse of AI Applications*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.0.0/manuscript/chapters/ch10-network-email-application-detection.qmd
2. DocForge detection and incident response examples (2026). *When AI is the attack case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/ai-enabled-attacks/assumptions.yaml
3. OWASP Foundation (2026). *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/llm-top-10/
4. The MITRE Corporation (2026). *MITRE ATLAS*. https://atlas.mitre.org/
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.6: Worked Example — The Review of the Assistant Prompt-Injection Incident*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.0.0/manuscript/chapters/ch19-post-incident-learning.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 21.2: Monitoring AI Applications and Agents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.0.0/manuscript/chapters/ch21-detection-response-ai.qmd
