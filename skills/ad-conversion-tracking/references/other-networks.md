# TikTok, Pinterest, Snapchat, Reddit, LinkedIn, Microsoft Advertising

The essentials each network's server API needs. Checked against each network's official docs, specs or official GitHub repos on 2026-12-08.

## Contents
- Comparison table
- TikTok Events API
- Pinterest Conversions API
- Snapchat Conversions API
- Reddit Conversions API
- LinkedIn Conversions API
- Microsoft Advertising: UET Conversions API and offline conversions
- Sources

## Comparison table

| Network | Endpoint | Time unit / max age | Dedup key with browser tag | Click id: URL param -> API field | Batch | Test |
|---|---|---|---|---|---|---|
| TikTok | `POST https://business-api.tiktok.com/open_api/v1.3/event/track/` | Unix **seconds** | `event_id` (+ `event`, pixel code); 48 h | `ttclid` -> `user.ttclid`; `_ttp` cookie -> `user.ttp` | 1,000 | `test_event_code` |
| Pinterest | `POST https://api.pinterest.com/v5/ad_accounts/{ad_account_id}/events` | Unix **seconds** | `event_id` (required); 48 h | `epik` / `_epik` cookie -> `user_data.click_id` | 1,000 | `?test=true` |
| Snapchat | `POST https://tr.snapchat.com/v3/{PIXEL_ID}/events?access_token=...` | seconds or ms (ms preferred), max **7 days** old | CAPI `event_id` = pixel `client_dedup_id`; purchases also `order_id` = pixel `transaction_id`; 48 h | `ScCid` -> `user_data.sc_click_id`; `_scid` -> `user_data.sc_cookie1` | 2,000 | `/v3/{PIXEL_ID}/events/validate` |
| Reddit | `POST https://ads-api.reddit.com/api/v3/pixels/{pixel_id}/conversion_events` | Unix **milliseconds** (`event_at`), send within 7 days | `metadata.conversion_id` = pixel conversion id; send within 2 days | `rdt_cid` -> `events[].click_id`; `_rdt_uuid` -> `user.uuid` | 1,000 | `test_id` in body |
| LinkedIn | `POST https://api.linkedin.com/rest/conversionEvents` | Unix **milliseconds** (`conversionHappenedAt`), max 90 days | `eventId` (Insight Tag copy wins) | `li_fat_id` -> idType `LINKEDIN_FIRST_PARTY_ADS_TRACKING_UUID` | 5,000 | Campaign Manager status |
| Microsoft (CAPI) | `POST https://capi.uet.microsoft.com/v1/{tagId}/events` | Unix **seconds**, max 90 days | `tagId` + `eventId` + `eventName` | `msclkid` -> `userData.msclkid` | 1,000 | UET Tag Helper, tag status |

Units differ: Reddit and LinkedIn use milliseconds, the rest mostly seconds. A seconds value sent as milliseconds lands in 1970 and is rejected.

## TikTok Events API

- Auth header `Access-Token: <token>` (Events Manager > Pixel > Settings > Generate Access Token; works for pixels in the same ad account).
- Body: top-level `event_source: "web"`, `event_source_id: "<PIXEL_CODE>"`, `data: [...]`. Per event: `event`, `event_time`, `event_id`, `user`, `page.url`, `properties` (`value`, `currency`, `content_id`, ...).
- Standard events include `Purchase` ("When a payment is completed"), `Lead`, `CompleteRegistration`, `InitiateCheckout`, `AddToCart`.
- `user.email`, `user.phone`, `user.external_id`: SHA-256. Email trimmed + lowercased; phone in E.164 with `+`. `user.ip`, `user.user_agent`, `user.ttclid`, `user.ttp`: not hashed.
- Click id: URL `ttclid`; the TikTok Pixel stores it in a first-party cookie named `ttclid`. TikTok strongly recommends sending it on all web events, or pass the full landing URL in `page.url`.
- Dedup: same `event_source_id` + `event` + `event_id`; first copy kept, later copies within 48 h dropped; a duplicate within 5 minutes is merged. Pixel side: `ttq.track('Purchase', { value: 12.5, currency: 'USD' }, { event_id: 'order_1042' })` (3rd argument). Fallback without `event_id`: `_ttp` with a 5-minute window, so always send `event_id`.
- Test: Events Manager > Pixel > Test Events > Test Server Events code in top-level `test_event_code`; remove in production.

## Pinterest Conversions API

