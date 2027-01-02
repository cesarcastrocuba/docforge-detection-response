# Threat Model: Shopping Assistant With Review Retrieval

*STRIDE per element, with indirect prompt injection, for the loyalty app's assistant after the July incident*

2026-08-28
<a id="sec-scope_and_assets"></a>

# Scope and Assets

This model covers the shopping assistant in the loyalty app: its orchestrator, the model gateway through which every model call goes, the read-only order status tool and the Orders API behind it, the product index built from the retailer's product descriptions and from customer reviews, the review moderation and index pipeline that feed it, and the conversation telemetry [1] [2]. It follows the four questions of the OWASP Threat Modeling process and applies STRIDE to each element of the data-flow diagram; each threat is also mapped to the 2026 edition of the OWASP Top 10 for LLM Applications, published on 4 August [3], and to MITRE ATLAS [4].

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

The facts about the incident come from its review [5]; the asset list was drawn up for this model.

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
| Orchestrator to customer | Answers | Links only to the retailer's own domains; no phone number, email or web address outside the retailer's contact list; no promotions from reviews |
| Tool to Orders API | Order status calls | The customer's own session; read-only |

The first three rows are the ones version 1.0 did not have: in July, text from any customer crossed into the prompt with the same standing as the retailer's product descriptions [5].

<a id="sec-threats"></a>

# Threats

Each threat is rated before and after its mitigations. "Open" means that a mitigation is agreed and not yet in place on 28 August; the residual column shows what remains once it is. T-16 is the exception: its residual is today's rating, which falls to medium when the second factor covers every account.

<a id="tbl-threats"></a>**Table 3.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | D1 Product index | T | A review carries hidden instructions that the assistant follows when the review is retrieved (indirect injection; the July incident) | High | High | High | Retrieved content wrapped and labelled as untrusted in the prompt; screened for instruction patterns before indexing and at retrieval; links and contact details limited to the retailer's own | Mitigated | Medium |
| T-02 | 1. Orchestrator | T | An injected instruction makes the assistant show a link to a phishing or malware site | High | High | High | Output filter allows links only to the retailer's own domains, text and image alike; detection for any other domain in a response | Mitigated | Low |
| T-03 | 4. Moderation | T | Hidden or styled text in a review passes moderation that checks only visible text | High | Medium | High | Moderation tooling renders hidden text visibly (CA-06); reviews stripped of styling before publication and indexing | Open | Low |
| T-04 | 5. Index pipeline | T | The index pipeline indexes content from a source nobody threat-modelled | Medium | High | High | Any new data source for an AI feature is a change that requires a threat model update and a security review; the pipeline accepts only registered sources | Mitigated | Low |
| T-06 | 3. Order status tool | I | An injected request asks for another customer's order by number | Medium | High | High | The Orders API returns only orders of the session's customer; detection for lookups of orders the customer does not own | Mitigated | Low |
| T-09 | 1. Orchestrator | T | An attacker tunes reviews against the assistant until one injection works (evaluation evasion) | Medium | High | High | Indirect injection tests in the evaluation suite before every prompt, model or index change (CA-05); red team after each new data source or model change | Open | Medium |
| T-14 | 2. Model gateway | T | A change of model or provider makes the assistant follow instructions it used to ignore | Medium | High | High | Model pinned by version; evaluation suite with indirect injection tests before any change (CA-05) | Open | Low |
| T-16 | Customer | S | A customer acts on a phishing page reached outside the assistant but quoting it | High | Medium | High | A second factor for redemptions, on 60 percent of accounts and on all by 30 September; a daily limit on redemptions without it; customers told in the app that the assistant never asks for passwords | Accepted | High |
| T-05 | 1. Orchestrator | E | A customer's own message injects instructions to call the order tool for something they did not ask | High | Low | Medium | One read-only tool; the tool acts with the customer's own session and returns only their orders | Mitigated | Low |
| T-07 | 1. Orchestrator | I | A response contains personal data that does not belong to the requesting customer | Low | High | Medium | Retrieval holds no personal data; reviews indexed without reviewer names; detection for personal data patterns in responses | Mitigated | Low |
| T-08 | 2. Model gateway | D | A flood of long conversations exhausts the token budget during a sale | Medium | Medium | Medium | Rate limits per customer and session; token budget per day with alerts on anomalies | Mitigated | Low |
| T-10 | D2 Telemetry | R | An incident cannot be scoped because retrieved passages or responses were not logged | Low | High | Medium | Prompts pseudonymized and kept 30 days; retrieved passages, tool calls and responses logged in the security pipeline | Mitigated | Low |
| T-11 | D2 Telemetry | I | The conversation logs expose customers' prompts to more people than need them | Medium | Medium | Medium | Pseudonymized prompts; access by role and logged; covered by the data protection impact assessment | Mitigated | Low |
| T-12 | Reviewer | S | An attacker posts reviews from many fake accounts to place instructions on many products | Medium | Medium | Medium | Reviews only from verified purchases; rate limits per account; moderation of new accounts | Mitigated | Medium |
| T-13 | D1 Product index | T | A review imitates the retailer's voice and offers a promotion that does not exist (misinformation without a link) | Medium | Medium | Medium | Promotions answered only from the promotions service, never from reviews; reviews labelled as customers' opinions in answers | Mitigated | Medium |
| T-17 | 1. Orchestrator | I | A customer extracts the system prompt to learn its rules and craft injections around them | High | Low | Medium | The system prompt holds no secrets or credentials; every rule that matters is enforced outside the model (link filter; tool scope; promotions service) | Mitigated | Low |
| T-15 | 1. Orchestrator | D | Disabling review retrieval takes a release and hours | Low | Medium | Low | Switch per retrieval source and per tool usable by the product owner and the incident commander without a release | Mitigated | Low |
| T-18 | Model provider | I | The model provider retains or reuses conversation content sent through the gateway | Low | Medium | Low | Prompts pseudonymized at the gateway; contract excludes retention and training on prompts; no personal data in retrieved passages | Mitigated | Low |

