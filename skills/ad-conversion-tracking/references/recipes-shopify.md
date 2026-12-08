# Recipe: Shopify

Checked against shopify.dev, help.shopify.com and Google's Shopify page on 2026-12-08.

## Contents
- Facts that shape every Shopify setup
- Step 0: inventory what already fires
- Path A: the channel apps (default)
- Path B: custom pixel for Google Ads + enhanced conversions + Consent Mode v2
- Path C: server-side from order webhooks
- Verify
- Sources

## Facts that shape every Shopify setup

- `checkout.liquid` and **additional scripts on the Thank you / Order status pages are sunset** (Aug 28, 2025); script tags there were sunset Aug 28, 2025 (Plus) and Aug 26, 2026 (non-Plus). Purchase tracking now runs through **app pixels, custom pixels (Settings > Customer events), or channel apps**. Don't suggest pasting scripts into checkout settings.
- Pixels run in a **sandbox**. App pixels: strict sandbox. Custom pixels: lax sandbox (an iframe). In the lax sandbox, automatic page-URL detection returns a sandbox URL, not the main window's URL; take the real URL from the event (`event.context.document.location.href`). DOM scraping (forms, automatic email detection) doesn't work: pass user data manually from the event payload.
- `checkout_completed` fires **once per checkout**, usually on the Thank you page; with a post-purchase upsell it fires on the first upsell page instead. `event.data.checkout.order.id` is set only on this event. `checkout.email`/`phone` need the `read_customer_email`/`read_customer_phone` scopes for app pixels.
- Consent: Shopify's Customer Privacy API gates pixels. Custom pixels: set **Permission** (marketing) and **Data sale** in the pixel's Customer privacy section. Shopify says a custom pixel must add the Google Consent Mode v2 snippet itself.

## Step 0: inventory what already fires

Before adding anything, list every source of each conversion: theme code, Customer events (app + custom pixels), the Google & YouTube app, the Facebook & Instagram app, third-party tracking apps, GTM. Two sources sending the same conversion without a shared id double-count. In Google Ads, also check Goals > Conversions for two Primary purchase actions.

## Path A: the channel apps (default)

Use these unless you need something they can't do.

- **Meta**: Facebook & Instagram app > Settings > Data sharing settings. *Standard* = pixel only. *Enhanced* = pixel + Conversions API. *Maximum* = pixel + CAPI with a server-to-server purchase event. Enhanced and Maximum share name, location, email and phone. Don't also send Purchase to the same pixel from a custom pixel or your own CAPI code unless it uses the app's event ids.
- **Google**: Google & YouTube app > Settings > Google Ads settings > Enhanced conversions > Turn on > agree to the customer data terms. Default conversion actions: purchase, add to cart, checkout started. Google says to "remove legacy tags to prevent duplicate measurement". Neither Shopify's nor Google's page documents how the app applies Consent Mode; verify it in Tag Assistant with Accept and Reject (see Verify) before relying on it in the EEA.

## Path B: custom pixel for Google Ads + enhanced conversions + Consent Mode v2

Use when the app doesn't fit (another Google Ads account structure, custom values) and remove the app's purchase action as Primary to avoid double counting.

Settings > Customer events > Add custom pixel. Customer privacy: Permission = **Required: Marketing**; Data sale = the option that treats collection as a data sale, so visitors who opted out of sale/sharing are excluded. Code:

```js
const AW = 'AW-XXXXXXXXX';
const LABEL = 'XXXXXXXXXXXXXXXXXXX';

window.dataLayer = window.dataLayer || [];
function gtag(){ dataLayer.push(arguments); }

// Consent Mode v2 defaults, before anything else (Shopify asks custom pixels to add this).
const c0 = init.customerPrivacy;
const asConsent = (p) => {
  const ads = p.marketingAllowed && p.saleOfDataAllowed ? 'granted' : 'denied';
  return { ad_storage: ads, ad_user_data: ads, ad_personalization: ads,
           analytics_storage: p.analyticsProcessingAllowed ? 'granted' : 'denied' };
};
gtag('consent', 'default', asConsent(c0));
api.customerPrivacy.subscribe('visitorConsentCollected', (e) => gtag('consent', 'update', asConsent(e.customerPrivacy)));

const s = document.createElement('script');
s.src = 'https://www.googletagmanager.com/gtag/js?id=' + AW;
s.async = true;
document.head.appendChild(s);
gtag('js', new Date());
gtag('config', AW, { send_page_view: false });

analytics.subscribe('checkout_completed', (event) => {
  const ck = event.data.checkout;
  const a = ck.billingAddress || ck.shippingAddress || {};
  const userData = {};
  if (ck.email) userData.email = ck.email;
  if (ck.phone && ck.phone.startsWith('+')) userData.phone_number = ck.phone; // E.164 only
  if (a.firstName && a.lastName && a.zip && a.countryCode) {
    userData.address = { first_name: a.firstName, last_name: a.lastName, street: a.address1,
                         city: a.city, region: a.provinceCode, postal_code: a.zip, country: a.countryCode };
  }
  gtag('set', 'user_data', userData);
  gtag('event', 'conversion', {
    send_to: AW + '/' + LABEL,
    value: Number(ck.totalPrice?.amount),      // pick total vs subtotal once, keep it consistent
    currency: ck.currencyCode,
    transaction_id: String(ck.order?.id ?? ck.token), // same id your server uploads use
    page_location: event.context.document.location.href // sandbox URL is not the real URL
  });
});
```

