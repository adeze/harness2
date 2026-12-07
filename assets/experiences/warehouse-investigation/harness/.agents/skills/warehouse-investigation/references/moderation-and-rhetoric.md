## Semantic and moderation judgments

- Preserve original transport fields and the ingestion-derived status separately.
  Body `[deleted]`, body `[removed]`, author `[deleted]` and `[unavailable]` differ.
  A derived `removed_by_mod` enum does not identify a named human moderator; evidence
  may instead concern AutoModerator, Reddit admin, another tool or an unresolved actor.
  Preserve authenticated/anonymous transport and account-specific visibility limits.
- Public distinguished moderator comments, stated reasons, rule versions and state
  transitions are auditable observations even if private action/report logs are absent.
  Separate observed action, stated justification, report receipt, review acknowledgement
  and later outcome. Missing logs do not prove either no moderation or deliberate inaction.
- Classify rhetoric with full source/target/quotation context. A lexical hit is a
  retrieval candidate, not a harassment label. Sarcastic counterspeech, substantive
  criticism, personal abuse and unsupported payment allegations can coexist.
- Apply affiliation tests symmetrically. A documented advocacy-group award is source
  context, not proof of membership, payment, editorial control or false reporting.
  Neither Jewish identity nor pro-Palestinian advocacy establishes paid propaganda.
  Retain a user's stated mirroring rationale and chronological antecedent separately
  from whether the later reply itself satisfies the same civility standard.
- If Jev is available, use registered context-gated questions, versions and retained
  request/response receipts. Separate model proposal, independent cross-check and user
  review. These development contrasts are not human-approved labels or protected tests.

When criticism of moderators and a sanction appear together, reconstruct the direct
parent, reply, subsequent response and notice target by ID. Distinguish a team
signature, a distinguished reply and an ordinary account comment. For each visible
speaker, identify the substantive point, any personal attack, and any correction
or escalation. Apply the same civility standard to both. Distinguish a hypothetical
ban, a participant's report, a moderator's account of prior discipline and a verified
action. If a missing turn could change the judgment, state which conclusion stays open.

Reconcile disputed items using status-only warehouse observations and dated public
markers. Record status at first and last capture, any observed transition, and the
current marker for the same ID. A live capture followed by a removal marker bounds
the change; an item already removed at first capture has no observed live state.
Do not retrieve or reconstruct unavailable wording. A collapsed branch or “more
replies” count gives no deletion count. Report a displayed score with its source
and observation date; a score of −60 does not reveal 60 downvotes or who voted.

## Thematic and narrative analysis of Reddit threads

Every Reddit thread analysis covers the submission and its conversation. Identify the publisher’s frame, any additions by the submitter, and the claims commenters introduce, qualify, contest or correct. Use participant roles to follow a speaker across replies. Distinguish personal speech from distinguished moderator action. Do not infer identity, private belief or intent from participation.

Trace each central reading through verified relationships: article linked by submission, comment replying to parent, speaker quoting a source, or reply challenging a claim. Describe the theme in plain language and the narrative in concrete terms: who acts, what happened, what cause or motive is alleged, and what evidence supports the transition. Include the strongest contrary branch or explicitly record missing context. A comment in a parallel branch is not a reply to the focal comment. Keep document references, reply edges and interpretive relationships distinct in any graph output.

In the reader-facing analysis, tie each finding to a passage and explain how the exchange changes its meaning. Attribute each claim to the appropriate speaker. Count distinct threads separately from branches, authors and posts about them. Describe purposive qualitative coverage; prevalence, coordination and diffusion require independently validated denominators or edges.

For weekly accusations of paid advocacy, start with the evidence-pack definitions. Record the corpus, unit, local week boundary, partial weeks, missing coverage, and whether the date is publication or observation. Deduplicate repeated observations before counting. Report the unique union of overlapping term families, separate submissions from comments, and label single-author totals as such. A community-wide wording screen needs a separate contextual review before it can support a rate of personal attacks.

For terms such as *hasbara*, *shill*, or *shekels*, inspect the parent and direct response. Distinguish a claim about organised messaging from an accusation directed at a participant. Record quotation, denial, literal currency, unrelated political targets, and any independent evidence of payment. Link a moderator action to the exact item it addresses. Record a report receipt, visible status and private sanction as separate facts.


### Whole-thread review

For each reported or controversial thread selected for full review, follow all available public reply continuations. Reconstruct depth from the actual parent edges, including continuations that reset displayed depth. Verify root reachability, missing parents, cycles and duplicate IDs. Compare distinct IDs and reply edges across the public snapshot, raw ingestion, normalized tables and the assessed output. Keep a private manifest of every readable item reviewed and each item held, with reasons. Include claims, counterexamples, ordinary replies and changes of position at every depth. Record check time, public counter, readable and unavailable IDs, unexpanded groups and fetch failures. A counter difference alone cannot identify missing items. Call a partial, sampled or keyword-only review partial. Do not retrieve or reconstruct unavailable text. Keep write-ups and submitted reports distinct when deduplicating earlier cases.