- Auth `Authorization: Bearer <token>` (Ads Manager > Conversions > Conversions API > Generate new token, or OAuth `ads:write`).
- Required per event: `action_source` (`web`, `app_android`, `app_ios`, `offline`), `event_id`, `event_name` (`checkout`, `add_to_cart`, `lead`, `signup`, `page_visit`, `search`, `view_category`, `custom`, ...), `event_time`, `user_data`.
- `user_data` needs `em`, `hashed_maids`, or `client_ip_address` + `client_user_agent`. Hashed fields are arrays of SHA-256 hex: `em` (lowercase), `ph` (digits with country code, no leading zeros), `fn`, `ln`, `ge`, `ct`, `st`, `zp`, `country`, `external_id`. Not hashed: `client_ip_address`, `client_user_agent`, `click_id`.
- Click id: `user_data.click_id` = the `_epik` cookie value (preferred; URL params can be stripped) or the `epik` URL param.
- Dedup: identical `event_id` on tag and API; first kept, duplicates removed within 48 h. Offline events aren't deduplicated.
- Limits: 5,000 calls/minute per ad account, 1,000 events per call. Test mode (`?test=true`) records nothing and processes only the first 20 events in a batch; view results in Ads Manager > Conversions > Test Events.

## Snapchat Conversions API

- Token: Ads Manager > Business Details > Generate Token (organization admin); long-lived, passed as `access_token`.
- Required per web event: `event_name`, `event_time`, `event_source_url`, `action_source` (`WEB`, `OFFLINE`, `MOBILE_APP`), `user_data` with `em`, `ph`, or `client_ip_address` + `client_user_agent`. `PURCHASE` needs `custom_data.currency` and `value`.
- Hash (SHA-256 hex): `em`, `ph` (country code, digits only), `fn`, `ln`, `ge`, `ct`, `st`, `zp`, `country`; recommended for `external_id`. Not hashed: IP, user agent, `sc_click_id`, `sc_cookie1`.
- Dedup: set the pixel's `client_dedup_id` explicitly to your event id (the auto-generated one won't match) and send it as `event_id`, same event name; within 48 h. Don't backfill purchases days later.
- Test: `POST https://tr.snapchat.com/v3/{PIXEL_ID}/events/validate`; dedup shows in Events Manager diagnostics within 24 h.

## Reddit Conversions API

- Auth: Bearer conversion access token (Events Manager > Conversions API > Generate Access Token; non-expiring). OAuth scope `adsconversions` also works.
- Body: `{ "data": { "test_id": "...", "events": [ ... ] } }`. Per event: `event_at` (ms), `action_source` (`WEBSITE`, `APP`, `PHYSICAL_STORE`, `OTHER`), `type.tracking_type` (`PURCHASE`, `LEAD`, `SIGN_UP`, `ADD_TO_CART`, `PAGE_VISIT`, `VIEW_CONTENT`, `SEARCH`, `ADD_TO_WISHLIST`, or `CUSTOM` with `custom_event_name`), `click_id`, `metadata.conversion_id`, `user` (`email`, `phone_number`, `external_id`, `ip_address`, `user_agent`, `uuid`, ...).
- Hashing optional: send raw or SHA-256 (64 lowercase hex). If you hash email yourself, canonicalize first like Reddit does: lowercase, remove `+suffix` from the local part, remove dots from the local part.
- Dedup: `metadata.conversion_id` must match the pixel's conversion id for the same event type; only pixel vs CAPI `WEBSITE` events dedup; send within 2 days; dedup runs hourly.
- Click id: URL `rdt_cid`. Reddit's guide shows persisting it yourself (cookie `_rdt_cid`, storage, or server session).
- Limits: 1,000 events per request. Test: Events Manager > Event Testing, copy the test id into `test_id` (one event per request shown, 10 events/s); remove in production.

## LinkedIn Conversions API

- Headers: `Authorization: Bearer <member token>`, `Linkedin-Version: 202611` (YYYYMM; docs default as of 2026-12), `X-Restli-Protocol-Version: 2.0.0`, `Content-Type: application/json`. Scopes `rw_conversions` and `r_ads`. Batch with `X-RestLi-Method: BATCH_CREATE` and `{"elements": [...]}`; one bad record fails the batch.
- Setup first: create a conversion rule with `conversionMethod: "CONVERSIONS_API"` (`POST /rest/conversions`) and associate campaigns (`/rest/campaignConversions`). Unassociated campaigns get no attribution.
- Event: `conversion: "urn:lla:llaPartnerConversion:{id}"`, `conversionHappenedAt` (ms), `conversionValue: { currencyCode, amount: "129.99" }` (amount is a string), `eventId`, `user: { userIds: [{ idType, idValue }], userInfo: { firstName, lastName, ... } }`.
- idTypes: `SHA256_EMAIL` (lowercase, trim, SHA-256 hex), `LINKEDIN_FIRST_PARTY_ADS_TRACKING_UUID` (the `li_fat_id`), `ACXIOM_ID`, `PLAINTEXT_IP_ADDRESS` (IPv4), `SHA256_IP_ADDRESS`, `GOOGLE_AID`, `SHA256_PHONE` (version 202611+).
- `li_fat_id` is appended to ad landing URLs when the Insight Tag's enhanced conversion tracking (first-party cookie) is on; the cookie lasts 30 days from the last click.
- Dedup: LinkedIn recommends separate conversion rules for browser and server, with the same `eventId`. Browser: `window._linkedin_event_id = "<id>"` before the Insight Tag (page-load conversions) or `window.lintrk('track', { conversion_id: 12345, event_id: '<id>' })`. When both arrive, the CAPI copy is discarded.
- Limits: 600 requests/min, 500,000/day per member token; 5,000 events per batch.
- Verify: Campaign Manager > Conversion tracking > Status ("Awaiting activity", "Active", "Active: Low Match Rate").

