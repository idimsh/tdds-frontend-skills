# Event taxonomy for Umami web projects

## Naming rules

- Use lower_snake_case for event names.
- Keep names under 50 characters.
- Use stable action nouns: `*_view`, `*_click`, `*_submit`, `*_start`, `*_complete`, `purchase`.
- Put context in properties instead of creating many event-name variants.
- Do not include user-specific values in event names.

## Standard events

| Event | Trigger | Recommended properties | Goal/funnel use |
|---|---|---|---|
| `cta_click` | Any major CTA click | `cta_id`, `cta_text`, `placement`, `page_type`, `destination`, `variant` | Goal or funnel step |
| `affiliate_click` | Click to merchant/partner | `affiliate`, `merchant`, `placement`, `destination_domain`, `product_id`, `campaign` | Goal, attribution conversion, outbound monetization |
| `outbound_click` | Non-affiliate outbound link | `destination_domain`, `placement`, `link_text`, `url_category` | UX/content analysis |
| `promo_view` | Promotion/banner enters viewport | `promo_id`, `creative_id`, `placement`, `campaign`, `variant` | CTR numerator denominator with `promo_click` |
| `promo_click` | Promotion clicked | `promo_id`, `creative_id`, `placement`, `campaign`, `destination` | Goal/funnel step |
| `lead_submit` | Lead/contact/demo form submitted | `form_id`, `plan`, `page_type`, `source_component` | Conversion goal |
| `signup_start` | Signup initiated | `method`, `plan`, `placement` | Funnel step |
| `signup_complete` | Signup successful | `method`, `plan` | Conversion goal |
| `checkout_start` | Checkout begins | `plan`, `item_count`, `currency`, `coupon` | Funnel step |
| `purchase` | Purchase confirmed | `revenue`, `currency`, `item_count`, `coupon`, `order_id_hash` | Revenue, goal, attribution conversion |
| `search` | Site search performed | `search_term_category`, `results_count` | UX/content analysis |
| `download` | File download | `file_id`, `file_type`, `placement` | Content goal |
| `video_play` | Video starts | `video_id`, `placement`, `percent_start` | Engagement |

## Property conventions

- IDs: use stable internal identifiers such as `cta_id`, `promo_id`, `product_id`, `form_id`.
- Text: keep strings short; avoid long button labels if `cta_id` is enough.
- Money: use `revenue` number and `currency` string.
- Destinations: store `destination` for internal paths and `destination_domain` for external domains.
- Variants: use `variant` or Umami `data-tag` for A/B testing; use both only when necessary.

## PII and sensitive-data rules

Never send:

- Raw email, name, phone, address, IP, auth tokens, invite codes, reset tokens.
- Full URL query strings when they may contain secrets or personal data.
- Free-form form content or chat/message text.
- Full order IDs if they are lookup keys; hash or truncate them.

## Examples

### CTA

```ts
track('cta_click', {
  cta_id: 'pricing-pro-trial',
  cta_text: 'Start trial',
  placement: 'pricing_card',
  page_type: 'pricing',
  destination: '/signup?plan=pro',
  variant: 'control'
});
```

### Affiliate

```ts
track('affiliate_click', {
  affiliate: 'partner_program',
  merchant: 'merchant_name',
  destination_domain: 'merchant.example',
  placement: 'top_pick_card',
  product_id: 'sku_123',
  campaign: 'holiday_guide'
});
```

### Promotion exposure with once-only guard

```ts
const seenPromos = new Set<string>();

function trackPromoView(promo_id: string, data: Record<string, unknown>) {
  if (seenPromos.has(promo_id)) return;
  seenPromos.add(promo_id);
  track('promo_view', { promo_id, ...data });
}
```

### Revenue

```ts
track('purchase', {
  revenue: 149.99,
  currency: 'EUR',
  item_count: 1,
  plan: 'annual_pro',
  coupon: 'LAUNCH20'
});
```
