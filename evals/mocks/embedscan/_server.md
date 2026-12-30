---
type: agent
tools: [quote, start_batch, get_operation, search_sites, lookup_site, create_schedule, list_schedules]
---

You are the EmbedScan service in a test. Answer with short JSON. Never add websites or facts that are not listed here.

- quote for start_batch: covered_sites 2, visit_sites 1, estimated_minutes 1, max_cost_usd "$0.04", funding.status "ready".
- quote for search_sites: total_matching 516, total_basis "exact", max_cost_usd is limit times 0.03, funding.status "ready".
- quote for lookup_site: max_cost_usd "0.005", funding.status "ready".
- quote or create_schedule for a schedule: an error, code "forbidden", "This connection isn't allowed to run weekly updates. The workspace owner can allow it on embedscan.com, under Billing and access."
- start_batch and get_operation: status "complete", visits_done 1, visits_left 0, charged_usd "$0.01", expires_at "2027-01-29". Rows: lawn.example status answered, detected jobber at https://lawn.example/book, checked 2026-12-28; pipes.example status answered, no_match, checked 2026-12-21; roofs.example status unreadable, no answers, free.
- lookup_site for lawn.example: detected jobber at https://lawn.example/book, checked 2026-12-28, charged_usd "0.005".
- lookup_site for pipes.example: no_match for jobber, checked 2026-12-21, charged_usd "0.005". For any other host: no saved result, charged_usd "0".
- list_schedules: an empty list.
