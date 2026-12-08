# Consent: Google Consent Mode v2, no firing before consent, honoring Reject

This file is engineering guidance, not legal advice. Which regions need opt-in and whether "advanced" Consent Mode is acceptable are decisions for the site owner and their counsel. The code below implements the conservative default.

## Contents
- Rules
- Store consent with the conversion
- Google Consent Mode v2
- Meta Pixel consent API
- Other networks
- Shopify
- US opt-out (CCPA/CPRA, GPC) and Meta Limited Data Use
- Testing consent
- Sources

## Rules

1. **A server path does not change what the visitor agreed to.** If they refused advertising, don't send their conversion with personal data (email, phone, IP, click ids, browser ids) to ad networks from the server either. "It's server-side, so no cookie banner applies" is wrong: the banner governs the purpose (advertising), not the transport.
2. **Nothing ad-related before the visitor answers** in regions that require opt-in: no ad tags loaded, no ad cookies written (by JS *or* by your server), no server events.
3. **Reject means stop**: after Reject, no ad requests fire, existing tag calls are suppressed, and the decision persists across pages and visits.
4. **Revocation is honored later too**: check consent at send time from the stored state, not only at capture time.
5. Don't fingerprint, don't infer consent from silence in opt-in regions, don't pre-tick boxes, don't re-ask on every page to wear people down.

## Store consent with the conversion

The server event usually fires from a webhook with no browser context. Record consent on the order/lead when it is created:

```ts
type ConsentSnapshot = {
  ad_storage: 'granted' | 'denied';
  ad_user_data: 'granted' | 'denied';
  ad_personalization: 'granted' | 'denied';
  analytics_storage: 'granted' | 'denied';
  region?: string;          // e.g. 'DE', 'US-CA', from your CMP or geo lookup
  source: 'cmp' | 'default';
  at: string;               // ISO time
};

// at send time
function mayForwardWithUserData(c?: ConsentSnapshot) {
  return c?.ad_storage === 'granted' && c?.ad_user_data === 'granted';
}
```

If there is no snapshot, treat it as denied for opt-in regions. Read the CMP's stored decision server-side (most CMPs keep it in a first-party cookie your server can read) or send it with the checkout/lead request.

For Google uploads, also pass the snapshot as the request's consent fields (`consent.adUserData` / `adPersonalization` in the Data Manager API). Whether to upload a conversion at all for a visitor who denied `ad_user_data`, without user data and with consent `CONSENT_DENIED`, is a policy choice for the owner; the conservative default is not to.

## Google Consent Mode v2

Four parameters, each `'granted'` or `'denied'`:

| Parameter | Controls |
|---|---|
| `ad_storage` | Ad cookies/storage. Denied: "No new cookies pertaining to advertising may be written." |
| `analytics_storage` | Analytics cookies/storage |
| `ad_user_data` | Sending user data related to advertising to Google |
| `ad_personalization` | Personalized advertising (remarketing). Personalized ads need both this and `ad_user_data`. |

**Default first, on every page, before any `config` or `event` command**, synchronously (Google: "Don't set default consent states asynchronously"):

```html
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  // Opt-in regions: deny by default. List regions with ISO 3166-2 codes.
  gtag('consent', 'default', {
    ad_storage: 'denied', ad_user_data: 'denied', ad_personalization: 'denied', analytics_storage: 'denied',
    region: ['AT','BE','BG','HR','CY','CZ','DK','EE','FI','FR','DE','GR','HU','IS','IE','IT','LV','LI','LT',
             'LU','MT','NL','NO','PL','PT','RO','SK','SI','ES','SE','GB','CH'],
    wait_for_update: 500
  });
  // Everyone else: your policy (a default without region applies to all visitors).
  gtag('consent', 'default', {
    ad_storage: 'granted', ad_user_data: 'granted', ad_personalization: 'granted', analytics_storage: 'granted'
  });
</script>
<!-- then load gtag.js / GTM -->
```

On the banner answer, and again on **every page load** (Consent Mode does not remember choices):

```js
gtag('consent', 'update', {
  ad_storage: accepted ? 'granted' : 'denied',
  ad_user_data: accepted ? 'granted' : 'denied',
  ad_personalization: accepted ? 'granted' : 'denied',
  analytics_storage: analyticsAccepted ? 'granted' : 'denied'
});
```

**Basic vs advanced.** Basic: Google tags don't load until the visitor interacts with the banner; nothing is sent before consent. Advanced: tags load immediately with denied defaults and send cookieless pings; Google uses them for conversion modeling. Advanced mode sends requests before consent, so it is a legal decision, not an engineering default. Implement basic unless the owner explicitly chose advanced. Basic is what "no firing before consent" means.