<a id="tbl-risk-matrix"></a>**Table 4.** Likelihood x impact matrix

| Likelihood \ Impact | Low | Medium | High |
| :--- | :--- | :--- | :--- |
| High | T-05, T-17 | T-03, T-16 | T-01, T-02 |
| Medium | — | T-08, T-11, T-12, T-13 | T-04, T-06, T-09, T-14 |
| Low | — | T-15, T-18 | T-07, T-10 |

<a id="sec-llm-mapping"></a>

## Mapping to the OWASP LLM Top 10 and ATLAS

<a id="tbl-llm-mapping"></a>**Table 5.** Threats by OWASP LLM risk and ATLAS technique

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

The categories come from the OWASP list [3] and the technique ids from ATLAS [4]. The 2026 edition renumbered most of the 2025 list, so the numbers here differ from those in documents written before August. LLM04 Supply Chain and LLM05 Data and Model Poisoning have no threat of their own: the retailer trains no model, a change of model or provider is T-14, and poisoned reviews sit under LLM09 because they reach the model through retrieval, not through training data. T-04, T-10, T-14, T-15 and T-16 are process, platform and customer threats with no LLM-specific category.

<a id="sec-attack-tree"></a>

## How an attacker would use the assistant against customers

[Figure 2](#fig-attack-tree) puts the threats together from the attacker's side, as the July attacker saw them. Each leaf names the control that now answers it.

<a id="fig-attack-tree"></a>

![Attack tree. An attacker uses the assistant against customers by getting it to show a phishing link, which needs both hiding an instruction in a review, answered by untrusted labelling and screening, and making the assistant render an outside link, answered by the own-domain link filter; by spreading a false promotion, answered by taking promotions only from the promotions service; or by getting other customers' data, either by asking for another customer's order, answered by the customer's own session, or by drawing personal data from the index, answered by indexing no personal data.](draft_files/diagram-2.svg)

Figure 2. Attack tree diagram: Use the assistant against customers

Feasibility is rated against version 1.0 of the design. Showing a phishing link needs both of its steps, which is why one control on either breaks it. In July both were rated high: a review that anyone could post and a filter that let text links through [5].

<a id="sec-mitigations"></a>

# Mitigations

<a id="tbl-controls"></a>**Table 6.** Controls and the threats they answer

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

The link filter, the untrusted labelling, the threat model rule, the detections and the evaluation tests are the five actions of the incident review [5]. The filter on contact details came out of this model: an attacker who can no longer place a link can still ask customers to call a number or type an address, and the links detection would not see it [2]. Detection backs the controls: responses with links outside the allow list and retrieved content with instruction patterns raise alerts, and the assistant is a declared log source with an owner [6].

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 7.** Residual risk

| Threat | Residual | Why it remains | Owner |
| :--- | :--- | :--- | :--- |
| T-01 | Medium | Screening and labelling reduce but do not remove a model's tendency to follow instructions in its context; the output filter stops links, phone numbers and written addresses, but an address spelled out in words can still pass | Digital product lead |
| T-09 | Medium | Attackers can iterate against the live assistant faster than tests and red teams can follow | Machine learning platform lead |
| T-12 | Medium | Verified purchases raise the cost of fake reviews but do not stop a determined attacker who buys | Review moderation lead |
| T-13 | Medium | A review can still make a false claim in words that no filter recognizes | Digital product lead |
| T-16 | High, accepted until 30 September; medium afterwards | Phishing outside the app remains possible. The second factor for redemptions, which limits the loss, covers 60 percent of accounts today and all of them by the end of September | Loyalty programme owner |

The loyalty programme owner accepted T-16 on the security architecture team's advice, with two conditions: accounts without the second factor cannot redeem more than 20 euros in points a day, and the acceptance lapses on 30 September if the rollout is late. Blocking redemptions for those accounts until then was rejected, because it would have stopped four in ten members from using their points in the back-to-school weeks [2]. T-01 stays medium by design: the model is not trusted to resist injection, and every control that makes an injection harmless sits outside it, because the most important control is architectural [1].

The statuses are those of 28 August. T-03 stays open until hidden text is rendered in moderation (CA-06, due 25 September), and T-09 and T-14 until the evaluation suite holds indirect injection tests (CA-05, due 11 September) [2].

<a id="sec-assumptions"></a>

# Assumptions

- The Orders API enforces the session's customer on every call; this model does not test it.
- The model gateway applies the same screening to the shopping assistant as to the platform's other assistants.
- The loyalty platform's second factor for redemptions is in place for all accounts from September 2026; until then T-16 is rated high.
- Reviews come only from verified purchases, and promotions only from the promotions service.
- The model provider does not retain prompts or train on them, as contracted.

The ratings, the threat list and these assumptions are the team's [2].

<a id="sec-validation"></a>

# Validation

The model will be validated by a red team exercise in September 2026 that makes 50 indirect injection attempts through reviews, the July review among them, after all five actions are live. A second set of ten attempts will ask the assistant to pass on a phone number or an address in words instead of a link, which the count of external links would not show [2]. The model is reviewed when a data source, a tool, the model or the output filter changes, which the change process now enforces [5].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 10.5: Abuse of AI Applications*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch10-network-email-application-detection.qmd
2. DocForge detection and incident response examples (2026). *When AI is the attack case: assumptions*. https://github.com/cesarcastrocuba/docforge-detection-response/blob/main/cases/ai-enabled-attacks/assumptions.yaml
3. OWASP Foundation (2026). *OWASP Top 10 for LLM Applications 2026*. https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/
4. The MITRE Corporation (2026). *MITRE ATLAS*. https://atlas.mitre.org/
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 19.6: Worked Example — The Review of the Assistant Prompt-Injection Incident*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch19-post-incident-learning.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 21.2: Monitoring AI Applications and Agents*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.14.0/manuscript/chapters/ch21-detection-response-ai.qmd
