# TABLE OF MILLIONAIRES · website v2 (GitHub Pages)

Total weight ≈ 0.95 MB.
- First screen loads ≈ 150 KB: the poster image first, then the video after the page has loaded.
- If the phone is in data-saving mode, the video is skipped.

## 1. Before publishing: config at the top of the `<script>` in index.html
```js
const WA_NUMBER = "213542121829";
const DEPOSIT_DA = null;      // deposit, e.g. 5000
const BIG_HEIGHT_CM = null;   // height of the big size
const META_PIXEL_ID / TIKTOK_PIXEL_ID   // already set (Meta 1376750254272877, TikTok CV3LFNRC77UFV56GDU30)
const REAL_ORDERS = [];       // real orders only: { name: "أمينة", wilaya: "باتنة", size: "متوسطة" }
```
- The pop-up at the top shows the real customer photos.
- Once REAL_ORDERS is filled, it shows "the name from the wilaya ordered…".

## 2. GitHub Pages
1. github.com → New repository → `table-of-millionaires` → Public → Create.
2. "uploading an existing file" → drag `index.html` + the `assets` folder → Commit.
3. Settings → Pages → Branch: main / (root) → Save.
4. Link: https://USERNAME.github.io/table-of-millionaires/

## 3. Ad links
Add `?utm_source=meta&utm_campaign=NAME` to the link. The source shows in every WhatsApp order.

## Tracking (Meta + TikTok)

Both pixels are installed in `<head>`.

| Moment | Meta | TikTok |
|---|---|---|
| Page opened | PageView | Pageview |
| Sizes/prices seen | ViewContent | ViewContent |
| Size picked | AddToCart | AddToCart |
| First touch on the form | InitiateCheckout | InitiateCheckout |
| Step 3 reached | AddPaymentInfo | AddPaymentInfo |
| Order sent to WhatsApp | **Lead** + Contact | **SubmitForm** + Contact |
| WhatsApp link in footer | Contact | ClickButton |

- **Values sent with each event:** the price (value, DZD) and content_id (TOM-60x30 / TOM-80x40 / TOM-100x50).
- **Shared event_id:** each event has one event_id, used by both pixels (ready for CAPI deduplication).
- **Advanced matching:** before the Lead, the phone (+213…), name and wilaya are passed to both pixels, and both hash them in the browser.
- **Custom Meta events:**
  - Lead_A / Lead_B / Lead_C: hot leads → build an audience from Lead_A.
  - Engaged30s.
  - View_gallery / View_order.
  - CheckoutStep2.
- **Ad optimization:**
  - Meta: Leads → event "Lead".
  - TikTok: Lead generation / Website conversions → event "SubmitForm".