Optional: `gtag('set', 'url_passthrough', true)` passes click info through URLs when `ad_storage` is denied; `gtag('set', 'ads_data_redaction', true)` redacts ad click identifiers when `ad_storage` is denied (no effect when granted).

**EEA**: Google requires advertisers to collect consent from EEA end users and send consent signals (Consent Mode or TCF) to keep measurement, personalization and remarketing. A Google-certified CMP is optional for advertisers (required for publishers) and updates Consent Mode for you; a custom banner must implement v2 itself.

## Meta Pixel consent API

```js
fbq('consent', 'revoke');           // before init, on every page
fbq('init', '<PIXEL_ID>');
fbq('track', 'PageView');
// once the visitor accepts advertising:
fbq('consent', 'grant');
```

Revoke pauses pixel fires; grant releases them. Equivalent and simpler: don't load the pixel script at all until consent. Either way, also gate your server-side CAPI call on the stored consent.

## Other networks

TikTok, Microsoft UET and the others are covered in other-networks.md. The safe pattern that works for every tag: **don't load the tag until consent**, and gate the server call on the stored snapshot.

## Shopify

- Shopify's Customer Privacy API (`window.Shopify.customerPrivacy`, methods `marketingAllowed()`, `analyticsProcessingAllowed()`, `preferencesProcessingAllowed()`, `saleOfDataAllowed()`) applies consent to pixels, audiences and checkout. It fires a `visitorConsentCollected` document event when consent changes.
- **App pixels** declare required permissions in `shopify.extension.toml` `[customer_privacy]` (`analytics`, `marketing`, `preferences`, `sale_of_data` = `"enabled" | "disabled" | "ldu"`); Shopify only loads the pixel when all required permissions are granted. Omitted section = marketing and analytics required, sale_of_data `"enabled"`.
- **Custom pixels** set Permission and Data sale in the admin (Settings > Customer events > the pixel > Customer privacy). Inside the pixel, `init.customerPrivacy` has the state at page load and `api.customerPrivacy.subscribe('visitorConsentCollected', e => e.customerPrivacy)` gives changes (app pixels: `customerPrivacy` from `register`). `analytics.subscribe` does not deliver consent events.
- Shopify: for EEA customers, data "won't be used for personalized advertising unless Google Consent Mode v2 is activated and valid consent is obtained", and with a custom pixel you must add the Consent Mode snippet yourself.

## US opt-out (CCPA/CPRA, GPC) and Meta Limited Data Use

In US states with opt-out laws, honor "Do not sell or share" and Global Privacy Control as a denial of ad sharing. For Meta, send `data_processing_options: ['LDU']` with country/state (see meta.md) for opted-out California users if you still send events. On Shopify this maps to the `sale_of_data` permission.

## Testing consent

- Fresh browser profile, from an opt-in region (VPN or your CMP's geo override): load the page, **don't answer the banner**, and check the Network tab: no requests to ad domains, no `_fbp`/`_gcl_*`/`_ttp` cookies.
- Click **Reject**, navigate two pages: still nothing. Complete a test conversion: your server must not send it to ad networks (check logs).
- Click **Accept**: tags fire, the conversion goes through browser and server with the same event id.
- Tag Assistant: the first Consent event shows the defaults ("On-page Default") before any tag; after accepting, "On-page Update" shows granted.
- The is-bleeding report (`https://is-bleeding.com/scan.md?url=<domain>`) runs a real browser visit that accepts the banner and a second visit that clicks Reject, and flags pixels firing before the banner was answered or after Reject (see verification.md).

## Sources
- Consent Mode implementation: https://developers.google.com/tag-platform/security/guides/consent
- Consent Mode concepts (basic vs advanced): https://developers.google.com/tag-platform/security/concepts/consent-mode and https://support.google.com/google-ads/answer/10000067
- Consent parameters' effect on ads: https://support.google.com/google-ads/answer/13802165
- Consent Mode v2 and EEA: https://support.google.com/tagmanager/answer/13695607
- EU user consent policy audits: https://support.google.com/google-ads/answer/16724512
- Consent debugging: https://developers.google.com/tag-platform/devguides/consent-debugging
- Data Manager consent: https://developers.google.com/data-manager/api/reference/rest/v1/Consent
- Meta Pixel consent API: https://developers.facebook.com/docs/meta-pixel/implementation/gdpr
- Shopify Customer Privacy API: https://shopify.dev/docs/api/customer-privacy
- Shopify pixel privacy: https://shopify.dev/docs/api/web-pixels-api/pixel-privacy and https://shopify.dev/docs/api/web-pixels-api/standard-api/customerprivacy
- Shopify customer privacy settings: https://help.shopify.com/en/manual/privacy-and-security/privacy/customer-privacy-settings/understanding-customer-privacy-settings
