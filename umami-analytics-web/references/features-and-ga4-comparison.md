# Umami features and GA4 comparison

Each Umami feature listed below, with what it does, how to use it, and the closest GA4 equivalent. The order follows the dashboard sidebar.

## Mental-model differences before the feature list

These conceptual differences explain why a 1:1 mapping isn't always clean.

- **No persistent visitor identity by default.** GA4 issues a `_ga` cookie and a `client_id` that survives across sessions. Umami sets *no* cookie; a "visitor" is a rolling hash of website ID + hostname + User-Agent + a server-side salt that rotates **monthly**. So Umami's "unique visitor" counts effectively reset at the start of each calendar month. Cross-month identity requires the optional **Distinct ID** mechanism (you supply the ID).
- **Sessions and visits are two different things.** A *visit* (Umami) is finer-grained than a *session*: it's a hash that includes a salt rotating **hourly**. The Sessions screen aggregates these into a higher-level visitor profile. GA4 has only "sessions" (default 30-min inactivity timeout).
- **No data sampling.** Umami counts every event. GA4 free tier samples reports above the cardinality thresholds; the 360 paid tier raises them.
- **No raw export by default.** GA4 (free) integrates with BigQuery for raw export. Umami stores its data in your own Postgres/MySQL — you already have the rows; query them with SQL or the Umami REST API.
- **No data-retention scheduling.** GA4 caps event-level data retention (default 2 months, max 14 months). Umami retains everything as long as your database does (replays are the one exception: 30-day cap).
- **No attribution-model selection per report.** Umami's Attribution insight offers First-Click and Last-Click only. GA4 supports data-driven, first-click, last-click, position-based, time-decay, and linear models.
- **Privacy posture.** Umami collects no PII, sets no cookies, never stores IPs. GA4 collects more by default but offers IP anonymization, Consent Mode, and Google Signals as switches.

## Feature-by-feature

### Auto pageview tracking

**Umami:** The script auto-records the first pageview on load and every SPA navigation via History API hooks. URL, title, hostname, language, referrer, screen size are captured.
**GA4 equivalent:** "Enhanced measurement" toggle in the Web data stream — fires `page_view` on history changes, also auto-tracks scrolls, outbound clicks, site search, video, and file downloads.
**Difference:** GA4's enhanced measurement bundles several auto-events (outbound, scroll depth, file download) that Umami leaves to explicit instrumentation.

### Custom events

**Umami:** Either `data-umami-event="name"` (plus `data-umami-event-{key}="value"` properties) on an HTML element, or `umami.track('name', { ... })` in JS. Limits: name ≤ 50 chars, strings ≤ 500, numbers 4-digit precision, objects ≤ 50 keys.
**GA4 equivalent:** `gtag('event', 'name', { key: 'value' })` or `dataLayer.push({ event: 'name', ... })` via GTM. GA4 distinguishes between "automatically-collected events", "recommended events" (predefined names like `purchase`, `login`), and "custom events".
**Difference:** GA4 enforces parameter cardinality and a 25-custom-dimension cap per property; Umami doesn't predefine event names but caps payload size.

### Goals

**Umami:** A Goal targets one **Viewed page** (URL) or **Triggered event**. The insight shows what percentage of total visitors hit the action in the date range.
**GA4 equivalent:** **Key events** (renamed from Conversions in 2024). You mark any event as a key event; reports compute conversion rate against sessions.
**Difference:** GA4 supports up to 30 key events per property and can compute conversion value (revenue per conversion). Umami Goals report rate only; revenue lives in the separate Revenue insight.

### Funnel

**Umami:** 2+ sequential steps (Viewed page, Triggered event, or URL wildcard ending in `*`). Configurable inter-step time window. Reports completion counts and inter-step drop-off.
**GA4 equivalent:** **Funnel exploration** in the Explore section. Supports open vs closed funnels, step-level breakdowns by dimension, elapsed-time analysis, and trended funnels (each step over time).
**Difference:** GA4's funnel exploration is more configurable (segments, breakdowns within step) but is in the Explore module rather than first-class on the dashboard.

### Journey

**Umami:** Free-form path between 3–7 steps; you can fix a start step, end step, both, or neither. Each node hover shows conversion and drop-off rates.
**GA4 equivalent:** **Path exploration** in Explore. Forward-only or backward-from-conversion path discovery.
**Difference:** Comparable in concept. GA4 paths allow node manipulation in the UI; Umami paths show top sequences for the configured anchor points.

