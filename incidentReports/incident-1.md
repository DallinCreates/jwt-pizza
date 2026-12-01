# Incident: 2026-12-01 18-39-00

## Summary

Between 18:39 and 19:38 UTC (11:39 and 12:38 MST) on 2026-12-01, every JWT Pizza order failed. The cause was outside the JWT Pizza code: the JWT Pizza Factory, the vendor service that makes and signs every pizza, entered a chaos state. It answered each order request from jwt-pizza-service with HTTP 500 and the message `chaos monkey` instead of a pizza JWT. Menus, logins and the rest of the site kept working normally.

A Grafana alert on pizza creation failures caught the problem at 18:39 UTC and emailed the on-call engineer. The engineer was away from a computer and could not act right away. Once back online, they found the factory's error response in the Grafana logs and followed the support link (`reportUrl`) it contained, which ended the chaos at 19:38 UTC. This was a high-severity incident for ordering: no one could buy a pizza for 59 minutes. The rest of the service was not affected and no data was lost.

## Detection

The incident was detected at 18:39 UTC, within a minute of the first failed orders, when the Grafana alert on pizza creation failures fired and emailed the on-call engineer (Dallin) that factory orders were failing at a high rate.

Detection was fast because of work done the day before (see [Changes made](#changes-made)). A traffic script places a pizza order every 12 seconds, so a factory failure shows up in the `pizza_creation_failures` metric right away instead of waiting for a real customer to order.

Detection worked. **Response** was the slow part: the alert arrived while the engineer was away from a computer and Wi-Fi, so nearly the whole hour of impact was time between the alert and someone acting on it. See [Response](#response) and [Action items](#action-items) for how to close that gap.

## Impact

For 59 minutes between 18:39 and 19:38 UTC on 12/01/26, every pizza order sent to the factory failed.

All customers who tried to order were affected (100% of orders). Each order was saved in the JWT Pizza database, but the factory returned no signed pizza JWT, so no pizza was delivered. The traffic simulator generated most orders during the testing period, so nearly all the failed orders were simulated ones. No support tickets were raised.

## Timeline

All times are UTC (MST is UTC−7).

- _2026-11-30 20:02_ - Logging and traffic improvements deployed to jwt-pizza-service (see [Changes made](#changes-made)). Traffic simulation running against production.
- _2026-11-30_ - Chaos initiated from the JWT Pizza Factory vendor account, scheduled for 2026-12-01 between 08:00 and 15:00 MST.
- _2026-12-01 18:39_ - Factory starts answering every order with `500 chaos monkey`. Grafana alert fires and emails the on-call engineer. The engineer sees the alert but is away from a computer and Wi-Fi.
- _2026-12-01 19:33_ - Orders are still failing. The Pizza Logs panel shows `factory` error entries, each containing the factory's response with a `reportUrl` (example below).
- _2026-12-01 19:38_ - Engineer follows the `reportUrl` support link. The factory returns to normal, orders succeed again and the incident ends.

## Response

The alert reached Dallin by email at 18:39 UTC, but Dallin was away from a computer and Wi-Fi and could not investigate until getting back online. That delay accounts for most of the 59 minutes of impact.

Once online, Dallin opened the JWT Pizza Grafana dashboard. The metrics showed the failure was limited to pizza creation: HTTP traffic, authentications, CPU and memory were all normal. That pointed away from jwt-pizza-service and toward the factory. The Pizza Logs panel confirmed it. Every failed order had a matching `factory` error log with the factory's full response:

```json
{
  "statusCode": 500,
  "reqBody": {
    "diner": { "id": 4, "name": "pizza diner", "email": "d@jwt.com" },
    "order": { "franchiseId": 1, "storeId": 1, "items": [{ "menuId": 1, "description": "Veggie", "price": 0.0038 }], "id": 8246 }
  },
  "resBody": {
    "message": "chaos monkey",
    "reportUrl": "https://pizza-factory.cs329.click/api/support/0ee0b0e4dcb14245bf4d2082c668025b/report/5m4q9fs5"
  }
}
```

_(Logged at 2026-12-01 12:33:02 MST.)_

From there the fix was clear, and no escalation was needed.

## Root cause

The JWT Pizza Factory, an external dependency that every order relies on, was put into a chaos state and answered every order with `500 chaos monkey`. jwt-pizza-service has no fallback when the factory fails, so each factory failure became a failed customer order. There was no bug in the JWT Pizza code.

## Resolution

The factory's error response included a `reportUrl` support link. Following that link at 19:38 UTC reported the failure to the factory and returned it to normal operation. Recovery was confirmed when the steady traffic orders started succeeding again, `pizzas_sold` started rising, and `pizza_creation_failures` stopped increasing.

Diagnosing and fixing took only a few minutes once the engineer was online, because the factory's response was logged in full. Before the prep changes, a factory response that was not valid JSON would have thrown an error before it was logged, which could have hidden the `reportUrl`.

The way to roughly halve time to mitigation is to shorten the gap between the alert and the response. The fix was a single link, so the engineer could have applied it from a phone if the alert had included or linked to the factory error log.

## Prevention

This is the first incident for JWT Pizza, so no earlier incidents share this root cause. Any future factory failure will look the same: pizza creation failures rise while everything else stays healthy. The existing alert caught this one within a minute and will catch the next one the same way.

## Action items

1. **Done:** Log every factory response, including non-JSON responses and timeouts, so the factory's error details are always available for diagnosis.
1. **Done:** Time out factory requests after 10 seconds, so a hung factory produces a logged failure instead of a request that never finishes.
1. **Done:** Run steady order traffic so factory failures show up in metrics within a minute.
1. Add a link to the Pizza Logs panel (or the latest factory error log line) in the alert email, so the `reportUrl` can be found and followed from a phone.
1. Add a phone push or SMS notification channel alongside email, so the alert is harder to miss.
1. During on-call windows, stay within reach of a device that can open Grafana, or arrange a backup responder.

## Changes made

These changes were made to [jwt-pizza-service](https://github.com/DallinCreates/jwt-pizza-service) in commit `71cacf4` on 2026-11-30, the day before the incident. No JWT Pizza code was changed during the incident.

- **Factory responses are always logged.** `orderService.createOrder` now reads the factory response as text and parses it safely, so an HTML error page or empty body is logged rather than throwing before the log is written.
- **Factory requests time out.** Requests to the factory are aborted after 10 seconds. The timeout is logged as a `factory` error and counted as a pizza creation failure.
- **Steady traffic.** `generatePizzaTraffic.sh` gained a loop that orders a pizza every 12 seconds, so there is always enough order traffic for an alert to trigger on.
- **Alert rules: no change needed.** The existing pizza creation failure alert fired within a minute of the chaos starting.
