# Recipe: Next.js (App Router)

Checked against nextjs.org and vercel.com docs on 2026-12-08. Current stable major: Next.js 16.

## Contents
- Version facts
- Files
- 1. Consent-gated browser tags
- 2. Capture click ids (consent-aware)
- 3. Attach ids and consent to the order
- 4. Send from the payment webhook
- 5. Browser copy with the same id
- Verify
- Sources

## Version facts

- Next.js 16 renamed `middleware` to **`proxy`** (`proxy.ts`). Use `middleware.ts` only on 15.x and earlier.
- `cookies()` and `headers()` are **async** since 15 (`await cookies()`).
- `after()` from `next/server` (stable since 15.1) runs work after the response. It is best-effort: same process, no retries, stops at `maxDuration`. Next.js says to use a background job for work that must complete. Revenue events qualify: record a "pending" row and have a job/cron retry it, or use a queue.
- `NextRequest.ip` was removed in 15. On Vercel use `ipAddress(request)` from `@vercel/functions`, or the `x-forwarded-for` header (Vercel overwrites it with the client IP). Elsewhere, read the header your proxy/CDN sets.
- `node:crypto` is not in the Edge runtime: keep CAPI senders in Node route handlers.

## Files

```
proxy.ts                               # capture click ids when consent is already known
app/components/tracking.tsx           # consent-gated pixel + in-memory click ids until consent
app/api/attribution/route.ts           # stores click ids after consent
app/(shop)/checkout/actions.ts         # copies ids + consent + event id onto the order
app/api/webhooks/payments/route.ts     # sends server events
lib/attribution.ts                     # shared constants
lib/meta.ts                            # payload builder from meta.md
```

## 1. Consent-gated browser tags

Load ad tags only after consent (basic mode). Use `next/script` with `afterInteractive` (default) inside a client component that renders only when consent is granted. Your CMP exposes the decision; `useAdConsent()` below stands for that hook.

## 2. Capture click ids (consent-aware)

```ts
// lib/attribution.ts
export const CLICK_PARAMS = ['gclid', 'gbraid', 'wbraid', 'fbclid', 'ttclid', 'msclkid', 'epik', 'ScCid', 'rdt_cid', 'li_fat_id'] as const;
export const ATTR_COOKIE = '__attr';
export type Attribution = { ids: Record<string, string>; firstSeenMs: number; landing: string };
export const hasAdConsent = (cookieValue?: string) => cookieValue === 'granted'; // adapt to your CMP's cookie
```

```ts
// proxy.ts (Next 16; middleware.ts on 15)
import { NextResponse, type NextRequest } from 'next/server';
import { CLICK_PARAMS, ATTR_COOKIE, hasAdConsent } from './lib/attribution';

export function proxy(req: NextRequest) {
  const ids = Object.fromEntries(
    CLICK_PARAMS.flatMap((k) => { const v = req.nextUrl.searchParams.get(k); return v ? [[k, v]] : []; }),
  );
  const res = NextResponse.next();
  // Only persist an ad identifier when consent is already granted. Otherwise the client holds it in memory (step below).
  if (Object.keys(ids).length && hasAdConsent(req.cookies.get('ad_consent')?.value)) {
    res.cookies.set(ATTR_COOKIE, JSON.stringify({ ids, firstSeenMs: Date.now(), landing: req.nextUrl.href }), {
      httpOnly: true, secure: true, sameSite: 'lax', path: '/', maxAge: 60 * 60 * 24 * 90,
    });
  }
  return res;
}
export const config = { matcher: ['/((?!_next|api|.*\\..*).*)'] };
```

