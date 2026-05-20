# Tracker reference

Complete reference for the Umami client tracker, server-side ingestion endpoints, SPA behavior, ad-blocker bypass, and replay configuration. Use SKILL.md for the quickstart; come here for the exhaustive list and the exact shapes.

## 1. The script tag

```html
<script
  defer
  src="https://your-umami.example.com/script.js"
  data-website-id="94db1cb1-74f4-4a40-ad6c-962362670409"
></script>
```

`defer` is recommended (loads after HTML parses, executes in order). Place inside `<head>`. Only `data-website-id` is mandatory.

### Every supported `data-*` attribute

| Attribute | Since | Default | Effect |
| --- | --- | --- | --- |
| `data-website-id` | v2.0 | — | UUID of the website (required). Generated when the site is added in Umami. |
| `data-host-url` | v2.0 | script's own origin | Override the host that receives beacons. Use when the script is on the marketing domain but the Umami API lives elsewhere. |
| `data-auto-track` | v2.0 | `true` | If `false`, the tracker still loads but records nothing automatically; you must call `umami.track()` yourself. |
| `data-domains` | v2.0 | all | Comma-delimited hostnames; tracker no-ops on anything else. Matches `window.location.hostname` literally, so include `www.` if you serve from there. |
| `data-tag` | v2.11 | none | Stamps every event with this tag string. Filterable in the UI; ideal for A/B variants, region rollouts, and audience labels. |
| `data-performance` | v3.1 | `false` | Auto-collects Core Web Vitals (LCP, INP, CLS, FCP, TTFB) via `PerformanceObserver`. Sent as a separate `performance` payload. |
| `data-exclude-search` | v2.11 | `false` | Strip `?query=string` before sending the URL. |
| `data-exclude-hash` | v2.16 | `false` | Strip `#fragment` before sending the URL. Set this if your SPA uses hash routing but you do not want each `#` change tracked. |
| `data-do-not-track` | v2.17 | `false` | Skip sending when the browser sets `Navigator.doNotTrack`. |
| `data-before-send` | v2.18 | none | Name of a globally-defined function called before every beacon. Return a payload to send, or any falsy value to drop. |

### `data-before-send` shape

```html
<script>
  function umamiBeforeSend(type, payload) {
    // type is 'event', 'identify', or 'performance'
    if (payload.url?.startsWith('/admin')) return false;        // drop admin pages
    if (payload.data?.email) delete payload.data.email;         // scrub PII
    return payload;                                              // continue sending
  }
</script>
<script
  defer
  src="https://your-umami.example.com/script.js"
  data-website-id="..."
  data-before-send="umamiBeforeSend"
></script>
```

The handler runs for every payload type, so check `type` if you only want to filter events. Returning `false`, `null`, `undefined`, or `0` cancels the send.

## 2. The tracker API (`window.umami`)

Available after the script loads. In SPAs, guard against a not-yet-loaded tracker:

```js
if (typeof window !== 'undefined' && window.umami) {
  window.umami.track('event-name', { ... });
}
```

### Function signatures

```ts
// Pageview
umami.track(): void;

// Custom event with no data
umami.track(eventName: string): void;

// Custom event with data
umami.track(eventName: string, data: Record<string, unknown>): void;

// Fully custom payload (replaces defaults)
umami.track(payload: object): void;

// Function form: merge into the default payload
umami.track(propsCallback: (defaults: Payload) => Payload): void;

// Identify a user (and/or set session properties)
umami.identify(distinctId: string): void;
umami.identify(distinctId: string, sessionData: object): void;
umami.identify(sessionData: object): void;
```

### Default payload that Umami builds automatically

| Field | Source |
| --- | --- |
| `website` | `data-website-id` |
| `hostname` | `window.location.hostname` |
| `url` | pathname + search (subject to `data-exclude-search` / `data-exclude-hash`) |
| `referrer` | `document.referrer` (if from same hostname, replaced with previous tracked URL) |
| `title` | `document.title` |
| `language` | `navigator.language` |
| `screen` | `${screen.width}x${screen.height}` |

To override just one field:

```js
umami.track(props => ({ ...props, url: '/virtual/welcome-modal', title: 'Welcome modal' }));
```

To override the event timestamp (e.g. when batching deferred sends), include a UNIX-seconds value:

