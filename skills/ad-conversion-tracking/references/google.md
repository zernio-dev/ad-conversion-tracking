# Google Ads: enhanced conversions, server/offline conversions, click ids

Checked against Google's docs on 2026-12-08.

## Contents
- What changed in 2026 (read first)
- Pick the method
- Browser: Google tag conversion + enhanced conversions for web
- Dedup: transaction_id
- Server: Data Manager API (offline conversions, enhanced conversions for leads)
- Click ids: gclid, gbraid, wbraid
- Legacy: Google Ads API UploadClickConversions
- Testing
- Limits
- Sources

## What changed in 2026 (read first)

- **Since June 15, 2026, new offline conversion and enhanced-conversions-for-leads integrations must use the Data Manager API**, not the Google Ads API. `UploadClickConversions` fails with `CUSTOMER_NOT_ALLOWLISTED_FOR_THIS_FEATURE` for projects that weren't already uploading. Code samples, blog posts and model memory that use `ConversionUploadService` for a new integration are out of date.
- **Google Ads API developer tokens were retired on September 9, 2026.** Access levels belong to the Google Cloud project; the `developer-token` header is ignored.
- Latest Google Ads API version: v26.2 (2026-11-11).

## Pick the method

| Situation | Use |
|---|---|
| Conversion happens on your site (purchase, signup) | Google tag conversion event + **enhanced conversions for web** (hashed user data with the tag). Optionally a server copy via sGTM. |
| Conversion happens later, off-site (CRM qualified lead, closed deal, phone sale) | **Data Manager API** `events:ingest` with the gclid/gbraid/wbraid you captured plus hashed user data (this is "offline conversions" / "enhanced conversions for leads"). |
| Shopify store | Google & YouTube app (see recipes-shopify.md), or a custom pixel. Not both for the same conversion action. |
| No code, file uploads | Google Ads Data Manager in the Ads UI. |

## Browser: Google tag conversion + enhanced conversions for web

Turn on in Google Ads: Goals > Settings > Enhanced conversions > Turn on > agree to the **customer data terms** > method "Google tag". Methods: automatic detection, CSS selectors / JS variables, or code snippet (code wins when combined). Use the code snippet whenever the checkout is sandboxed or a SPA.

```js
// On the conversion page, before the conversion event fires.
gtag('set', 'user_data', {
  email: 'jane.doe@example.com',          // plain values: the tag normalizes and hashes
  phone_number: '+14155550123',           // E.164: + country code, 11-15 digits incl. +
  address: { first_name: 'Jane', last_name: 'Doe', street: '1 Main St', city: 'Springfield',
             region: 'CA', postal_code: '94016', country: 'US' }
});
gtag('event', 'conversion', {
  send_to: 'AW-123456789/AbC-D_efG-h12_34-567',
  value: 129.99,
  currency: 'USD',
  transaction_id: 'order_1042'            // dedup key, see below
});
```

- Pre-hashed alternative: `sha256_email_address`, `sha256_phone_number`, `address.sha256_first_name`, `address.sha256_last_name` (hex SHA-256). Don't put hashed values in the plain keys.
- Minimum: email (preferred), or full address (first name, last name, postal code, country), or phone together with email or full name+address. Omit fields you don't have; never send empty strings.
- Up to 3 emails/phones and 2 addresses as arrays.
- Normalization if you hash yourself: trim, lowercase; for `gmail.com`/`googlemail.com` only, remove dots in the username and drop a `+suffix`; phone in E.164. Hash email, phone, first/last name and street; **don't** hash country, region, city or postal code (API side).

## Dedup: transaction_id

