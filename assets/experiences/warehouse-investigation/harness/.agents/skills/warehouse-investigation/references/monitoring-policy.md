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
