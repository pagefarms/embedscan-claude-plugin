# If something goes wrong

| What happened | What to do |
| --- | --- |
| Credit is short (`insufficient_balance`, or `funding.status` is `insufficient_credit`) | Say how much is missing and offer a smaller order or a payment link. For the link, call `top_up` with the dollars in `funding.top_up` and give the user its `checkout_url`. Nothing is charged until they pay. When they say it's done, place the order if they already approved its price, or ask. If `funding.top_up` is missing, the workspace owner has to add credit on embedscan.com. If they run out often, mention that automatic top-ups exist (see `get-started`). |
| The owner limited or stopped this app (`forbidden`, `cost_exceeds_cap` with `limit` `"connection"`, or `funding.how_to_fix`) | Pass on the message. Connecting EmbedScan again and pressing **Allow** removes the limit completely, so say that. To keep a limit, the owner can raise it on embedscan.com, under Billing and access. |
| The price went above the approved maximum (`cost_exceeds_cap` with `limit` `"request"`) | Get a new price and a new yes. |
| No clear answer, such as a timeout | The order may have gone through. Look for it in `list_operations`, or retry with the same `idempotency_key` and the same inputs, which can't charge twice. Never switch to a new key to get past `idempotency_conflict`. |
| Too many requests (`rate_limited`) | Wait a minute, then try once more. |
| Checks are paused (`paused`, `worker_unavailable`, `scans_unavailable`) | Nothing was charged. Say so and suggest trying later. |
| Saving fails | Nothing was charged. Read the message: the list may be over 5,000 rows, or repeat a `row_id`. |
| The saved list or the result is gone (`set_not_found`, or status `expired`) | Say so. Save the list again. Checking it again is a new order and needs a new yes. |
