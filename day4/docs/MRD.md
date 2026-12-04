# Market requirements: PolicyDesk

> **Status:** Staff interviews have not yet been logged here. Pilot targets and operational estimates are marked `[ASSUMED]`; local Day 1 test/eval baseline figures are marked `[MEASURED]`.

## Problem & Current Workarounds
When employees need a company rule (leave, travel, passwords, vendor payment limits), they either dig through long policy documents or message HR, IT, and Finance directly. Finding an answer takes too long, and different people often give slightly different replies. Meanwhile, support agents repeatedly answer the same policy questions instead of handling real issues, and administrators have no audit trail showing who asked what or which rules changed.

## Users
| User | What they need | Current pain / workaround |
| --- | --- | --- |
| Employee | A short, accurate answer with a source citation they can verify | Searches scattered files or asks colleagues/support in chat |
| Support agent | Fewer repetitive policy questions and cleanly routed tickets | Answers the same questions every day and manually triages unclear requests |
| Administrator | Access control, predictable cost, and a tamper-evident audit log | Cannot see who accessed sensitive rules, what was asked, or total AI spend |

## Intent
Staff get a cited policy answer strictly from documents they are allowed to read, and can raise a routed helpdesk ticket (only after confirming) when no document answers their question.

## Alternatives (Including Doing Nothing)
| Option | Strengths | Weaknesses |
| --- | --- | --- |
| Do nothing | Zero build or running cost (`$0` `[ASSUMED]`) | Staff time wasted and inconsistent answers continue |
| Better folder search or static FAQ page | Low cost, predictable | Users still have to read long pages and may still message support |
| Buy an off-the-shelf tool | Faster initial rollout | Per-seat cost, third-party data residency, and vendor lock-in |
| Build PolicyDesk | Enforces tenant/department access before AI sees text; team learns the stack | Engineering time and ongoing model/hosting cost |

## Success Measures
| Metric | Value | Status | Notes |
| --- | --- | --- | --- |
| Pilot questions answered with a valid, correct citation | `60%` | `[ASSUMED]` | Pilot target across real staff questions |
| Reduction in repeat helpdesk questions after `1` month | `30%` | `[ASSUMED]` | Pilot target (`1` month `[ASSUMED]` timeframe) |
| Answers leaking a restricted document | `0` | `[ASSUMED]` | Zero-tolerance pilot target |
| Golden evaluation suite (offline baseline) | `50` cases, `100%` status/citation/fact accuracy, `0` access leaks | `[MEASURED]` | Verified via `python -m scripts.evaluate` on Day 1 |
| Automated test suite baseline | `136` tests passing | `[MEASURED]` | Verified via `python -m pytest` on Day 1 |

## Stop Conditions
Stop or pivot the pilot if any of these occur:
1. Fewer than `40%` `[ASSUMED]` of pilot questions receive a correct, cited answer after `2` `[ASSUMED]` rounds of retrieval/prompt fixes.
2. Any confirmed access-control leak (`> 0` `[ASSUMED]`) occurs that cannot be fixed and locked down with an automated regression test.
3. Monthly running cost exceeds the value of staff time saved (requires interview/pilot baseline `[ASSUMED]`).

## Staff Interview Plan (Target: `5` `[ASSUMED]` Staff Members)
Record answers before replacing `[ASSUMED]` numbers above:
1. Tell me about the last time you looked for a company rule. What did you do first?
2. How many minutes did it take `[ASSUMED: needs timing]`, and how did you verify the answer was right?
3. What would make you distrust an automated answer, even with a source link?
4. When no rule exists, what makes raising a ticket annoying today?
5. Which policy topics are too sensitive or personal to ever send to an external AI model?
