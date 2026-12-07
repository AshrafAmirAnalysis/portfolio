# Resume / LinkedIn bullets

- Built a Chrome extension that automates CRM case handling end to end (notes,
  replies, customer email, field macros, closure) through the Dynamics 365 client and
  Web APIs. It is used daily in live trust & safety operations and covered by a jsdom test suite
  (108 checks in the end-to-end macro suite alone).
- Designed a least-privilege web interface for an AI investigation agent: per-turn
  tool allowlists, read-only data access, human approval before any document is
  written, and a live audit trail of every query.
- Root-caused intermittent automation failures (about 90% failure rate) by reading
  vendor form scripts and adding diagnostic tracing, then fixed three independent
  timing and focus causes.
- Cut wasted data-warehouse queries in AI-led investigations by writing a staged
  query playbook (scoped, parallelised, split on timeout) that the agent follows and
  updates.
