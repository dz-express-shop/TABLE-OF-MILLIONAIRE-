# TABLE OF MILLIONAIRES · website v2 (GitHub Pages)

Total weight ≈ 0.95 MB.
- First screen loads ≈ 150 KB: the poster image first, then the video after the page has loaded.
- If the phone is in data-saving mode, the video is skipped.

## 1. Before publishing: config at the top of the `<script>` in index.html
```js
const WA_NUMBER = "213542121829";
const DEPOSIT_DA = null;      // deposit, e.g. 5000
const BIG_HEIGHT_CM = null;   // height of the big size
const META_PIXEL_ID = "";     // Pixel ID → InitiateCheckout + Lead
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
