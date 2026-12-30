# Visentiq | From product discovery to MVP validation

**Role:** Product Manager  
**Period:** May 2026 – Present  
**Sector:** B2B SaaS · Small business · Marketing technology  
**Stage:** Early-stage development and controlled internal validation

## Summary

- **Role:** Product Manager on an early-stage B2B SaaS product. I own product delivery and technical verification, collaborating with my partner at Visentiq on material product strategy, roadmap, scope and commercial decisions.
- **Problem:** Small businesses with limited time and budget need to know where to focus their marketing effort and what they can realistically do.
- **Key decisions:** Recommend only feasible work; preserve valid answers when unrelated information changes; keep internal validation separate from customer release.
- **Verified so far:** Exploratory research (78 responses, 74 retained) shaped a narrower MVP. Planning was tested against fictional scenarios, including zero-capacity cases. A targeted fix was merged after the automated regression suite passed. A protected internal preview was verified against its source version.
- **Not yet established:** Customer adoption, revenue and retention.

## Product context

Visentiq is a marketing decision and planning product designed to help small businesses identify where to focus their efforts and translate insights into practical work. Business owners with limited time and budgets need to understand which activities deserve their attention, why they matter, and what they can realistically accomplish.

## My contribution

I own product delivery and technical verification, collaborating with my partner at Visentiq on material product strategy, roadmap, scope and commercial decisions. My responsibilities include product requirements, MVP definition, backlog prioritisation, agreeing acceptance criteria, technical review coordination, product testing and release readiness.

I contribute to research interpretation, competitive analysis and product governance. AI-assisted tools are used in development and review; the split is set out under Product delivery below.

## Discovery and problem validation

Our research included a separate 10-response survey pilot and 78 main-study responses, with 74 operating-business responses retained for core analysis.

The findings indicated recurring challenges around customer acquisition, unclear marketing direction and turning advice into practical execution. Prioritised action planning and identifying messaging gaps were among the most valued proposed capabilities.

![Bar charts of the top three reported marketing challenges and the top three most valued proposed capabilities among 74 core respondents.](assets/research-findings.svg)

These were exploratory, targeted samples, not representative estimates of UK SME demand. Some participants appeared in both survey rounds; the research supports further validation, not product-market fit or paying-customer claims.

## From insight to product strategy

I helped translate research findings into controlled requirements, a narrower development roadmap and a structured assessment-to-plan journey.

We separated two development horizons:

- **Initial MVP:** Test whether the core assessment, recommendations and planning experience is understandable and useful.
- **Commercial product:** Progressively introduce broader capabilities when customer evidence and operational readiness support them.

We deferred functionality that was not essential to testing the initial value proposition.

### From findings to decisions

*Reconstructed portfolio summary. Research was exploratory and targeted (core sample n=74), not representative of all UK SMEs. Findings are shown beside decisions; a link is claimed only where the records document one.*

| Research finding (sample stated per row) | What the study recommended | Approved product decision | Relationship |
| --- | --- | --- | --- |
| 41/74 core respondents (55.4%) said they do not reach enough potential customers | Frame the problem as decision clarity and prioritisation, not simply "lack of marketing" | Assessment that produces ranked priorities | Consistent with; the decision records do not cite this finding as the reason |
| 32/74 (43.2%) valued a prioritised 30/60/90-day plan | Make the 30/60/90 plan a flagship workflow | A separate planning step that produces a deterministic 30/60/90-day plan | Consistent with; the decision records do not cite this finding as the reason |
| 32/74 (43.2%) valued identifying positioning and message gaps | Put positioning diagnosis near the front of the product logic | Positioning and message-gap findings in scope, supported by a dedicated message check | Consistent with; the decision records do not cite this finding as the reason |
| 37/78 main-study respondents (47.4%) were one-person businesses; cost, time and complexity were material barriers; 2/74 core respondents (2.7%) selected a marketing agency as a current approach | Keep the product easy for very small businesses; tailor to time, budget and capacity | Narrow first release for owner-led service businesses; one aggregate weekly-capacity input; team and agency workflows deferred | **Documented**: the decision cites the study |

**Prioritised:** diagnosis, ranked priorities, a feasible 30/60/90-day plan.
**Deferred:** team and provider/agency workflows, accounts and persistent profiles, action tracking, benchmarking.

**Caution:** "Recommendations suited to time, budget and capacity" was selected by only 17 of 74 (23.0%) as a top-three capability, so it was not a top-ranked feature request. The capacity decision rests on the barriers and sample profile above, not on that ranking.

## Three product decisions

### 1. Prioritise feasible work over feature volume

**Challenge:** A recommendation can be relevant but unrealistic for a business with limited time or budget.

**Decision:** My partner at Visentiq and I jointly approved a resource-aware planning approach. Work should be recommended only when its requirements and dependencies can reasonably be met. Where constraints prevent execution, provide appropriate guidance or defer work rather than inventing a plan.

**Outcome:** A bounded planning experience was implemented and tested against fictional scenarios including limited-resource and zero-capacity cases.

```mermaid
flowchart LR
    A["Business declares<br/>available capacity"] --> B{"Do the work's<br/>requirements and<br/>dependencies fit?"}
    B -- Yes --> C["Include in<br/>the plan"]
    B -- No --> D["Give guidance<br/>or defer the work"]
    A -. "zero capacity" .-> D
```

