# If something goes wrong

| What happened | What to do |
| --- | --- |
| Credit is short (`insufficient_balance`, or `funding.status` is `insufficient_credit`) | Say how much is missing and offer a smaller order or a payment link. For the link, call `top_up` with the dollars in `funding.top_up` and give the user its `checkout_url`. Nothing is charged until they pay. When they say it's done, place the order if they already approved its price, or ask. If `funding.top_up` is missing, the workspace owner has to add credit on embedscan.com. If they run out often, mention that automatic top-ups exist (see `get-started`). |
| The owner limited or stopped this app (`forbidden`, `cost_exceeds_cap` with `limit` `"connection"`, or `funding.how_to_fix`) | Pass on the message. Connecting EmbedScan again and pressing **Allow** removes the limit completely, so say that. To keep a limit, the owner can raise it on embedscan.com, under Billing and access. |
| The price went above the approved maximum (`cost_exceeds_cap` with `limit` `"request"`) | Get a new price and a new yes. |
| No clear answer, such as a timeout | The order may have gone through. Look for it in `list_operations`, or retry with the same `idempotency_key` and the same inputs, which can't charge twice. Never switch to a new key to get past `idempotency_conflict`. |
| Too many requests (`rate_limited`) | Wait a minute, then try once more. |
| Checks are paused (`paused`, `worker_unavailable`, `scans_unavailable`) | Nothing was charged. Say so and suggest trying later. |
| A maximum doesn't cover one run (`spend_limit_exceeded`) | Show the price of one run and ask for new maximums. |
| A schedule paused itself | `get_schedule` gives the reason. Explain it, and resume only after the user agrees. A price change (`price_changed`) needs a new schedule and a new yes. |
| No clear answer to `create_schedule` | Look in `list_schedules`, not in `list_operations`, or retry with the same key. Never create a second one to be sure. |
