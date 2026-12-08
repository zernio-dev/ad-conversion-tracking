# Recipe: generic backend (any language/framework)

For Express, Django, Rails, Laravel, Go, serverless functions, or a SaaS whose conversions happen in the backend (signup, trial start, paid invoice, qualified lead).

## Contents
- Data model
- Request flow
- Outbox worker
- Event mapping per network
- SaaS and B2B specifics
- Verify

## Data model

Add to the record that represents the conversion (order, subscription, lead, user):

| Column | Filled when | Notes |
|---|---|---|
| `event_id` | record created | `order_<id>`, `lead_<id>`, `signup_<userId>`; also given to the browser tag |
| `click_ids` (json) | record created | from the first-party attribution cookie/session captured at landing |
| `click_first_seen_at` | record created | Meta `fbc` creation time |
| `fbp`, `fbc`, `ttp`, ... | record created | browser ids from cookies, unchanged |
| `client_ip`, `user_agent` | record created | the request that created the record |
| `consent` (json) | record created, updated on change | per-purpose snapshot (consent.md) |
| `occurred_at` | conversion confirmed | sent as event time |

And an `outbox` table: `(record_id, network, status, attempts, last_error, sent_at)`.

## Request flow

1. **Landing middleware**: on any request with click-id params, persist them in a first-party, server-set cookie if ad consent is already granted; otherwise let the client post them after consent (recipes-nextjs.md shows the pattern).
2. **Record creation** (checkout, signup, lead form handler): copy attribution, consent, IP, UA and the event id onto the record. Give the event id to the page so the browser tag can use it.
3. **Confirmation** (payment webhook, status change): if consent allows, insert one outbox row per enabled network. Return fast.
4. **Worker** sends and marks rows.

## Outbox worker

```python
# Python sketch; same shape in any language
def flush(row):
    rec = load(row.record_id)
    if not ads_allowed(rec.consent):          # consent can be revoked after capture
        return mark(row, "skipped_consent")
    try:
        send = SENDERS[row.network]            # meta.send, google.send, tiktok.send ...
        send(rec)                              # each builds its own payload from the shared record
        mark(row, "sent")
    except ClientError as e:                   # 4xx: payload is wrong, don't retry
        mark(row, "failed", error=str(e))
    except (ServerError, Timeout, RateLimited):
        retry_later(row, backoff=min(2 ** row.attempts * 60, 3600))
```

Run it from a queue consumer or a cron every minute. Alert when `failed` rows appear or `pending` rows are older than an hour (Meta rejects events older than 7 days; Google rejects uploads more than 90 days after the click).

## Event mapping per network

| Your event | Meta `event_name` | Google Ads | TikTok `event` | Pinterest `event_name` | Reddit `tracking_type` | LinkedIn / Microsoft / Snapchat |
|---|---|---|---|---|---|---|
| Paid order | `Purchase` | your Purchase conversion action | `Purchase` | `checkout` | `PURCHASE` | conversion rule / goal / `PURCHASE` (Snap) |
| Lead | `Lead` | your Lead conversion action | `Lead` | `lead` | `LEAD` | conversion rule / goal / see Snap docs |
| Signup | `CompleteRegistration` | your Sign-up conversion action | `CompleteRegistration` | `signup` | `SIGN_UP` | conversion rule / goal / see Snap docs |

Use each network's standard event names (see the network files). Google and LinkedIn/Microsoft key conversions on the conversion action/rule you created in their UI, not on an event name.

## SaaS and B2B specifics

- The money arrives later than the click: trial today, paid invoice in 14 days, closed deal in 60. Send the early event (signup/lead) with its own id, and the later one (purchase/qualified lead) with another id, both with the stored click ids. Check each network's maximum lookback (Google: 90 days after the click, 63 for enhanced conversions for leads; Meta `event_time` at most 7 days old, so send when it happens, not in a monthly batch).
- Renewals: decide whether ad platforms should optimize for them. Usually send only the first payment.
- Refunds: Google supports retractions/restatements (google.md). For networks without adjustment APIs, exclude refunded orders from future value-based optimization instead.
- Value: send what the business wants optimized (first payment, or predicted value if you have one), consistently in browser and server copies.

## Verify

Per network test tools in verification.md. Also query your outbox: per network, `sent / eligible` over the last day. Below 100% means failures you can read in `last_error`.
