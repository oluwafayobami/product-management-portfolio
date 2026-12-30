# Test evidence: internal scripted smoke test

**Internal testing, not customer validation.** These are scripted checks run against fictional data in a protected build. No customer or participant took part.

| Detail | Value |
| --- | --- |
| Date | 15 December 2026 |
| Run by | Me |
| Build tested | The protected experimental Email rehearsal (a separate build from the main assessment-to-plan preview) |
| Method | A scripted test run against the deployed protected build, using fictional data only |

## Results

| Verified scenario | Expected result | Observed result |
| --- | --- | --- |
| Unauthorised access | Denied | Passed. Page, API and image asset all denied without the correct access code |
| Deployed build matches the reviewed package | Match | Passed. Source commit and artifact fingerprint matched the reviewed package |
| Legacy data-saving routes | Blocked | Passed. Only the assessment and its assets were served; legacy and data-saving routes were blocked |
| Eligible fictional Email rehearsal | Exactly one setup task | Passed. One 30-minute, £0 setup task was added; the rest of the plan was unchanged |
| Skip Email rehearsal | No setup task | Passed. No Email setup task appeared in the plan |
| Zero-hours case | No executable plan | Passed. Readiness guidance returned; zero actions generated |
| Invalid weekly-hours value | Rejected | Passed. The request was rejected with an error |

## What this does not show
- It is one run on one date, against one build.
- It is not manual user-acceptance testing and not evidence of customer value or adoption.
- It does not cover the main assessment-to-plan preview. No results for that build are recorded here, and none are claimed.
- It is not approval for testing with external participants, which needs separate privacy and access approval.

*Build identifiers, hosting details and the test script are held privately.*

[Back to the artefacts](README.md)