```js
umami.track(props => ({
  ...props,
  name: 'queued-event',
  timestamp: 1771523787, // Math.floor(Date.now() / 1000)
}));
```

### Event-data limits

| Type | Cap |
| --- | --- |
| Numbers | precision capped at 4 decimal places |
| Strings | 500 chars |
| Arrays | serialized to string, capped at 500 chars |
| Objects | 50 keys max (each array counts as 1 key) |

Event names cap at 50 characters. Sending event data without an event name is rejected.

### Special event-data keys

These keys, when present, feed dedicated insights:

| Key | Type | Used by |
| --- | --- | --- |
| `revenue` | number | Revenue insight (aggregated by `currency`) |
| `currency` | string (ISO 4217) | Revenue insight; unknown codes default to `USD` |

If you use the data-attribute syntax (`data-umami-event-revenue="19.99"`), Umami still recognises it for the Revenue insight — the value is stored as a string but parsed for aggregation.

## 3. Single-page-application behavior

The tracker hooks `history.pushState`, `history.replaceState`, and `popstate`. Any of these triggers a new page-view beacon with the updated URL and title. This means:

- **React, Next.js (App or Pages Router), Vue, Nuxt, Angular, SvelteKit, Remix, Solid Router** — load the script once in your root layout/`index.html`. Do nothing else.
- **Astro view-transitions** — the page-load event isn't a `pushState`. Listen for `astro:page-load` and call `umami.track()` yourself:

  ```html
  <script is:inline>
    document.addEventListener('astro:page-load', () => {
      if (window.umami) window.umami.track();
    });
  </script>
  ```

- **Hash routing (`/#/foo`)** — tracked by default. If you do not want each hash change recorded, set `data-exclude-hash="true"`.

### Next.js App Router

```tsx
// app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <html>
      <head>
        <script
          defer
          src="https://your-umami.example.com/script.js"
          data-website-id="your-website-id"
        />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

Or with the `Script` component:

```tsx
import Script from 'next/script';

<Script
  src="https://your-umami.example.com/script.js"
  data-website-id="your-website-id"
  strategy="afterInteractive"
/>
```

### Nuxt

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  app: {
    head: {
      script: [{
        src: 'https://your-umami.example.com/script.js',
        defer: true,
        'data-website-id': 'your-website-id',
      }],
    },
  },
});
```

**Pitfall:** do not call `umami.track()` inside `useEffect`/`onMounted`/`watchEffect` on route change — auto-tracking already covers it and you will see doubled pageview counts.

## 4. Distinct IDs and session data

```js
umami.identify('user_42');                            // set ID for the current session
umami.identify('user_42', { plan: 'pro', team: 'X' }); // ID + session properties
umami.identify({ plan: 'pro', team: 'X' });           // just session properties
```

ID limit: 50 characters. Hash anything longer (e.g. `sha256(email)`). Call this once after login; subsequent events on the session are linked, and the **Sessions** page lets you search by Distinct ID across the chosen date range.

Session properties (the object you pass alongside or alone) appear on the visitor profile and can be used as breakdown dimensions. Avoid storing PII; if you need to correlate users across logins without an identifier, hash a stable internal value.

## 5. Server-side ingestion

Two endpoints, both POST, both require a non-empty `User-Agent` header.

### `/api/send` — one event at a time

```bash
curl -X POST https://your-umami.example.com/api/send \
  -H "Content-Type: application/json" \
  -H "User-Agent: MyApp/1.0" \
  -d '{
    "type": "event",
    "payload": {
      "website": "your-website-id",
      "hostname": "example.com",
      "language": "en-US",
      "url": "/checkout",
      "name": "payment-received",
      "data": { "revenue": 49.99, "currency": "USD" }
    }
  }'
```

`type` is `"event"` for both pageviews and named events (an event without `name` is treated as a pageview), or `"identify"` to set a Distinct ID/session data.

### `/api/batch` — bulk ingest

```json
{
  "events": [
    { "type": "event", "payload": { "website": "...", "url": "/p/1" } },
    { "type": "event", "payload": { "website": "...", "url": "/p/2" } }
  ]
}
```

Use for historical backfills or high-volume backends. Same headers required.

### Node client

```bash
npm install @umami/node
```

```js
import Umami from '@umami/node';

const umami = new Umami({
  hostUrl: 'https://your-umami.example.com',
  websiteId: 'your-website-id',
});

await umami.track({ url: '/api/checkout', title: 'Checkout API' });
await umami.track('payment-received', { revenue: 49.99, currency: 'USD' });
```

