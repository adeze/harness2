---
name: warehouse-investigation
description: Investigate discussion and moderation patterns using scoped evidence and matched comparisons, and prepare reviewed findings for Reddit publication.
---

Use the owning repository's established query, archive and Jev contracts. This skill
is a proposed lesson from an external case, not an evaluated classifier or authority
to acquire new data, spend money, publish or train. Inspect the synthetic development
contrasts in `scripts/development_contrasts.json` before adapting the workflow.

## Evidence acquisition and identity

1. Start from warehouse metadata and retained evidence; live-platform retrieval fills
   named gaps. Record collection coverage, snapshot cutoff, schema and source receipts.
2. A current mirror can lag append-only observations. Project only required columns,
   prune observation partitions and deduplicate deterministically. Keep publication,
   observation, transport capture and reconciliation timestamps distinct. Do not treat
   `observed_at` as capture time when the pipeline copied publication time into it.
3. Reconstruct parent, reply and return paths through to all captured descendants.
   Join exact governed comment + parent-post + physical-source tenant identities;
   use the owning resolver for normalization and reject collisions or mismatched
   parents. Physical tenant provenance is not invented global analytical authority.
   Calculate path depth from links when stored depth resets. Disclose missing parents,
   truncated bodies and reported-versus-captured thread counts.

## Verifying coverage and repairs

For each requested month, state which clock defines membership and which unit is counted. Measure eligible source posts, captured comments, observable reply edges and repeat observations separately. An item first captured later can establish presence without recovering its earlier state. Use exact subreddit and tenant keys, and reconcile overlapping physical sources before adding counts.

For follow-up checks, count distinct initially eligible posts with a full opportunity for the intended revisit. Report the numerator, denominator, time interval and cutoff. A missing revisit does not identify a failed job. Check the subscription's last successful ingest separately from historical revisit coverage.

For a known thread, start with its verified replay and refresh evidence only where needed. Use the searchable corpus for discovery across threads. Check collection, Atlas materialization and any Dataplex quality scan as independent jobs. A completed quality scan alone does not establish current or complete serving coverage. Tie recurring materialization to a named consumer and freshness requirement.

For archive reconciliation, filter the raw ingestion index by the receipt-date partition and governed entity key. Save the pointer manifest once. Verify selected object generations and storage checksums, then confirm the expected entity occurs inside each envelope. A null pointer is an archive-link gap. Keep object integrity, source payload hashes and historical collection coverage as separate findings.

When investigating repetition, count duplicate serving keys, repeat acquisitions of one item, and distinct submissions sharing a headline or article URL separately. Preserve dated state changes. For a multi-community repair, freeze the affected monitored keys and dates, stage the canonical rows, retain a recoverable preimage, and verify post-write key uniqueness and unchanged out-of-scope data. A zero-change replay verifies idempotence.

Check three independent questions: did collection capture the items, did the derived table reproduce the captured history, and can the retrieval surface find the eligible items? For a repaired table, check frozen inputs, scope and cutoff, exact reconciliation, out-of-scope preservation and subsequent drift. For disputed posts, look up exact keys in a later receipt. A miss in a topic-filtered export is inconclusive. Name unresolved items and distinguish a historical verification from a live health check. Repeat a repair only for a demonstrated discrepancy, then verify the same scope again.

## Searching a corpus by embeddings

1. Inspect the available objects and their freshness. Identify the embedded unit (article, submission, comment or thread), model/version, dimensions, distance metric, scope keys and publication window. Measure how many eligible distinct items have compatible, usable vectors before interpreting search coverage. Check the serving table behind the search function: a populated global index can still yield zero eligible rows for a community and month.
2. Search with contrasting examples, including corrections and substantive disagreement. Verify the deployed query-model endpoint against the model that actually produced the stored vectors. Matching dimensions and a view’s declared model name do not prove compatibility. Prefer stored same-model vectors for seed-based search. Record seed or query, filters, metric, top-k, deduplication and source receipt. Label lexical or local statistical retrieval accurately. A generated conversational answer is a lead until its SQL, scope, evidence and execution receipts can be inspected.
3. Verify a bounded sample of hits against the submission, direct parent and replies. Separate search rankings from labels and prevalence. Report eligible units, omissions, distinct retrieved threads and verified cases. If paid scans or new inference are outside scope, use retained results and record what still requires execution.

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

## Comparisons, cost and reporting

- Match both arms to identical thread/date support and state denominators. Threads
  containing the focus account are not necessarily threads with a captured reply to
  that account. Account for wording, nesting, timing and incomplete attribution.
- Scores are reception snapshots, not vote counts or moderator approval. Repeated
  participants are not proof of coordination. A cohort selected for negative scores
  cannot independently validate negative reception; keep exposure and outcome separate.
