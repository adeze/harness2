## Scaling thematic review with decision models

### Topic mix and claims across communities

Freeze the eligible posts for each community and date window. Apply the same versioned topic definitions to each eligible post. Include the title and available body, record missing context, and count a post once per proposed topic. Report eligible, assessed, sufficient-context and failed counts. Label the denominator and distinguish an observed proposal rate from prevalence when coverage is incomplete. Multiple topic shares can sum to more than 100%.

A topic identifies subject matter. A claim records a specific proposition expressed or quoted in a passage. For each relevant reply, identify the proposition it addresses and whether it endorses, challenges, qualifies, quotes or leaves it unresolved. Keep separate decisions when one reply treats two claims differently. Preserve source version, passage anchor and reply path. Similar embeddings suggest candidates. A dated crosspost, citation or other evidenced link supports a claim that an idea travelled between communities.

Assess accuracy on an independently labelled probability sample from the eligible population, including confident outputs and abstentions. Report sample size, exact topic-set agreement and uncertainty, plus per-topic precision and recall where supported. Prioritize ambiguous cases separately for diagnostic review. Retain receipts and check storage readback before describing results as available in the graph.

A topic-membership score and the model's confidence that its answer is correct are distinct quantities. Keep elicited confidence tied to the specific decision that produced it. Use human labels to check calibration before interpreting a score as an error probability. Compare coverage as well as accuracy on decided labels; one provider can appear more accurate by withholding difficult cases. Recheck present visibility before showing sources to reviewers. Preserve sampled unavailable items as unresolved without quoting them or substituting another post.

### Reusable batch execution

For bounded studies that read warehouse content and return labels, prefer an on-demand declarative workflow invoking the supported warehouse function. Freeze source IDs and text digests, pin model and taxonomy, recheck availability and isolate the job from collection. Queue independent batches only when throttling or backpressure is necessary. Keep enough information to distinguish a native categorical output from a scored decision. Record newly assessed and reused rows, actual query bytes and separately settled inference cost. Replaying an unchanged study should yield the same distinct stored rows with zero additional model submissions. Compare providers on identical source hashes; agreement is a different measure from human-labelled accuracy.

### Moderation review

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