### Identify payload, server-side

```json
{
  "type": "identify",
  "payload": {
    "website": "your-website-id",
    "id": "user_42",
    "data": { "plan": "pro" }
  }
}
```

## 6. Performance / Core Web Vitals

Enable with `data-performance="true"`. Collected metrics, thresholds (Google's), and shown percentiles:

| Metric | Good | Needs work | Poor |
| --- | --- | --- | --- |
| LCP — Largest Contentful Paint | < 2,500 ms | 2,500–4,000 ms | > 4,000 ms |
| INP — Interaction to Next Paint | < 200 ms | 200–500 ms | > 500 ms |
| CLS — Cumulative Layout Shift | < 0.1 | 0.1–0.25 | > 0.25 |
| FCP — First Contentful Paint | < 1,800 ms | 1,800–3,000 ms | > 3,000 ms |
| TTFB — Time to First Byte | < 800 ms | 800–1,800 ms | > 1,800 ms |

Results display at p50, p75 (Google's CWV scoring percentile), and p95. Broken down by Pages and by Environment (device/browser) at the bottom of the Performance tab.

## 7. Replays (v3.1+)

Replays use a **separate** script file: `recorder.js`, not `script.js`. Enable per-website in the Umami dashboard first, then update the embed:

```html
<script
  defer
  src="https://your-umami.example.com/recorder.js"
  data-website-id="your-website-id"
  data-sample-rate="0.15"
  data-mask-level="moderate"
  data-max-duration="300000"
></script>
```

| Option | Attribute | Default | Notes |
| --- | --- | --- | --- |
| Sample rate | `data-sample-rate` | `0.15` | Fraction of sessions to record (0–1). |
| Mask level | `data-mask-level` | `moderate` | `moderate` masks input values; `strict` masks all inputs and all on-page text. |
| Max duration | `data-max-duration` | `300000` (5 min) | Milliseconds; recording stops at this length. |
| Block selector | `data-block-selector` | — | CSS selector for elements to omit entirely (e.g. `.sensitive-widget`). |

Replays are stored for 30 days. Only sessions started after enabling are recorded — there is no backfill.

## 8. Bypassing ad blockers

Three approaches, in order of robustness:

### 8a. Proxy the script and beacon endpoint through your own domain

Nginx/Apache reverse proxy, or a simple Express handler:

```js
app.get('/stats.js', async (req, res) => {
  const r = await fetch('https://cloud.umami.is/script.js');
  res.type('application/javascript').send(await r.text());
});
```

Then embed:

```html
<script defer src="/stats.js" data-website-id="..."></script>
```

For Next.js, use the `rewrites()` config.

### 8b. Self-host the script (download and serve)

Download `https://cloud.umami.is/script.js`, save to your domain, and set `data-host-url` to the Umami API. Less robust than proxying because the script can change.

### 8c. Rename the endpoints (self-hosted Umami only)

Set environment variables on the Umami server:

| Env var | Effect |
| --- | --- |
| `TRACKER_SCRIPT_NAME` | Renames `/script.js` to anything you choose, e.g. `/u.js` |
| `COLLECT_API_ENDPOINT` | Renames `/api/send` to anything, e.g. `/api/u` — the tracker script picks this up automatically |

## 9. Filtering visits you don't want counted

Several layers:

- **Don't track yourself**: in the Umami dashboard, enable the option that adds a long-lived `umami.disabled=1` to your `localStorage` — the tracker skips sending while this flag is present. Useful for admin/staff browsers.
- **Honor browser DNT**: `data-do-not-track="true"`.
- **Restrict to production hostnames**: `data-domains="mywebsite.com,www.mywebsite.com"` makes the tracker no-op on `localhost`, preview deploys, etc.
- **Custom filter**: `data-before-send="fn"` lets you drop specific URLs or roles (e.g. logged-in admins).

## 10. Ad-click IDs auto-captured

When present in the query string, these are stored on the event and used by the Attribution insight:

`gclid` (Google Ads), `fbclid` (Meta), `msclkid` (Microsoft Ads), `ttclid` (TikTok), `li_fat_id` (LinkedIn), `twclid` (X/Twitter).

You don't need to do anything — landing on `/?gclid=abc` records the value automatically.
