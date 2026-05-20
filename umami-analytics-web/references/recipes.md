# Recipes — copy-paste patterns

Each recipe shows the markup or code, the event-name and properties Umami will record, and which Umami insight to use afterward. Pick a *stable* event name per category and vary by *property* — that way one Goal/Funnel covers all variants.

## Naming convention used in these recipes

- Event names are lower_snake_case nouns or verb_objects: `cta_click`, `affiliate_click`, `promo_apply`, `checkout_complete`.
- Property names are lower_snake_case: `partner`, `placement`, `revenue`, `currency`, `order_id_hash`.
- Keep the same event name across variants (different buttons, different products) and use properties to distinguish — this lets a single Goal cover all of them and lets Breakdown compare variants.

## 1. CTAs (call-to-action buttons)

### Markup

```html
<button
  data-umami-event="cta_click"
  data-umami-event-label="start-free-trial"
  data-umami-event-location="hero"
  data-umami-event-variant="control"
>
  Start free trial
</button>
```

Record: event `cta_click` with `{ label: 'start-free-trial', location: 'hero', variant: 'control' }`.

### JS variant (when the button is built dynamically)

```js
function onCtaClick(label, location) {
  umami.track('cta_click', { label, location });
}
```

### Analysis

- **Goal** on `cta_click` → conversion rate for any CTA.
- **Breakdown** by `label` or `location` → which CTA / which page section performs best.
- **Funnel** with `cta_click` as step 1 and `signup_complete` as step 2 → drop-off between click and conversion.

## 2. Outbound links (links to other domains)

### Per-link, explicit

```html
<a
  href="https://www.external-website.com"
  data-umami-event="outbound_click"
  data-umami-event-url="https://www.external-website.com"
>
  External link
</a>
```

### Site-wide auto-attribute (paste once before `</body>`)

```html
<script>
  (() => {
    const name = 'outbound_click';
    document.querySelectorAll('a').forEach(a => {
      if (a.host !== window.location.host && !a.getAttribute('data-umami-event')) {
        a.setAttribute('data-umami-event', name);
        a.setAttribute('data-umami-event-url', a.href);
      }
    });
  })();
</script>
```

For SPAs that render links after page load, wrap the body in a `MutationObserver` or call it after each route transition.

### Analysis

- **Breakdown** events by the `url` property to see which external domains are clicked most.

## 3. Affiliate links

Affiliate links are outbound links you want to attribute and break down by partner, slot, campaign, and the user-visible label. Use a separate event name from generic outbound so they don't get mixed.

### Markup

```html
<a
  href="https://partner.example.com/?ref=mysite&offer=summer"
  rel="sponsored noopener"
  target="_blank"
  data-umami-event="affiliate_click"
  data-umami-event-partner="example"
  data-umami-event-offer="summer"
  data-umami-event-slot="article-inline"
  data-umami-event-label="Deal of the day"
>
  Deal of the day
</a>
```

Record: event `affiliate_click` with `{ partner, offer, slot, label }`.

### Why `rel="sponsored noopener"`

Search engines treat `rel="sponsored"` as a hint that the link is paid; `noopener` keeps the destination from manipulating the opener window. Neither affects Umami tracking; they're SEO/security hygiene.

### When you also need to record a conversion *value*

If you know an estimated commission per click, use JS to keep the number type:

```js
function trackAffiliate(partner, offer, slot, estimatedCommission) {
  umami.track('affiliate_click', {
    partner, offer, slot,
    estimatedCommission, // number
    currency: 'USD',
  });
}
```

Pairing `estimatedCommission` with `currency` lets the **Revenue** insight aggregate it.

### Analysis

- **Goal** on `affiliate_click` → site-wide affiliate_click rate.
- **Breakdown** by `partner` → revenue contribution per partner.
- **Breakdown** by `slot` → which placement (sidebar, inline, footer) drives clicks.
- **Attribution** insight with `affiliate_click` as the conversion event + Last-Click model → which UTM source ended up driving the click.

## 4. Promotions / coupons / banners

One stable event name per *stage*; vary by `code`. Track *view* (impression), *apply* (used), and *dismiss* if relevant. This gives you an apply-rate per promo.

### JS

```js
// When a coupon banner becomes visible
umami.track('promo_view', { code: 'SUMMER20', placement: 'sticky-banner' });

// When the user types/clicks to apply it
umami.track('promo_apply', { code: 'SUMMER20', discount: 5.0, currency: 'USD' });

// (Optional) when dismissed
umami.track('promo_dismiss', { code: 'SUMMER20' });
```

### Data-attribute form for an apply button

```html
<button
  data-umami-event="promo_apply"
  data-umami-event-code="SUMMER20"
  data-umami-event-discount="5.00"
  data-umami-event-currency="USD"
>
  Apply coupon
</button>
```

### Analysis