```tsx
// app/components/tracking.tsx
'use client';
import Script from 'next/script';
import { useEffect } from 'react';
import { CLICK_PARAMS } from '@/lib/attribution';

// Module-level memory survives client-side navigation without writing anything to the device.
let pending: { ids: Record<string, string>; firstSeenMs: number; landing: string } | null = null;
if (typeof window !== 'undefined') {
  const u = new URL(location.href);
  const ids = Object.fromEntries(CLICK_PARAMS.flatMap((k) => (u.searchParams.get(k) ? [[k, u.searchParams.get(k)!]] : [])));
  if (Object.keys(ids).length) pending = { ids, firstSeenMs: Date.now(), landing: u.href };
}

export function Tracking({ pixelId }: { pixelId: string }) {
  const consent = useAdConsent(); // 'granted' | 'denied' | 'unknown', from your CMP
  useEffect(() => {
    if (consent === 'granted' && pending) {
      fetch('/api/attribution', { method: 'POST', body: JSON.stringify(pending), keepalive: true });
      pending = null;
    }
    if (consent === 'denied') pending = null; // Reject: drop it
  }, [consent]);

  if (consent !== 'granted') return null;
  return (
    <Script id="meta-pixel">{`
      !function(f,b,e,v,n,t,s){if(f.fbq)return;n=f.fbq=function(){n.callMethod?n.callMethod.apply(n,arguments):n.queue.push(arguments)};if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';n.queue=[];t=b.createElement(e);t.async=!0;t.src=v;s=b.getElementsByTagName(e)[0];s.parentNode.insertBefore(t,s)}(window,document,'script','https://connect.facebook.net/en_US/fbevents.js');
      fbq('init', '${pixelId}'); fbq('track', 'PageView');
    `}</Script>
  );
}
```

`app/api/attribution/route.ts` checks the consent cookie again, validates the payload (known keys, length limits), and sets the same `__attr` cookie as `proxy.ts`.

## 3. Attach ids and consent to the order

```ts
// app/(shop)/checkout/actions.ts
'use server';
import { cookies, headers } from 'next/headers';
import { ATTR_COOKIE, hasAdConsent, type Attribution } from '@/lib/attribution';

export async function createCheckout(cartId: string) {
  const c = await cookies();
  const h = await headers();
  const attr: Attribution | null = JSON.parse(c.get(ATTR_COOKIE)?.value ?? 'null');
  const order = await db.order.create({ data: { cartId /* ... */ } });
  await db.order.update({
    where: { id: order.id },
    data: {
      eventId: `order_${order.id}`,                       // the one id for every copy
      adConsent: hasAdConsent(c.get('ad_consent')?.value),
      clickIds: attr?.ids ?? {},
      clickFirstSeenMs: attr?.firstSeenMs ?? null,
      fbp: c.get('_fbp')?.value ?? null,
      fbc: c.get('_fbc')?.value ?? null,
      ip: h.get('x-forwarded-for')?.split(',')[0]?.trim() ?? null,
      userAgent: h.get('user-agent'),
      sourceUrl: h.get('referer'),
    },
  });
  // Pass order.id into the payment provider's metadata so the webhook finds it.
}
```

## 4. Send from the payment webhook

```ts
// app/api/webhooks/payments/route.ts
import { after } from 'next/server';
import { metaEvent, sendToMeta, resolveFbc } from '@/lib/meta';

export async function POST(req: Request) {
  const raw = await req.text();
  const evt = verifyProviderSignature(raw, req.headers);      // your provider's SDK; reject if invalid
  if (evt.type !== 'payment.succeeded') return new Response(null, { status: 200 });

  const order = await db.order.markPaid(evt.orderId);          // idempotent
  if (!order.adConsent) return new Response(null, { status: 200 }); // Reject means no ad event

  await db.outbox.create({ data: { orderId: order.id, network: 'meta', status: 'pending' } });
  after(() => flushOutbox(order.id));                           // fast path; a cron retries 'pending' rows
  return new Response(null, { status: 200 });
}

async function flushOutbox(orderId: string) {
  const o = await db.order.find(orderId);
  await sendToMeta([metaEvent({
    name: 'Purchase', id: o.eventId, time: o.paidAt, url: o.sourceUrl ?? 'https://shop.example.com/checkout',
    value: o.total, currency: o.currency, orderId: o.id,
    user: { email: o.email, phone: o.phoneE164, externalId: o.customerId, ip: o.ip, ua: o.userAgent,
            fbp: o.fbp, fbc: resolveFbc(o.fbc, o.clickIds.fbclid, o.clickFirstSeenMs) },
  })], { pixelId: process.env.META_PIXEL_ID!, token: process.env.META_CAPI_TOKEN!, testCode: process.env.META_TEST_EVENT_CODE });
  await db.outbox.markSent(orderId, 'meta');
}
```

Google: in the same outbox, upload to the Data Manager API with `transactionId: o.eventId` and the stored `gclid`/`gbraid`/`wbraid` (google.md).

## 5. Browser copy with the same id

On the confirmation page (server component loads the paid order, client component fires once). With `afterInteractive`, the component's effect can run before the pixel's `<Script>` has defined `fbq`, and `window.fbq?.(...)` then drops the event silently. Wait for it instead of defining your own stub (the base code skips loading when `fbq` already exists):

```tsx
'use client';
import { useEffect, useRef } from 'react';

function whenReady(name: 'fbq' | 'gtag', cb: () => void, tries = 50) {
  if (typeof (window as any)[name] === 'function') return cb();
  if (tries > 0) setTimeout(() => whenReady(name, cb, tries - 1), 200); // ~10 s, then give up: the server copy still counts
}

export function PurchaseTags({ eventId, value, currency }: { eventId: string; value: number; currency: string }) {
  const fired = useRef(false);
  useEffect(() => {
    if (fired.current) return;
    fired.current = true;
    whenReady('fbq', () => (window as any).fbq('track', 'Purchase', { value, currency }, { eventID: eventId }));
    whenReady('gtag', () => (window as any).gtag('event', 'conversion', { send_to: 'AW-XXX/LABEL', value, currency, transaction_id: eventId }));
  }, [eventId, value, currency]);
  return null;
}
```

If consent was refused the tags never load, nothing fires, and the server sends nothing either. Values come from your database, never from query parameters.

## Verify

1. Set `META_TEST_EVENT_CODE` in a preview deployment; place an order with consent; Meta Test Events shows one Purchase received from Browser and Server, deduplicated, with your event id.
2. Same with Reject: no pixel requests, no outbox row.
3. Land with `?fbclid=test123` before accepting, accept on the second page, buy: the server event's `fbc` ends in `.test123` (case preserved).
4. The is-bleeding report for the deployed site (`https://is-bleeding.com/scan.md?url=<your-domain>`) (see verification.md).

## Sources
- proxy (middleware rename): https://nextjs.org/docs/app/api-reference/file-conventions/proxy
- cookies / headers async: https://nextjs.org/docs/app/api-reference/functions/cookies and https://nextjs.org/docs/app/api-reference/functions/headers
- after: https://nextjs.org/docs/app/api-reference/functions/after
- Script strategies: https://nextjs.org/docs/app/api-reference/components/script
- NextRequest ip removed: https://nextjs.org/docs/app/api-reference/functions/next-request and https://nextjs.org/docs/app/guides/upgrading/version-15
- Vercel request headers (x-forwarded-for): https://vercel.com/docs/headers/request-headers
- Route handlers: https://nextjs.org/docs/app/api-reference/file-conventions/route