Notes:
- In a custom pixel the consent API is `api.customerPrivacy.subscribe(...)` (app pixels get `customerPrivacy` from `register`). `analytics.subscribe` does not deliver consent changes.
- Because the pixel only loads with marketing consent, this is "basic" Consent Mode: nothing runs before consent.
- The sandbox limits what the Google tag can read from the storefront session (it runs in its own iframe). Don't assume the landing-page gclid reaches this tag; enhanced conversions (hashed user data) are what make these conversions matchable, and Path C adds gclid-based uploads from the server. Confirm attribution in Google Ads diagnostics after a few days.

## Path C: server-side from order webhooks

For Google offline/enhanced uploads or your own CAPI sender:

1. Subscribe to `orders/paid` (or `orders/create`); requires `read_orders`. Verify `X-Shopify-Hmac-SHA256` (base64 HMAC-SHA256 of the **raw** body with the app's client secret). Dedup deliveries on `X-Shopify-Webhook-Id`; Shopify retries 8 times over 4 hours and expects a 200 within 5 s, so enqueue and return.
2. Read attribution from the order (GraphQL Admin API; REST Admin is legacy since Oct 1, 2024):
   ```graphql
   query ($id: ID!) {
     order(id: $id) {
       id name createdAt clientIp email phone
       totalPriceSet { shopMoney { amount currencyCode } }
       customAttributes { key value }
       customerJourneySummary { ready firstVisit { landingPage occurredAt } lastVisit { landingPage occurredAt } }
     }
   }
   ```
   Parse `gclid`/`gbraid`/`wbraid`/`fbclid` from `landingPage` URLs (the last visit is usually the paid click). If `customerJourneySummary.ready` is false, retry later. `landingPageUrl` on Order is deprecated.
3. Optional: capture click ids yourself in the theme into cart attributes (`/cart/update.js` with `{ attributes: { __gclid: '...' } }`; a `__` prefix makes the attribute private) and read them from `customAttributes`. Only do this after marketing consent (it stores an ad identifier). Shopify's docs don't state the cart-to-order mapping explicitly; confirm on a test order.
4. Check consent before sending: the order doesn't carry the visitor's Customer Privacy choice. Either record it yourself (cart attribute set by a consent-gated theme script) or only use orders whose journey data exists (journey data comes from the online store's tracking, which is itself consent-gated). Don't send user data for visitors who declined.
5. Send: Google via the Data Manager API (google.md) with `transactionId` = the same id as the pixel's `transaction_id`; Meta via CAPI (meta.md) with `event_id` = the pixel's `eventID`.

## Verify

- Place a test order with Accept and one with Reject (from an EEA IP for the EEA case). With Reject: no requests to Google/Meta domains in the Network tab, and your server sends nothing.
- Tag Assistant on the storefront (Consent events, conversion tag with `transaction_id`).
- Meta Test Events with the app's or your test code.
- The is-bleeding report (`https://is-bleeding.com/scan.md?url=<storedomain>`): what pixels fire, whether they wait for the banner, and whether a server path is visible. A homepage scan doesn't reach checkout, so purchase events must be checked with the network tools.

## Sources
- Checkout.liquid / additional scripts sunset: https://shopify.dev/docs/storefronts/themes/architecture/layouts/checkout-liquid
- Web Pixels API (sandboxes): https://shopify.dev/docs/api/web-pixels-api
- Pixels overview, sandbox limitations: https://help.shopify.com/en/manual/promoting-marketing/pixels/overview
- Custom pixels: https://help.shopify.com/en/manual/promoting-marketing/pixels/custom-pixels and https://help.shopify.com/en/manual/promoting-marketing/pixels/custom-pixels/manage
- checkout_completed: https://shopify.dev/docs/api/web-pixels-api/standard-events/checkout_completed
- init / customerPrivacy in pixels: https://shopify.dev/docs/api/web-pixels-api/standard-api/init and https://shopify.dev/docs/api/web-pixels-api/standard-api/customerprivacy
- App pixels and privacy: https://shopify.dev/docs/apps/build/marketing-analytics/build-web-pixels and https://shopify.dev/docs/api/web-pixels-api/pixel-privacy
- Customer privacy settings, Consent Mode note: https://help.shopify.com/en/manual/privacy-and-security/privacy/customer-privacy-settings/understanding-customer-privacy-settings
- Webhooks (HMAC, retries): https://shopify.dev/docs/apps/build/webhooks/subscribe/https and https://shopify.dev/docs/api/admin-graphql/latest/enums/WebhookSubscriptionTopic
- Order, CustomerJourneySummary, CustomerVisit: https://shopify.dev/docs/api/admin-graphql/latest/objects/Order , https://shopify.dev/docs/api/admin-graphql/latest/objects/CustomerJourneySummary , https://shopify.dev/docs/api/admin-graphql/latest/objects/CustomerVisit
- Cart attributes: https://shopify.dev/docs/api/ajax/reference/cart
- Meta data sharing levels: https://help.shopify.com/en/manual/promoting-marketing/analyze-marketing/meta-data-sharing
- Google & YouTube app enhanced conversions: https://support.google.com/google-ads/answer/13494537