- Dry-run every query; enforce hard per-job byte caps and a persistent cumulative
  ledger under the task-approved ceiling. Reserve unresolved jobs, settle failures,
  retain all job IDs and costs, and do not auto-retry. A prior case's 200 GiB ceiling
  grants no budget to a new task. Use local cached artifacts for repeat analysis.
- Share one ledger across workers. Save the minimum reusable, access-controlled result with its SQL, parameters, cutoff, job ID and actual billed bytes. Reuse it for repeated analysis, subject to source retention and deletion rules. Keep enough authorised budget for rollback and verification before admitting a write.
- Retain immutable source snapshots with hashes and separate private evidence from
  public derivatives. Report observed facts, interpretations, alternatives and gaps.
  Phrase a governance-audit recommendation as a recommendation, not as a claim that
  a government has access or a legal entitlement without current primary evidence.

## Thematic and narrative analysis of Reddit threads

Every Reddit thread analysis covers the submission and its conversation. Identify the publisher’s frame, any additions by the submitter, and the claims commenters introduce, qualify, contest or correct. Use participant roles to follow a speaker across replies. Distinguish personal speech from distinguished moderator action. Do not infer identity, private belief or intent from participation.

Trace each central reading through verified relationships: article linked by submission, comment replying to parent, speaker quoting a source, or reply challenging a claim. Describe the theme in plain language and the narrative in concrete terms: who acts, what happened, what cause or motive is alleged, and what evidence supports the transition. Include the strongest contrary branch or explicitly record missing context. A comment in a parallel branch is not a reply to the focal comment. Keep document references, reply edges and interpretive relationships distinct in any graph output.

In the reader-facing analysis, tie each finding to a passage and explain how the exchange changes its meaning. Attribute each claim to the appropriate speaker. Count distinct threads separately from branches, authors and posts about them. Describe purposive qualitative coverage; prevalence, coordination and diffusion require independently validated denominators or edges.

## Reviewed Reddit case publishing

1. Accept a nominated public thread and comment permalink. Verify they refer to the same discussion. Read the submission, parent, quoted material and substantive replies, including corrections. Identify who made each claim by role (article, submission, comment or reply). Keep handles and profile links out of the case text.
2. Give the case an unnumbered title stating the finding and observation date. Quote the shortest passage that preserves its meaning. Explain the specific inference, strongest plausible alternative and any evidence that distinguishes them. For a factual dispute, cite the primary document. For a moderation comparison, record the applicable rule, comparable decisions and known report status. Bound conclusions to the observed cases.
3. Link quotations inline to their exact public source. Link the discussion and primary documents where the prose uses them. Verify the rendered link text and destination after saving. A citation is for verification. Keep participation in the destination community. Do not send replies, votes, reports or messages to the source, track individuals or coordinate action against another community. Keep standing participation rules and the correction channel in the community guidance.
4. Automate intake, duplicate detection and formatting. A moderator reviews the exact revision and chooses the destination and visibility before publication. A change to text, citations or destination invalidates that approval. Check the destination for an existing post and edit it in place when revising its body. Serialize publication per case revision, record the resulting permalink, and reconcile an uncertain submit in the destination before retrying.
5. If the source has disappeared before publication, hold the case. Do not restore deleted material from a cache. Recheck affected quotations in published posts and remove deleted material. Date corrections or withdrawals, preserving the reason without reproducing deleted text.
6. For a Reddit-native pilot, use a moderator-only intake form in the destination subreddit. Store minimal workflow metadata in installation-scoped storage: case ID, nominated links, review status, revision and destination post ID. Check moderator permission server-side on every mutation. Keep source inspection manual unless Reddit explicitly authorizes the intended data access. Measure review time, duplicates prevented and corrections before adding infrastructure.

## Monitoring feedback into existing policy

1. Inspect the owning service's existing per-subreddit/user policy and configuration
   cache before proposing another mechanism. For RBA, inspect the existing
   `BigQuerySubscriptionRepository` process TTL and invalidation path first. Retain
   the policy version, authenticated scope, fetched time, expiry and cache state.
2. Produce a versioned, evidence-backed proposal for cadence, task selection,
   investigation priority and cost. Record the prior configuration, proposed delta,
   source receipts, expected measurable outcome and recovery path. A pattern or Jev
   proposal is not itself permission to change schedules or raise spending.
3. Load only an authorized, approved policy version into runtime memory; refresh
   through the existing repository/cache mechanism when stale or invalidated.
   Authorization, approval or budget expiry fails closed even if a cached entry's
   TTL has not elapsed. Do not invent fallback tenant identities or use a proposed
   policy as an active one. Preserve the last valid version for audit and recovery.
4. In subsequent monitoring, retrieve prior lessons and compare measured coverage,
   latency, relevant findings, false positives and cost against the prior policy.
   Keep changes in collection coverage and classifier versions explicit. Retain
   evidence for the next proposal; do not call a deterministic check model learning,
   semantic accuracy improvement or authorization for automatic escalation.