*Illustrative summary of the approved rule, not a system diagram.*

### 2. Reduce unnecessary user friction

**Challenge:** A product review demonstrated that editing unrelated information unnecessarily reopened a readiness assessment.

**Decision:** I approved a targeted change to preserve valid answers when unrelated information changed, while requiring reassessment when relevant information became outdated.

**Outcome:** The change was merged after the automated regression suite passed. This is implementation-verification evidence, not measured customer satisfaction.

```mermaid
flowchart LR
    subgraph Before
        direction LR
        B1["Edit unrelated<br/>information"] --> B2["Readiness assessment<br/>reopened"]
    end
    subgraph After
        direction LR
        A1["Edit information"] --> A2{"Relevant to the<br/>assessment?"}
        A2 -- No --> A3["Valid answers<br/>preserved"]
        A2 -- Yes --> A4["Reassessment<br/>required"]
    end
```

*Illustrative summary of the approved change.*

### 3. Separate internal validation from customer release

**Challenge:** Technically functional software is not automatically ready for external customer testing.

**Decision:** My partner at Visentiq and I approved a separately scoped, protected internal rehearsal with fictional data and defined acceptance criteria. External access remained subject to separate approval and governance requirements.

**Outcome:** The reviewed deployment was verified against its source version, fictional scenarios were exercised and access and data-handling restrictions were checked.

## Product delivery and technical collaboration

- Version-controlled product requirements, specifications and decision records.
- Translation of product requirements into business rules, validation and edge cases.
- Commissioned AI-assisted implementation reviews, used the findings to inform release decisions, and personally tested agreed product behaviour.
- Backlog reconciliation with implementation evidence.
- Hands-on internal product testing.
- Deployment and release-readiness verification.

### Working with AI-assisted tools

Development and technical review involve AI-assisted workflows, so the split is explicit.

| Mine | AI-assisted |
| --- | --- |
| Defined feature scope and agreed expected behaviour with my partner at Visentiq | Helped develop proposals and compare options |
| Made product and release decisions jointly with my partner at Visentiq | Reviewed the implementation and flagged issues; I decided what to act on |
| Set up and tested a protected internal preview, including access controls | Guided setup and checked the deployed configuration |
| Tested fictional end-to-end scenarios by hand and checked the results against expected behaviour | Helped troubleshoot errors and check outputs |

My technical exposure includes GitHub, Cloudflare and Supabase-based infrastructure through product ownership, AI-assisted development and verification.

## Outcomes and measures of success

### Verified progress

- Completed primary market research and established an initial target market.
- Defined a controlled MVP and prioritised its core capabilities.
- Progressed from research and specifications to a testable, protected product preview.
- Established documented product decisions and verification processes.
- Completed internal functional checks and identified dependencies before external validation.

### Future validation measures

| Measure | How it would be assessed |
| --- | --- |
| Assessment completion | Completed assessments / assessment starts |
| Unaided understanding | Observed users correctly explaining the output without coaching |
| Recommendation usefulness | Relevant user feedback and observed choices |
| Real-world action completion | Completed supported actions and recorded blockers |
| Pilot conversion and retention | Paid adoption and repeat usage, measured after rollout |

These are planned measures, not achieved customer outcomes. Commercial adoption, revenue growth and retention have not yet been established.

## Selected portfolio artefacts

These are simplified, reconstructed summaries of real work, not copies of internal requirements, test logs, source code or research records.

Sanitised examples of a PRD, backlog, decision record and UAT checklist are in the [artefacts folder](artefacts/README.md).

**Product journey**

```mermaid
flowchart LR
    A["Business<br/>context"] --> B["Assessment"] --> C["Findings"] --> D["Prioritised<br/>work"] --> E["Feasible<br/>plan"]
```

| Requirement | Example acceptance criterion | Evidence status |
| --- | --- | --- |
| Respect available resources | Recommended work fits declared capacity; unsupported work is deferred. | Bounded fictional scenarios exercised. |
| Preserve valid user input | Unrelated edits do not unnecessarily reset completed answers. | Targeted fix merged and regression-tested. |
| Revalidate changed information | Relevant changes invalidate outdated results and prompt appropriate reassessment. | Product rule and regression verification recorded. |
| Protect internal rehearsal data | Internal scenarios use fictional data in a protected preview. | Internal access and data-handling checks recorded. |

### Release-readiness summary

| Check | Status within approved internal scope |
| --- | --- |
| Scope and requirements reviewed | Complete |
| Defined functional scenarios checked | Complete |
| Regression verification for the reviewed change | Complete |
| Private deployment source/version verified | Complete |
| External participant testing | Requires separate privacy and access approval before it starts |

A successful internal rehearsal is not evidence of customer adoption, production release or legal compliance.

## Reflection

Building Visentiq has strengthened my ability to connect customer discovery, commercial strategy, structured requirements and technical execution. A product must be judged not only by whether it functions as specified, but by whether it helps customers make better decisions.

[Back to portfolio](README.md)

*This case study presents selected professional contributions without disclosing proprietary logic, private source code, participant-level research or sensitive operational information.*