Google Ads counts two conversions with the same `transaction_id` for the same conversion action once. Max 64 characters, no PII, generated per conversion (server-side is best). Use the same id as the order id you send everywhere else. Browser and server copies of the same Google conversion action must share it. Two different conversion actions counting the same purchase (for example the Shopify app's and a custom one, both Primary) double-count; that is a configuration fix, not a dedup one.

## Server: Data Manager API

`POST https://datamanager.googleapis.com/v1/events:ingest`, OAuth scope `https://www.googleapis.com/auth/datamanager`. Enable the API on a Google Cloud project; no separate access approval.

```json
{
  "destinations": [{
    "operatingAccount": { "accountType": "GOOGLE_ADS", "accountId": "1234567890" },
    "loginAccount":     { "accountType": "GOOGLE_ADS", "accountId": "1234567890" },
    "productDestinationId": "987654321"
  }],
  "encoding": "HEX",
  "consent": { "adUserData": "CONSENT_GRANTED", "adPersonalization": "CONSENT_GRANTED" },
  "events": [{
    "adIdentifiers": { "gclid": "EAIaIQobChMI..." },
    "conversionValue": 129.99,
    "currency": "USD",
    "eventTimestamp": "2026-12-01T15:07:01-05:00",
    "transactionId": "order_1042",
    "eventSource": "WEB",
    "userData": { "userIdentifiers": [
      { "emailAddress": "<sha256 hex of normalized email>" },
      { "phoneNumber": "<sha256 hex of E.164 phone>" }
    ]}
  }],
  "validateOnly": true
}
```

- `productDestinationId` is the conversion action id. `operatingAccount` is the Google Ads account (10-digit id, `GOOGLE_ADS`); `loginAccount` is the account your credentials access it through (the same account, a manager account, or `DATA_PARTNER` for partners).
- `eventSource` is required (`WEB` for website conversions).
- User identifiers: SHA-256, hex or Base64 (declare it in `encoding`). An address needs all four of `givenName`, `familyName`, `regionCode`, `postalCode`.
- `eventTimestamp`: ISO 8601 with offset.
- `consent` can be set per request (as above) or per event. Values: `CONSENT_GRANTED`, `CONSENT_DENIED`, `CONSENT_STATUS_UNSPECIFIED`. Send the visitor's real consent state, recorded at conversion time; Google says that without the consent field your conversions may not be attributable.
- `adIdentifiers` needs at least one of `gclid`, `gbraid`, `wbraid`, `landingPageDeviceInfo.ipAddress`, `leadId`, `matchId`.
- An event with a `transactionId` that already exists is handled as an adjustment.
- Start with `"validateOnly": true`, then remove it.
- Limits: 2,000 events per request, 10 user identifiers per event, 10 destinations per request; 100,000 requests/day and 300/minute per project; up to 10 concurrent requests.

## Click ids: gclid, gbraid, wbraid

- `gclid`: web click. `gbraid`: web ad click that leads to an iOS app. `wbraid`: iOS in-app ad click that leads to a web page. Auto-tagging adds them to the landing URL; your site must accept arbitrary URL parameters (don't strip them in redirects).
- The Google tag's conversion linker stores click info in first-party `_gcl_*` cookies (e.g. `_gcl_aw`) and localStorage `_gcl_ls`. A Google tag on every page covers this; in GTM, add a Conversion Linker tag if there is no Google tag on all pages.
- For server uploads, **capture every click id from the landing URL yourself** and store it with the lead/order. Send all you have. Google uses `gclid`, then `wbraid`, then `gbraid`; with `wbraid`/`gbraid` but no `gclid`, user identifiers are ignored, so include `gclid` whenever you have it.
- Uploads more than **90 days** after the last click aren't imported (**63 days** for enhanced conversions for leads).

## Legacy: Google Ads API UploadClickConversions

Only for projects already uploading before June 15, 2026. `ClickConversion` fields: `gclid`/`gbraid`/`wbraid`, `conversion_action`, `conversion_date_time` (`yyyy-mm-dd HH:mm:ss+|-HH:mm`, after the click), `conversion_value`, `currency_code`, `order_id`, `user_identifiers` (1-5, hashed), `consent` (`ad_user_data`, `ad_personalization`: `GRANTED`/`DENIED`). `partial_failure` must be `true`; `validate_only` for dry runs. 2,000 conversions per request. Adjustments (`RETRACTION`, `RESTATEMENT`, `ENHANCEMENT`) via `ConversionAdjustmentUploadService`, identified by `order_id`; enhancements within 24 hours of the conversion. Plan the move to Data Manager.

## Testing

- **Tag Assistant** (tagassistant.google.com): connect to the page, check the first Consent event shows the defaults before any tag, then the update; check the conversion tag fired with `transaction_id`. For enhanced conversions, the `em` parameter in the request shows the hashed data; `tv.1` with nothing after it means empty, `e1` unsupported browser, `e2` hashing failed, `e3` not HTTPS.
- **Google Ads > Goals > Summary > Diagnostics**: enhanced conversions status (Excellent / Good / Needs attention / No recent data) and coverage.
- Data Manager: `validateOnly: true`; the response's `requestId` can be checked with `requestStatus:retrieve`.
- Google Ads API: `offline_conversion_upload_client_summary` and `offline_conversion_upload_conversion_action_summary` report upload health.
- Imported conversions take about 3 hours to show (last click), longer for other attribution models.

## Limits

Data Manager limits are above. Google Ads API (legacy) access levels: Test (test accounts only), Explorer (2,880 ops/day on production), Basic (15,000 ops/day), Standard (unlimited, reviewed).

## Sources
- Enhanced conversions for web (tag): https://support.google.com/google-ads/answer/13258081
- Enhanced conversions (API normalization): https://developers.google.com/google-ads/api/docs/conversions/enhanced-conversions/web
- Transaction id dedup: https://support.google.com/google-ads/answer/6386790
- Conversion event snippet: https://support.google.com/google-ads/answer/6331314
- Upload click conversions (Data Manager notice, click id precedence): https://developers.google.com/google-ads/api/docs/conversions/upload-clicks
- Offline conversions overview, consent field: https://developers.google.com/google-ads/api/docs/conversions/upload-offline
- Data Manager API: https://developers.google.com/data-manager/api and reference https://developers.google.com/data-manager/api/reference/rest/v1/events/ingest
- Data Manager send offline events: https://developers.google.com/data-manager/api/devguides/events/google-ads/offline/send-events
- Data Manager limits: https://developers.google.com/data-manager/api/devguides/limits
- Data Manager access: https://developers.google.com/data-manager/api/get-started/set-up-access
- Developer token retirement: https://developers.google.com/google-ads/api/docs/api-policy/developer-token
- Release notes: https://developers.google.com/google-ads/api/docs/release-notes
- Upload limits (90/63 days): https://support.google.com/google-ads/answer/15081888
- Enhanced conversions for leads: https://support.google.com/google-ads/answer/15713840
- gbraid/wbraid: https://support.google.com/google-ads/answer/10417364
- Conversion linker: https://support.google.com/tagmanager/answer/7549390
- Adjustments: https://developers.google.com/google-ads/api/docs/conversions/upload-adjustments
- Diagnostics: https://support.google.com/google-ads/answer/11956168 and https://developers.google.com/google-ads/api/docs/conversions/diagnostics
- Quotas and access levels: https://developers.google.com/google-ads/api/docs/best-practices/quotas