- **Funnel**: step 1 = `promo_view`, step 2 = `promo_apply`, step 3 = `checkout_complete` → conversion impact of the promo.
- **Breakdown** by `code` → which coupon performs best.

## 5. File downloads (PDF, ZIP, MP3, ...)

### Per-link

```html
<a
  href="/files/report.pdf"
  data-umami-event="file-download"
  data-umami-event-file="report.pdf"
>
  Download report (PDF)
</a>
```

### Auto-attribute all common extensions

```html
<script>
  document.addEventListener('DOMContentLoaded', () => {
    const re = /\.(pdf|zip|tar|gz|rar|doc|docx|xls|xlsx|ppt|pptx|csv|mp3|mp4|dmg|exe|iso)$/i;
    document.querySelectorAll('a[href]').forEach(a => {
      if (re.test(a.href) && !a.getAttribute('data-umami-event')) {
        const filename = a.href.split('/').pop().split('?')[0];
        a.setAttribute('data-umami-event', 'file-download');
        a.setAttribute('data-umami-event-file', filename);
      }
    });
  });
</script>
```

### Analysis

- **Goal** on `file-download` → download conversion rate.
- **Breakdown** by `file` → which assets get downloaded most.

## 6. Form submissions

### Simple form (data attributes on the submit button)

```html
<form action="/subscribe" method="POST">
  <input type="email" name="email" />
  <button
    type="submit"
    data-umami-event="form_submit"
    data-umami-event-form="newsletter"
  >Subscribe</button>
</form>
```

### Form with JS handling (React, AJAX, …)

```jsx
function SignupForm() {
  async function handleSubmit(e) {
    e.preventDefault();
    umami.track('form_submit', { form: 'signup_complete', plan: 'free' });
    await submitToAPI(new FormData(e.target));
  }
  return (
    <form onSubmit={handleSubmit}>
      <input type="email" name="email" required />
      <button type="submit">Sign up</button>
    </form>
  );
}
```

### Multi-step / wizard form

Track each step so Funnel can show where users drop off:

```js
umami.track('checkout-step', { step: 'email' });
umami.track('checkout-step', { step: 'payment' });
umami.track('checkout-step', { step: 'complete' });
```

Build a Funnel with each step's `Triggered event` filter on the `checkout-step` event (Funnel matches event name; the property breakdown lets you see step-by-step counts in the Events page).

## 7. Revenue / checkout

`revenue` (number) + `currency` (ISO 4217) — always JS for the numeric types.

```js
umami.track('checkout_complete', {
  revenue: 49.99,
  currency: 'USD',
  plan: 'pro',
  order_id_hash: 'A-1029',
  items: 1,
});
```

Server-side equivalent (preferred for actually-paid transactions — your payment webhook is the source of truth):

```js
import Umami from '@umami/node';
const umami = new Umami({
  hostUrl: 'https://your-umami.example.com',
  websiteId: 'your-website-id',
});
await umami.track('payment-received', { revenue: 49.99, currency: 'USD', plan: 'pro' });
```

### Analysis

- **Revenue** insight → totals per currency over the date range.
- **Attribution** insight on `checkout_complete` → which UTM source/medium drove the purchase.

## 8. Identify a logged-in user

```js
// Right after a successful login
umami.identify(user.id, {
  plan: user.plan,
  team: user.teamId,
  signup_complete_date: user.createdAt,
});
```

ID limit: 50 characters. If your IDs are longer, hash them (e.g. `crypto.subtle.digest('SHA-256', ...)`). If you don't have a stable ID, use a hash of the email so events correlate without exposing the email itself.

### React hook

```jsx
function useIdentifyUser(user) {
  useEffect(() => {
    if (user?.id && window.umami) {
      window.umami.identify(user.id, { plan: user.plan });
    }
  }, [user?.id, user?.plan]);
}
```

### Next.js with NextAuth

```jsx
'use client';
import { useSession } from 'next-auth/react';
import { useEffect } from 'react';

export function UmamiIdentify() {
  const { data: session } = useSession();
  useEffect(() => {
    if (session?.user?.id && window.umami) {
      window.umami.identify(session.user.id);
    }
  }, [session?.user?.id]);
  return null;
}
```

## 9. A/B testing with tags

Set `data-tag` on the tracker script to a per-variant string. Filter by tag in Breakdown to compare metrics.

```html
<!-- Variant A -->
<script defer src="https://your-umami.example.com/script.js"
        data-website-id="..." data-tag="homepage-v1"></script>

<!-- Variant B -->
<script defer src="https://your-umami.example.com/script.js"
        data-website-id="..." data-tag="homepage-v2"></script>
```

Dynamic variant assignment (cookie-based 50/50 split):

```html
<script>
  var variant = document.cookie.includes('ab=v2') ? 'homepage-v2' : 'homepage-v1';
  var s = document.createElement('script');
  s.src = 'https://your-umami.example.com/script.js';
  s.setAttribute('data-website-id', '...');
  s.setAttribute('data-tag', variant);
  s.defer = true;
  document.head.appendChild(s);
</script>
```