## Microsoft Advertising: UET Conversions API and offline conversions

**UET Conversions API** (server-side; check that it is enabled for your account, its docs don't say whether it is generally available):
- Token: UET tag > Set up tagging > "Use Conversions API" > Copy Token (or `UetTagAuthKey/Query` in the Campaign Management API). `Authorization: Bearer <token>`.
- Per event: `eventType` (`pageLoad` or `custom`), `eventName`, `eventId`, `eventTime` (seconds), `eventSourceUrl` (required for pageLoad), `userData` with at least one of `anonymousId`, `externalId`, `em`, `ph`, `msclkid`, plus `clientIpAddress`, `clientUserAgent`; `adStorageConsent` `"G"` or `"D"` (`D` events aren't used for advertising).
- Hash `em` (trim, remove dots and `+alias` from the local part, lowercase, SHA-256) and `ph` (E.164, SHA-256).
- Dedup: same `tagId`, `eventId`, `eventName` in UET JS (`window.uetq.push('event', '<action>', { /* your usual params */ event_id: 'order_1042' })`) and CAPI.
- `continueOnValidationError: true` skips invalid events instead of rejecting the batch.

**Offline conversion import** (Campaign Management API v13 `ApplyOfflineConversions`): `ConversionName` (exact goal name), `ConversionTime` (UTC, within 90 days, after the click), `MicrosoftClickId` (or `HashedEmailAddress`/`HashedPhoneNumber` with enhanced conversions), value and currency. Wait 2 h after creating the goal; data can take 6 h to appear.

**Click id**: `msclkid` (auto-tagging). UET's own cookie is `_uetmsclkid` (90 days). Keep the latest value.

**Consent**: `window.uetq.push('consent', 'default', { ad_storage: 'denied' })`, then `window.uetq.push('consent', 'update', { ad_storage: 'granted' })` on every page after consent. Enforced in the EEA, UK and Switzerland (default denied there). Check with UET Tag Helper (`asc` parameter).

## Sources
- TikTok: https://business-api.tiktok.com/portal/docs/report-app-web-offline-or-crm-events/v1.3 , https://business-api.tiktok.com/portal/docs/event-deduplication/v1.3 , https://business-api.tiktok.com/portal/docs/send-tiktok-click-id-ttclid/v1.3 , https://business-api.tiktok.com/portal/docs/supported-events/v1.3 , https://ads.tiktok.com/help/article/event-deduplication
- Pinterest: https://developers.pinterest.com/docs/api/v5/events-create/ , https://developers.pinterest.com/docs/track-conversions/track-conversions-in-the-api/ , https://github.com/pinterest/api-description (v5 OpenAPI) , https://help.pinterest.com/en/business/article/validating-your-set-up-with-event-testing
- Snapchat: https://developers.snap.com/api/marketing-api/Conversions-API/GetStarted , https://developers.snap.com/api/marketing-api/Conversions-API/UsingTheAPI , https://developers.snap.com/api/marketing-api/Conversions-API/Parameters , https://developers.snap.com/api/marketing-api/Conversions-API/Deduplication
- Reddit: https://ads-api.reddit.com/docs/v3/guides/programs/capi/direct-integration , https://ads-api.reddit.com/docs/v3/guides/programs/capi/click-id-persistence , https://ads-api.reddit.com/docs/v3/guides/programs/capi/verify-events , https://ads-api.reddit.com/api/v3/openapi.json , https://business.reddithelp.com/articles/Knowledge/event-deduplication
- LinkedIn: https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads-reporting/conversions-api , https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads-reporting/conversions-api-schema , https://learn.microsoft.com/en-us/linkedin/marketing/conversions/deduplication , https://learn.microsoft.com/en-us/linkedin/marketing/conversions/enabling-first-party-cookies
- Microsoft: https://learn.microsoft.com/en-us/advertising/guides/uet-conversion-api-integration?view=bingads-13 , https://learn.microsoft.com/en-us/advertising/campaign-management-service/applyofflineconversions?view=bingads-13 , https://learn.microsoft.com/en-us/advertising/campaign-management-service/offlineconversion?view=bingads-13 , https://help.ads.microsoft.com/#apex/3/en/60119 (UET consent mode) , https://help.ads.microsoft.com/#apex/3/en/56852 (offline conversions)
