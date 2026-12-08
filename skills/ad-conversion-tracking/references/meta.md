# Meta Conversions API (CAPI) and Pixel

Checked against Meta's developer docs on 2026-12-08. Meta serves the same pages under `/docs/marketing-api/conversions-api/...` and `/documentation/ads-commerce/conversions-api/...`.

## Contents
- Endpoint, version, auth, limits
- Event fields
- user_data: what to hash, what never to hash
- fbp and fbc
- Deduplication with the Pixel
- Testing and quality signals
- Code: payload builder (TypeScript)
- Attribution and iOS context
- Sources

## Endpoint, version, auth, limits

- `POST https://graph.facebook.com/{API_VERSION}/{PIXEL_ID}/events` with the token as the `access_token` parameter. Latest Graph API version on 2026-12-08: **v27.0** (Nov 4, 2026). Keep the version in config and check the changelog when you implement.
- Token: Events Manager > your dataset/pixel > Settings > Conversions API > Generate access token, or a system user token. No App Review needed.
- Up to **1,000 events** per request in `data`.
- `event_time` is Unix **seconds**, at most **7 days** old. One event older than 7 days fails the **whole request**. Meta recommends sending events as they occur, ideally within an hour.
- Meta states there is "no specific rate limit for the Conversions API"; calls count as Marketing API calls.
- Errors: 4xx means fix the payload (don't retry); retry on timeouts and 5xx. Meta suggests a ~1500 ms request timeout.
- Cost: Meta's own "Conversions API Gateway" costs only the cloud or partner fees; the one-click "Conversions API with Meta" in Events Manager has no setup fees.

## Event fields

| Field | Rule |
|---|---|
| `event_name` | Required. Use standard names (`Purchase`, `Lead`, `CompleteRegistration`, `AddToCart`, `InitiateCheckout`, ...) and the **same name as the pixel event**. |
| `event_time` | Required. When the conversion happened (order time), not when you send. |
| `event_id` | Optional but required in practice: it is the dedup key. |
| `action_source` | Required. One of `email`, `website`, `app`, `phone_call`, `chat`, `physical_store`, `system_generated`, `business_messaging`, `other`. Website conversions: `website`. |
| `event_source_url` | Required for website events; should be on your verified domain. |
| `referrer_url` | Optional: the HTTP referrer seen by the page that triggered the event. |
| `user_data` | Required. Website events must include `client_user_agent`. |
| `custom_data` | `value` + `currency` (ISO 4217) required for `Purchase`; also `content_ids`, `contents` (`id`, `quantity`, `item_price`), `content_type` (`product`/`product_group`), `order_id`, `num_items` (InitiateCheckout only). |
| `data_processing_options` | Limited Data Use for US state privacy laws: `["LDU"]` with `data_processing_options_country` `1` (USA) or `0` (geolocate) and `data_processing_options_state` `1000` (California) or `0`. Setting a country requires a state. `[]` means no LDU. |

## user_data: what to hash, what never to hash

**Normalize, then SHA-256 (hex)**: `em` (trim, lowercase), `ph` (digits only, with country code, no leading zeros: `(650)555-1212` -> `16505551212`), `fn`/`ln` (lowercase, no punctuation, UTF-8), `db` (`YYYYMMDD`), `ge` (`f`/`m`), `ct` (lowercase, no spaces or punctuation), `st` (US: 2-letter code, lowercase), `zp` (lowercase, no spaces or dashes; US: first 5 digits), `country` (lowercase ISO 3166-1 alpha-2, "always include it"). `external_id`: hashing recommended; keep the same value everywhere you send it (pixel advanced matching, CAPI).

**Never hash**: `client_ip_address`, `client_user_agent`, `fbc`, `fbp`, `subscription_id`, `fb_login_id`, `lead_id`, `anon_id`, `page_id`, `page_scoped_user_id`, `ctwa_clid`, `ig_account_id`, `ig_sid`.

Meta's Business SDKs hash for you; don't hash twice.

## fbp and fbc

- Cookies `_fbp` and `_fbc`, set by the pixel. Send their values unchanged as `fbp` / `fbc`.
- `fbp` = `fb.{subdomainIndex}.{creationTime}.{random}`; `fbc` = `fb.{subdomainIndex}.{creationTime}.{fbclid}`. `creationTime` is Unix **milliseconds**, the time the fbclid was first seen. `subdomainIndex` is 0 for `com`, 1 for `example.com`, 2 for `www.example.com`; use **1** when you build the value server-side.
- **No `_fbc` cookie but `fbclid` in the landing URL** (pixel blocked, pixel waiting for consent, or the visitor bounced before it loaded): build `fbc` yourself from `fbclid`. The fbclid is case-sensitive: do not lowercase or otherwise modify it.
- The values can change; refresh them from the latest request rather than caching the first one forever.
- Meta publishes a Parameter Builder Library (`meta/capi-param-builder` on GitHub; PHP, Java, Python, Node.js, Ruby, plus client-side JS) that builds fbc/fbp and normalizes/hashes PII. Its fbc carries an extra suffix: `fb.{i}.{t}.{fbclid}.{appendix}`. Either the library or the manual format above is fine; don't mix formats for the same visitor.

## Deduplication with the Pixel

- Meta dedups a browser and a server event when **`event_name` matches the pixel event and `event_id` matches the pixel `eventID`**:
  ```js
  fbq('track', 'Purchase', { value: 12.5, currency: 'USD' }, { eventID: 'order_1042' });
  ```
  Note the 4th argument and the capital `ID`. Putting `eventID` inside the 3rd (custom data) argument does nothing.
- Window: only events received within **48 hours** of the first one with that id are deduplicated.
- Which copy wins: one Meta page says it "generally prefer[s] the event that is received first"; the server-event page says that within ~5 minutes of each other it favors the browser event. Either way you get one.
- Same `event_id` sent twice from the server (webhook retries) is also safe.
- The alternative fbp/external_id dedup is weaker: it only works when the browser event arrives first and never discards a server event without a browser event in the last 48 hours. Use `event_id`.

## Testing and quality signals

- **Test Events**: Events Manager > Data Sources > your pixel > Test Events. Send the generated code as top-level `test_event_code`; remove it in production. The tab shows whether each event was received from Browser, Server, or both (deduplicated).
- Events reach Events Manager overview within about 20 minutes. The Event Freshness tab shows average delay.
- **Event Match Quality** (web events only) is scored 1 to 10; Meta advises aiming for 6.0 or higher. Raise it with more identifiers: `em`, `ph`, `external_id`, `fbc`, `fbp`, IP, user agent.

## Code: payload builder (TypeScript, Node runtime)

```ts
import { createHash } from 'node:crypto';

const sha256 = (s: string) => createHash('sha256').update(s).digest('hex');
const h = (v: string | null | undefined, norm: (s: string) => string = (s) => s.trim().toLowerCase()) =>
  v && norm(v) ? [sha256(norm(v))] : undefined;

/** _fbc cookie if present, else build from the fbclid captured at landing (case preserved). */
export function resolveFbc(fbcCookie?: string | null, fbclid?: string | null, firstSeenMs?: number) {
  if (fbcCookie) return fbcCookie;
  if (fbclid) return `fb.1.${firstSeenMs ?? Date.now()}.${fbclid}`;
  return undefined;
}

export function metaEvent(e: {
  name: 'Purchase' | 'Lead' | 'CompleteRegistration';
  id: string;            // same string the pixel sent as eventID
  time: Date;            // when it happened
  url: string;
  value?: number;        // major units: 49.99, not 4999
  currency?: string;
  orderId?: string;
  user: { email?: string; phone?: string; firstName?: string; lastName?: string; zip?: string;
          country?: string; externalId?: string; ip?: string; ua?: string; fbp?: string; fbc?: string };
}) {
  const u = e.user;
  const user_data = Object.fromEntries(Object.entries({
    em: h(u.email),
    ph: h(u.phone, (s) => s.replace(/\D/g, '').replace(/^0+/, '')), // must already include country code
    fn: h(u.firstName, (s) => s.trim().toLowerCase().replace(/[^\p{L}]/gu, '')),
    ln: h(u.lastName, (s) => s.trim().toLowerCase().replace(/[^\p{L}]/gu, '')),
    zp: h(u.zip, (s) => s.trim().toLowerCase().replace(/[\s-]/g, '')),
    country: h(u.country),
    external_id: h(u.externalId),
    client_ip_address: u.ip,      // never hashed
    client_user_agent: u.ua,      // never hashed, required for website events
    fbp: u.fbp,                   // never hashed
    fbc: u.fbc,                   // never hashed
  }).filter(([, v]) => v !== undefined));

  return {
    event_name: e.name,
    event_time: Math.floor(e.time.getTime() / 1000),
    event_id: e.id,
    action_source: 'website',
    event_source_url: e.url,
    user_data,
    custom_data: e.value !== undefined ? { value: e.value, currency: e.currency, order_id: e.orderId } : undefined,
  };
}

export async function sendToMeta(events: object[], opts: { pixelId: string; token: string; version?: string; testCode?: string }) {
  const res = await fetch(`https://graph.facebook.com/${opts.version ?? 'v27.0'}/${opts.pixelId}/events`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ data: events, access_token: opts.token, ...(opts.testCode && { test_event_code: opts.testCode }) }),
    signal: AbortSignal.timeout(1500), // Meta suggests ~1500 ms
  });
  if (res.status >= 400 && res.status < 500) throw new Error(`Meta rejected: ${await res.text()}`); // don't retry
  if (!res.ok) throw new Error(`Meta ${res.status}, retry`);                                         // retry with backoff
  return res.json();
}
```

## Attribution and iOS context (for "my Meta numbers dropped")

- Since **January 12, 2026** the Ads Insights API no longer returns the `7d_view` and `28d_view` attribution windows; 1-day click, 7-day click, 28-day click, 1-day engaged view and 1-day view remain. A report or dashboard that used a removed window will show a drop with no change in sales. Compare like-for-like windows before concluding anything.
- Meta's developer docs still describe Aggregated Event Measurement as limiting a domain to 8 conversion events and point to domain verification; check the current state in Events Manager rather than relying on older blog posts.
- Apple's Link Tracking Protection (Safari 17+, Private Browsing; links shared in Mail and Messages) strips "a subset of query parameters ... used for pervasive cross-site tracking". Apple does not publish the list. A lost `fbclid` means no `_fbc` and fewer attributed conversions; email and phone in `user_data` still allow matching.
- JavaScript-set cookies like `_fbp`/`_fbc` are capped by Safari's tracking prevention, so a buyer who returns later can look new. A server path with hashed email/phone does not depend on those cookies.

## Sources
- Using the API (endpoint, batch, test codes): https://developers.facebook.com/documentation/ads-commerce/conversions-api/using-the-api
- Graph API changelog (versions): https://developers.facebook.com/docs/graph-api/changelog
- Get started (token): https://developers.facebook.com/docs/marketing-api/conversions-api/get-started
- Server event parameters: https://developers.facebook.com/docs/marketing-api/conversions-api/parameters/server-event
- Customer information parameters: https://developers.facebook.com/docs/marketing-api/conversions-api/parameters/customer-information-parameters
- Custom data: https://developers.facebook.com/docs/marketing-api/conversions-api/parameters/custom-data
- fbp and fbc: https://developers.facebook.com/docs/marketing-api/conversions-api/parameters/fbp-and-fbc
- Parameter Builder Library: https://developers.facebook.com/documentation/ads-commerce/conversions-api/parameter-builder-library and https://github.com/meta/capi-param-builder
- Deduplication: https://developers.facebook.com/docs/marketing-api/conversions-api/deduplicate-pixel-and-server-events
- Best practices: https://developers.facebook.com/documentation/ads-commerce/conversions-api/best-practices
- Verifying setup, EMQ: https://developers.facebook.com/documentation/ads-commerce/conversions-api/verifying-setup
- Support, errors and timeouts: https://developers.facebook.com/documentation/ads-commerce/conversions-api/support
- Conversions API Gateway: https://developers.facebook.com/documentation/ads-commerce/gateway-products/conversions-api-gateway
- Attribution window change: https://developers.facebook.com/blog/post/2025/10/16/ads-insights-api-metric-availability-updates/
- AEM: https://developers.facebook.com/documentation/app-ads/SKAdNetwork-aem-and-limitations
- Apple Link Tracking Protection: https://webkit.org/blog/15697/private-browsing-2-0/ and https://www.apple.com/newsroom/2023/06/apple-announces-powerful-new-privacy-and-security-features/
