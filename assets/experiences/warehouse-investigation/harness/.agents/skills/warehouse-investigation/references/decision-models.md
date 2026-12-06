## Scaling thematic review with decision models

Use the warehouse to count eligible comments, reconstruct direct parents and locate dated moderator actions. Retrieve candidates through several routes: thematic questions, exact references, semantic neighbours where vector coverage is measured, and sampled replies outside the candidate set. Deduplicate by thread and observation before inference. Record eligibility and yield for each route. A missing early parent makes a context-dependent question unanswerable.

Send the decision provider a minimal packet with role-labelled turns, quotation boundaries and an explicit action target. Political agreement with a representative body, a claim that only some members of a group are authentic, and an allegation of concealed financial control require separate questions. Include examples of legitimate institutional criticism and replies rejecting collective blame. Treat a moderator speaking personally, a team notice elsewhere in the thread and a moderator action on the focal comment as three different observations.

Use the owning project’s registered decision contracts for TypeSafe/Jev or OpenAI Decisions. Run independent questions together on frozen packets, retain provider version and usage, and compare with context-checked human decisions on held-out threads before expanding. Estimate cost per additional verified exchange, including abstentions and duplicates. Use verified source passages and observed actions for reporting; model output only prioritises review.

For RBA moderation audits, replay the v2 comment contract in
`truthguard_decision_contracts/comment_review.py` via
`tools/platform-cli/investigations/triage/decisions.py`. Name the provider that
ran (TypeSafe/Jev or OpenAI Decisions). Check each retained provider manifest
and receipt against its snapshot hash. Join `comparison.json` to the frozen
candidate ledger by case ID. The attack axes describe only the focal speaker.
For each reviewed case, record the reply direction, source and date, contrary
evidence, and reviewer conclusion alongside the original model choices. Preserve
held rows and reasons in the denominator. Record whether a human actually
reviewed the evidence; a local rule or assistant recheck is a separate result.
The comparison's unattributed choices provide no source citations.