### Retention

**Umami:** Cohort analysis by calendar month. Shows daily new visitors and what fraction returns on each subsequent day.
**GA4 equivalent:** **Retention overview** report, plus **Cohort exploration** in Explore (with configurable cohort sizing, inclusion criteria, and metric per cohort cell).
**Difference:** GA4 cohort exploration is significantly more flexible (any acquisition event, any return event, any time grain). Umami's view is fixed to "first seen in month / returning on day N".

### UTM

**Umami:** Dedicated insight that breaks views down by the five standard UTM parameters captured automatically from query strings: `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`.
**GA4 equivalent:** **Acquisition > Traffic acquisition** report and the dedicated **Campaigns** dimension set. GA4 also auto-collects URL parameters into `source`/`medium`/`campaign`/`term`/`content`/`source_platform` dimensions.
**Difference:** GA4 distinguishes "session source/medium" from "first-user source/medium" — i.e. acquisition vs visit attribution — and ties everything to channel groupings. Umami reports raw counts per parameter.

### Revenue

**Umami:** Fed by any event that includes `revenue` (number) and `currency` (ISO 4217). Aggregates per currency over the date range; unknown currencies fall back to `USD`.
**GA4 equivalent:** **Monetization > Ecommerce purchases** report, plus the `purchase`, `begin_checkout`, `add_to_cart` recommended events and the `items[]` array.
**Difference:** GA4's commerce schema is much richer — line items, coupons, shipping, tax, refunds, predictive metrics. Umami exposes one revenue number per event; richer breakdowns require custom event properties.

### Attribution

**Umami:** Pick a conversion (Viewed page or Triggered event), pick a model (**First-Click** or **Last-Click**), see referrer, paid ads (via ad-click IDs), and UTM credited by that model.
**GA4 equivalent:** **Attribution > Model comparison** and **Conversion paths**. Models: data-driven (default), cross-channel last/first/position/linear/time-decay, ads-preferred last-click, plus paid+organic vs paid-only scopes.
**Difference:** GA4 offers many more models and lets you compare them side-by-side; data-driven (ML-based) is the default. Umami currently restricts to two clean rules-based models.

### Tags

**Umami:** `data-tag="variant-x"` on the script tag stamps every subsequent event. Filter and breakdown by tag in the UI; the chief use cases are A/B testing and labeling rollouts.
**GA4 equivalent:** **Audiences** for behavioral groups, or **Content groups** for content classification. For A/B testing specifically, Google **Optimize** was the analog — but Optimize was sunset in September 2023, so GA4 now requires a third-party experimentation tool integrated via events.
**Difference:** Umami tags are a single string attached at script-load time, deliberately simple. GA4's audiences are evaluated on event/property rules and can drive remarketing.

### Sessions

**Umami:** Recent visitor activity feed; click any avatar for a per-visitor profile including all events, page sequence, properties, and (if enabled) replays. Search by Distinct ID to follow a known user across sessions.
**GA4 equivalent:** **User explorer** report (under Reports > User attributes or via Explore). Per-user event timeline.
**Difference:** Roughly equivalent feature, but GA4 user explorer requires Google Signals or a configured user-ID to be useful across devices.

### Distinct IDs

**Umami:** `umami.identify('id')` assigns an ID to the current session and links subsequent events. 50-char limit. Optional session properties via the same call.
**GA4 equivalent:** **User-ID** feature — `gtag('config', 'G-XXX', { user_id: '...' })` or `gtag('set', { user_id: '...' })`.
**Difference:** GA4 also offers Google Signals (Google-account-based cross-device stitching). Umami has no cross-device link beyond your supplied Distinct ID — but no third-party signal either, which is the privacy tradeoff.

### Replays

**Umami (v3.1+):** Native session replay via the optional `recorder.js` script. Sample rate, mask level (moderate or strict), max duration, and block selector are configurable per site. 30-day retention.
**GA4 equivalent:** None. GA4 has no native replay; teams pair it with FullStory, Hotjar, Microsoft Clarity, LogRocket, etc.

### Performance / Core Web Vitals

