# Sample UAT checklist: protected internal preview

*Reconstructed portfolio example. A template: results are left blank. Fictional data only. The scenario table covers the main assessment-to-plan preview; an experimental build is tested separately (see the comparison below).*

| ID | Scenario | Steps (summary) | Expected | Result | Tester / date |
| --- | --- | --- | --- | --- | --- |
| A1 | Approved person can sign in | Request access with an approved email | One-time code received; access granted | | |
| A2 | Unapproved person cannot | Request access with an unapproved email | No code sent | | |
| A3 | Revoked access takes effect | Remove an approved email; use an already-open session | Access blocked | | |
| B1 | Assessment returns ranked findings | Complete the assessment with a fictional business | Ranked list, each item explained | | |
| B2 | Planning is optional and separate | Finish the assessment, then request a plan | Only users who ask move to a clearly labelled, separate planning step; assessment unchanged | | |
| C1 | Zero hours, no budget | Enter 0 hours and £0 | No plan; honest guidance | | |
| C2 | Zero hours, positive budget | Enter 0 hours and a budget | Still no plan; guidance explains budget alone does not create capacity | | |
| C3 | Hours but no budget | Enter positive hours and £0 | Only genuinely zero-cost actions | | |
| C4 | Low but non-zero capacity | Enter a small number of hours and a budget | A smaller plan if feasible work exists; otherwise guidance only; no padding | | |
| C5 | Hours and budget | Enter both | Plan fits both; unallocated budget is acceptable | | |
| D1 | Conditional Email-readiness question | Complete a case that genuinely triggers it; then a case that does not | Appears only when triggered; never forced; no executable Email setup task in this build | | |
| E1 | Unrelated edit keeps answers | Change unrelated information after assessing | Valid answers preserved | | |
| E2 | Relevant edit prompts reassessment | Change information the result depends on | Outdated result flagged; reassessment prompted | | |
| F1 | Error recovery | Trigger a generic error mid-flow; reopen in a new tab | Original assessment recoverable with answers intact | | |
| G1 | Data handling | Review all inputs used | Fictional data only; no real participant data | | |

## Expected differences between two separate builds

These are two distinct builds with different approved purposes. They are not one release, and neither is customer-tested functionality.

| Scenario | Main assessment-to-plan preview | Experimental Email rehearsal |
| --- | --- | --- |
| Approved access | Access granted | Access granted |
| Unauthorised access | Blocked | Blocked |
| Eligible Email case | No setup task | One setup task, subject to eligibility and capacity |
| Email skipped | No setup task | No setup task |
| Zero available hours | Readiness guidance only | Readiness guidance only |

The scenario table above tests the main assessment-to-plan preview only.

## Release readiness
| Check | Status |
| --- | --- |
| Scenarios above run and recorded | |
| Deployed version matches the reviewed source | |
| External participant testing | Requires separate privacy and access approval before it starts |
