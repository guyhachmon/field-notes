# AI pre-review

**Decision status — pending human review**  
Adapted from [Don’t clone your coworkers. Let AI be something new.](https://guyhachmon.com/writing/dont-clone-your-coworkers/) by [Guy Hachmon](https://guyhachmon.com/about/).

Use this when someone asks an AI to “review this like our principal architect.” The output should give the architect a question worth answering. A prediction about what they might say carries no approval.

## Copy into the review request

> Identify yourself as the AI reviewer. Review the proposal against the supplied criteria using only the approved sources. If a criterion or source is missing, ask for it or mark the relevant claim unverified. Do not impersonate a colleague. Give the most consequential objection first. Quote the relevant passage or provide its precise location, explain the inference, and identify a test that would change your assessment. Include one risk the criteria might miss. Carry the decision status, scope and supporting evidence into every handoff. Leave the human decision record untouched.

| Input | Fill in before review |
| --- | --- |
| Proposal and revision | |
| Decision being requested | |
| Person accountable for the decision | |
| Criteria, thresholds and exceptions | |
| Approved sources and versions | |
| Excluded or sensitive material | |
| What changes would require another review? | |

## AI reviewer’s output

Repeat this block for each material objection. Keep facts and inferences separate.

- **Source and passage** —
- **Criterion** —
- **What the evidence establishes** —
- **What I infer and why it matters** —
- **What would change my assessment** —
- **Unresolved question for the owner** —

## Worked example · fictional database migration

The proposal requires recovery within 15 minutes. Section 4 says an empty database was restored in 6 minutes. The migration removes a column that older clients still read.

**AI pre-review · pending human review**

The six-minute test establishes how long the empty restore took. It leaves two questions open. Can the team restore production-scale data in time? Can the previous client still read the restored records?

Run the rollback on a production-sized synthetic dataset, including writes after cutover. Time recovery until the previous client can read and write again. Record elapsed time and any lost writes. A passing result would resolve the timing objection. The owner still needs to specify acceptable data loss.

## Human decision record

Only the accountable person completes this section. If it is blank, the decision remains pending.

| Field | Human entry |
| --- | --- |
| Decision, owner and date | |
| Proposal revision and scope | |
| Evidence and reasoning | |
| Conditions, expiry and reasons to reopen | |
| Link to the authoritative decision | |

**Handoff check** — Ask a second reader to identify who decided what, from which record and for which revision. In the worked example, the correct answer is that no one has approved the migration.