**Umami (v3.1+):** Set `data-performance="true"` to auto-collect LCP, INP, CLS, FCP, TTFB. Displayed at p50/p75/p95, rated against Google's thresholds, broken down by page and device/browser.
**GA4 equivalent:** Not native. Standard approach is the [web-vitals](https://github.com/GoogleChrome/web-vitals) library forwarding each metric as a custom event to GA4.
**Difference:** Umami exposes CWV as a first-class report; GA4 needs DIY instrumentation and a custom report.

### Compare

**Umami:** Side-by-side comparison of current date range vs **Previous period** or **Previous year**, with green/red percentage indicators on every metric card and an overlaid graph.
**GA4 equivalent:** Built-in date-range comparator at the top-right of every standard report; also available in Explore.

### Breakdown

**Umami:** Aggregate visitors/visits/views/bounce-rate/visit-duration across any captured field (URL, country, browser, device, tag, etc.) with stacked filters.
**GA4 equivalent:** **Free-form exploration** in Explore (drag dimensions and metrics; pivot/heatmap visualisations).

### Boards (dashboards)

**Umami:** Drag-and-drop boards combining multiple widgets/insights across one or more websites; sharable per team.
**GA4 equivalent:** **Reports > Library** (custom reports + collections) and **Looker Studio** for richer dashboards.

### Teams

**Umami:** Multi-user workspaces with roles (owner, admin, view-only); add websites or boards per team.
**GA4 equivalent:** Account/property/data-stream hierarchy with user-level permissions (Administrator, Editor, Marketer, Analyst, Viewer, plus data restrictions).

### Pixels and Links

**Umami (v3+):** Two separate UI-generated assets. A **Pixel** is a `<img>` URL recording each render (email opens, embeds, third-party pages). A **Link** is a tracked redirect URL (`/l/abc123`) recording each click before forwarding to the destination. See `pixels-and-links.md`.
**GA4 equivalent:**
- For pixels: GA4 doesn't ship an image-pixel feature, but the **Measurement Protocol** can record any event from a URL fetched by an image tag, which is the equivalent pattern.
- For tracked redirect links: GA4 has the **Campaign URL Builder** (utm-decorated URLs you paste anywhere) — but no native short-link redirect. Typically paired with Bitly, Linktree, Rebrandly, or a custom shortener.

### Shared/public dashboards

**Umami:** Generate a public Share URL per site; embeddable on external pages.
**GA4 equivalent:** No native public sharing; usually exposed through a Looker Studio report with public-link permissions.

### API access

**Umami:** Full REST API for sites, events, sessions, reports — same endpoints that power the dashboard. Official Node, PHP/Laravel, Python clients.
**GA4 equivalent:** Google Analytics Data API (and Admin API) — quota-limited, requires OAuth/service account, returns aggregated reports.

## What Umami doesn't have that GA4 does (and vice versa)

| Capability | Umami | GA4 |
| --- | --- | --- |
| Native session replay | ✓ | ✗ (third-party) |
| Native Core Web Vitals report | ✓ (v3.1+) | ✗ (DIY via web-vitals) |
| Self-hosted / own-the-data | ✓ | ✗ |
| No cookies / GDPR-without-consent-banner | ✓ | ✗ (Consent Mode required) |
| Raw event export | via your own DB / REST API | ✓ (BigQuery export) |
| ML-based attribution (data-driven) | ✗ | ✓ |
| Predictive metrics (purchase probability, churn) | ✗ | ✓ |
| Ecommerce item-level schema | partial (single revenue per event) | ✓ (rich `items[]`) |
| Cross-device identity without log-in | ✗ | ✓ (Google Signals) |
| Audience builder + remarketing export | ✗ (Tags are static) | ✓ (Ads + Floodlight) |
| Free, unsampled | ✓ | partial (sampling on large queries) |
| Multiple attribution models | First-Click, Last-Click | data-driven + 5 rules-based |
| Built-in funnel/path/cohort exploration | ✓ (simpler) | ✓ (more configurable, in Explore) |
| Real-user CWV in dashboard | ✓ | ✗ |
| Pixel for email/embed tracking | ✓ (UI-generated image URL) | ✗ (DIY via Measurement Protocol) |
| Tracked short-link redirects | ✓ (UI-generated `/l/...`) | ✗ (third-party shortener) |