Compare in Umami: Breakdown → field = `Tag` → see visitors / bounce / duration per variant. Or filter by `Tag` on a Goal to compare conversion rate.

## 10. Survey/quiz steps and scroll-depth markers

These tend to be the highest-volume events on content sites. Sample if needed.

```js
// Scroll-depth markers
[25, 50, 75, 100].forEach(pct => {
  // Fire once per page when the user scrolls past the threshold
  umami.track('scroll-depth', { pct, path: location.pathname });
});

// Survey/quiz progress
umami.track('quiz-progress', { quiz: 'onboarding', step: 3, total: 6 });
```

## 11. Track a virtual pageview (modal, route-less view)

Useful for modals, full-screen overlays, or onboarding panels that aren't real routes:

```js
umami.track(props => ({
  ...props,
  url: '/virtual/onboarding/step-2',
  title: 'Onboarding: pick a plan',
}));
```

This is recorded as a pageview, not an event, so it shows up in the regular page-views chart.

## 12. SPA framework cheat sheet

| Framework | Setup notes |
| --- | --- |
| Next.js (App or Pages Router) | Drop the `<script>` in the root layout (`app/layout.tsx`) or use `next/script` with `strategy="afterInteractive"`. Auto-tracking handles navigation. |
| React (Vite/CRA) | Add the script to `index.html` `<head>`. No further setup. |
| Vue / Nuxt | Plain Vue: script in `index.html`. Nuxt: `nuxt.config.ts` → `app.head.script`. |
| Angular | Script in `src/index.html`. |
| SvelteKit | `<svelte:head>` in `+layout.svelte`, or static in `app.html`. |
| Astro | If you use view-transitions, listen to `astro:page-load` and call `umami.track()` (see `tracker-reference.md`). Otherwise the script is enough. |
| Remix | Script in `root.tsx` `<head>`. |

**Universal SPA pitfalls:**
- Don't call `umami.track()` inside `useEffect`/`onMounted` on every route change — auto-tracking already fires.
- Make sure the `<script>` is loaded *once*, in a root layout that doesn't unmount on route change.
- If your router does *not* call `history.pushState` (rare), wire an explicit `umami.track()` to your router's transition event.

## 13. Backend / server-side events

For events that don't happen in the browser (payment webhooks, cron jobs, mobile-app events sent to your API):

```js
import Umami from '@umami/node';
const umami = new Umami({
  hostUrl: 'https://your-umami.example.com',
  websiteId: 'your-website-id',
});

await umami.track('payment-received', { revenue: 49.99, currency: 'USD' });
```

Or raw HTTP — note the required `User-Agent` header:

```bash
curl -X POST https://your-umami.example.com/api/send \
  -H "Content-Type: application/json" \
  -H "User-Agent: MyApp/1.0" \
  -d '{
    "type": "event",
    "payload": {
      "website": "your-website-id",
      "hostname": "example.com",
      "url": "/checkout",
      "name": "payment-received",
      "data": { "revenue": 49.99, "currency": "USD" }
    }
  }'
```

## 14. Filter out internal/staging traffic

Add to the tracker script:

```html
<script
  defer
  src="..."
  data-website-id="..."
  data-domains="acme.com,www.acme.com"
  data-do-not-track="true"
></script>
```

For finer-grained exclusion (block specific URLs, scrub a field), use `data-before-send`:

```html
<script>
  function umamiBeforeSend(type, payload) {
    if (payload.url?.startsWith('/admin')) return false;          // skip admin
    if (payload.url?.startsWith('/preview/')) return false;        // skip preview
    if (payload.data?.email) delete payload.data.email;            // scrub PII
    return payload;
  }
</script>
<script defer src="..." data-website-id="..." data-before-send="umamiBeforeSend"></script>
```

## 15. Quick checklist for a new project

1. Add the tracker `<script>` in `<head>` with `data-website-id`. If SPA, ensure it's in the root layout. Done — pageviews flow.
2. Decide your event taxonomy. Pick stable event names: `cta_click`, `affiliate_click`, `promo_view`/`promo_apply`, `form_submit`, `file-download`, `checkout_complete`. Vary by property.
3. Instrument the highest-value buttons/forms with `data-umami-event` first; JS-track only where you need typed values or revenue.
4. For paid/social/email campaigns, append UTM parameters on every URL.
5. Create a **Goal** for each conversion event so the dashboard shows real-time conversion rates.
6. Create one **Funnel** for the primary journey (landing → product page → CTA → conversion).
7. Add `data-performance="true"` if Core Web Vitals matter.
8. If you have logged-in users, call `umami.identify()` after login so Sessions can be searched by user.
9. Add Pixels for any HTML email opens and Links for any ad/social/QR placement you can't add the script to.
10. After two weeks of data, run **Attribution** on your main conversion to see which sources actually drive it.
