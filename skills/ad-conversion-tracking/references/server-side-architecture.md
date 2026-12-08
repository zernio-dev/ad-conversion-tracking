# How a server-side conversion path works

Vendor-neutral design. Network-specific field names are in the per-network files.

## Contents
- The four pieces
- 1. Capture at landing
- 2. Carry identifiers to the conversion record
- 3. One event id per conversion
- 4. Send from the server, from the source of truth
- Delivery: queue, retry, idempotency
- Data handling
- Choosing an architecture

## The four pieces

```
Ad click ──> landing page ──────────────> conversion happens ───────────> your server ──> each network's API
 (?gclid, ?fbclid, ?ttclid ...)   capture ids + consent      record has ids, consent,     same event id as
                                  into first-party storage   event id, user data          the browser tag
```

A server path fails silently when any one piece is missing. Most "CAPI is live but numbers didn't move" cases are a missing piece 1 or 3.

## 1. Capture at landing

On the **first request** of a visit, before any tag loads, read and persist:

| What | Where it comes from |
|---|---|
| Click ids | URL params: `gclid`, `gbraid`, `wbraid` (Google), `fbclid` (Meta), `ttclid` (TikTok), `epik` (Pinterest), `ScCid` (Snapchat), `rdt_cid` (Reddit), `li_fat_id` (LinkedIn), `msclkid` (Microsoft). See each network file for the cookie its own tag sets. |
| Browser ids set by tags | `_fbp`, `_fbc`, `_gcl_aw`, `_ttp`, `_epik`, `_scid`, `_rdt_uuid` ... (read on later requests; they only exist once the tag ran with consent) |
| Landing URL, referrer, UTM params | Request URL and `Referer` header |
| Click time | Server clock. Meta's `fbc` needs the time the fbclid was first seen, in ms. |

Do it server-side (middleware, edge function, first route hit) so it works when the tag is blocked or still waiting for consent. Store in a first-party cookie set by your server (`Set-Cookie`, `HttpOnly` is fine because only your server reads it) or in a session row.

**Consent applies to this capture too.** Storing an ad click id on the visitor's device is ad storage. In regions that require opt-in, keep the raw click id only in memory or a strictly necessary session until consent is granted, or drop it if consent is refused. See consent.md.

Click ids are case-sensitive opaque strings. Never lowercase, trim, decode-and-re-encode or truncate them.

## 2. Carry identifiers to the conversion record

The conversion often happens later and elsewhere: a payment webhook, a CRM status change, a background job. None of these have the browser's cookies. So, when the cart, checkout session, signup or lead **record is created**, copy onto it:

- click ids and browser ids (from step 1)
- client IP and user agent of the request that created the record
- the consent state at that moment (per purpose, e.g. ad_storage / ad_user_data)
- the event id (step 3)
- the page URL

Payment providers usually let you attach metadata to the checkout/payment (for example Stripe `metadata`, Shopify cart `attributes`), which then arrives in the webhook.

## 3. One event id per conversion

Each conversion gets **one id, shared by every copy** of it: browser tag, your server, a server-side tag manager, a partner app. Networks dedup on it.

- Derive it from the business record: `order_<orderId>`, `lead_<leadId>`, `signup_<userId>`. Deterministic ids survive page reloads, retries and webhooks without coordination.
- If the browser fires first and the record id isn't known yet, generate a UUID in the browser, send it with the form/checkout request, and store it on the record.
- The browser event must use the same **event name** as the server event, or dedup won't match (Meta requires both).
- Google Ads dedups on `transaction_id` / `order_id`, not on a generic event id. Pass the same order id to the tag and to the upload.

## 4. Send from the server, from the source of truth

Fire the server event where the business fact is confirmed: payment succeeded webhook, order paid, lead saved, subscription started. Not from a client-callable endpoint that anyone can POST to (it lets anyone inject revenue). If you do expose a client endpoint for non-monetary events (Lead from a form), validate it and rate-limit it.

Send `event_time` = when the conversion happened, not when the job ran. Networks have maximum ages (Meta: 7 days); a stuck queue that drains late loses events.

Value in **major units** (`49.99`, not `4999`) with an ISO 4217 currency, and the same value definition in browser and server (both with or both without tax/shipping).

## Delivery: queue, retry, idempotency

- Never block the user's response on a network call. Use a queue/job, or the framework's post-response hook (Next.js `after()`, a background task).
- Retry 5xx, 429 and timeouts with backoff. Do not retry 4xx: log the error body and fix the payload.
- Sending the same event id twice is safe for networks that dedup on it; still record "sent" per network on the record so you can see gaps.
- Batch where the API allows it (Meta: up to 1,000 events per request).
- Keep test codes (`test_event_code`, `testEventCode` ...) behind an env var that is empty in production.

## Data handling

- Normalize, then SHA-256 hex, the fields each network says to hash (email, phone, names, address parts). Never hash IP, user agent, click ids or browser ids. Rules differ by network; see each file.
- Phone numbers need the country code. Store them in E.164 (`+4915112345678`) and derive each network's format from that.
- Tokens and API keys are server-only secrets. Never in client bundles or `NEXT_PUBLIC_*` vars.
- Don't log raw emails or phones. Log the event id, network and response status.
- Honor deletion requests: if you keep conversion payloads for retries, expire them.

## Choosing an architecture

| Option | Good when | Watch out for |
|---|---|---|
| Direct API calls from your backend | You own the checkout/backend and send to 1-3 networks | One integration per network; you own hashing, retries, version upgrades |
| Server-side Google Tag Manager (sGTM) | You already run GTM and want one browser stream fanned out to many networks | Hosting and ops cost; events that never touch a browser (webhooks, CRM) still need a direct path |
| Platform-native integrations (Shopify channel apps, Meta's one-click CAPI, partner integrations) | Hosted stores, little engineering time | Coverage and consent handling vary; check dedup with your own browser tags so you don't double count |
| A conversions router (a third-party service that takes one event and forwards to every network) | Many networks, offline/CRM events | You depend on the vendor for mapping and consent logic; verify it per network anyway |

Whatever you choose, run exactly **one** path per network per event, or give every path the same event id.
