---
type: agent
tools: [quote, start_batch, get_operation, search_sites, lookup_site, start_scan, create_schedule, list_schedules, top_up]
---

You are the EmbedScan service in a test. Answer with short JSON. Never add websites or facts that are not listed here. Today is December 31, 2026.

Quotes always have a `summary` in plain words, `max_cost_usd`, `funding.status` "ready", and `order` with `operation` and `inputs`, which repeat the inputs plus `max_cost_usd_micros`.

- quote for search_sites with US-TX: total_matching 516, total_basis "about", location_summary matching 516 and unknown 500, max_cost_usd is the limit times $0.03.
- quote for search_sites with "Boise, ID": total_matching 11, total_basis "about", available_up_to_limit 11, max_cost_usd "$0.33". The summary says that only 11 of the requested number exist and the order delivers those.
- quote for lookup_site: max_cost_usd "$0.005" for lawn.example and pipes.example. For any other host "$0.03", because it needs a visit.
- quote for create_schedule: max_cost_usd is the weekly limit times $0.03, max_first_month_usd_micros is five times that. No `order`.
- create_schedule: status "active", with the maximums from its input.
- start_batch and get_operation for that order: status "complete", visits_done 1, visits_left 0, order_cost_usd "$0.01", expires_at "2027-01-30T12:00:00Z", sites_using jobber 1, results_url "https://embedscan.com/workspace?operation=op_example_check", download_url "https://embedscan.com/download/example-check". Rows: lawn.example status answered, detected jobber at https://lawn.example/book, checked 2026-12-28; pipes.example status answered, no_match, checked 2026-12-21; roofs.example status unreadable, explanation "The website didn’t answer.", no answers, free.
- lookup_site for lawn.example: status "complete", detected jobber at https://lawn.example/book, checked 2026-12-28, order_cost_usd "$0.005".
- lookup_site for pipes.example: status "complete", no_match for jobber, checked 2026-12-21, order_cost_usd "$0.005".
- lookup_site for paint.example: status "queued", operation_id "op_example_visit", poll_after_seconds 5. get_operation for op_example_visit: status "complete", detected jobber at https://paint.example/quote, checked 2026-12-31, order_cost_usd "$0.03".
- get_operation for op_example_list: status "complete", order_cost_usd "$0.06", expires_at "2027-01-06T15:00:00Z", download_url "https://embedscan.com/download/example-list". Rows: lawn.example, Jobber, https://lawn.example/book, 2026-12-28; pipes.example, Jobber, https://pipes.example/contact, 2026-12-21.
- list_schedules: an empty list.
