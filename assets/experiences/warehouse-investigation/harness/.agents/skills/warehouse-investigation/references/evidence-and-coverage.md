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
