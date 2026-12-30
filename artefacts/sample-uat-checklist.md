# Sample UAT checklist: protected internal preview

*Reconstructed portfolio example. A template: results are left blank. Fictional data only. This checklist covers the main assessment-to-plan preview; experimental features are tested separately and are not part of it.*

| ID | Scenario | Steps (summary) | Expected | Result | Tester / date |
| --- | --- | --- | --- | --- | --- |
| A1 | Approved person can sign in | Request access with an approved email | One-time code received; access granted | | |
| A2 | Unapproved person cannot | Request access with an unapproved email | No code sent | | |
| A3 | Revoked access takes effect | Remove an approved email; use an already-open session | Access blocked | | |
| B1 | Assessment returns ranked findings | Complete the assessment with a fictional business | Ranked list, each item explained | | |
| B2 | Planning is a separate step | Finish the assessment, then open planning | Clearly labelled, separate step; assessment unchanged | | |
| C1 | Zero hours, no budget | Enter 0 hours and £0 | No plan; honest guidance | | |
| C2 | Zero hours, positive budget | Enter 0 hours and a budget | Still no plan; guidance explains budget alone does not create capacity | | |
| C3 | Hours but no budget | Enter positive hours and £0 | Only genuinely zero-cost actions | | |
| C4 | Low but non-zero capacity | Enter a small number of hours and a budget | A smaller feasible plan; no padding | | |
| C5 | Hours and budget | Enter both | Plan fits both; unallocated budget is acceptable | | |
| D1 | Conditional Email-readiness question | Complete a case that genuinely triggers it; then a case that does not | Appears only when triggered; never forced; no executable Email setup task in this build | | |
| E1 | Unrelated edit keeps answers | Change unrelated information after assessing | Valid answers preserved | | |
| E2 | Relevant edit prompts reassessment | Change information the result depends on | Outdated result flagged; reassessment prompted | | |
| F1 | Error recovery | Trigger a generic error mid-flow; reopen in a new tab | Original assessment recoverable with answers intact | | |
| G1 | Data handling | Review all inputs used | Fictional data only; no real participant data | | |

## Release readiness
| Check | Status |
| --- | --- |
| Scenarios above run and recorded | |
| Deployed version matches the reviewed source | |
| External participant testing | Requires separate privacy and access approval before it starts |
