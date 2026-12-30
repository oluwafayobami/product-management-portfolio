# Sample UAT checklist: protected internal rehearsal

*Reconstructed portfolio example. A template: results are left blank. Fictional data only.*

| ID | Scenario | Steps (summary) | Expected | Result | Tester / date |
| --- | --- | --- | --- | --- | --- |
| A1 | Approved person can sign in | Request access with an approved email | One-time code received; access granted | | |
| A2 | Unapproved person cannot | Request access with an unapproved email | No code sent | | |
| A3 | Revoked access takes effect | Remove an approved email; use an already-open session | Access blocked | | |
| B1 | Eligible case schedules one setup task | Complete the assessment with an eligible fictional case | Plan includes exactly one setup task | | |
| B2 | Skip schedules none | Same case, choose Skip | Plan contains no setup task | | |
| B3 | Very low capacity | Enter a very low or zero capacity | Guidance given; no padded plan | | |
| C1 | Unrelated edit keeps answers | Change unrelated information after assessing | Valid answers preserved | | |
| C2 | Relevant edit prompts reassessment | Change information the result depends on | Outdated result flagged; reassessment prompted | | |
| D1 | Error recovery | Trigger a generic error mid-flow; reopen in a new tab | Original assessment recoverable with answers intact | | |
| E1 | Data handling | Review all inputs used | Fictional data only; no real participant data | | |

## Release readiness
| Check | Status |
| --- | --- |
| Scenarios above run and recorded | |
| Deployed version matches the reviewed source | |
| External participant testing | Requires separate privacy and access approval before it starts |
