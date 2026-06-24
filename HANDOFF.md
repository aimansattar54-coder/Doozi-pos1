# Doozi POS — Handoff

## 1. GOAL
Build **Doozi POS**, a polished, enterprise-grade point-of-sale + business-management web app for a Maldives retail store (currency **MVR**, **GST** tax). Primarily a **static front-end** (HTML/CSS/JS, no framework) that runs fully offline on `localStorage`/IndexedDB, **plus an OPTIONAL local backup server** for real disk-backed backup/restore + auto-sync (see §8). Must look/feel like a real ~$60k product. Current focus: hardening it to enterprise quality (bug-free, persistent, secure, full reporting).

## 2. CURRENT STATE (working now)
Single-page app: `index.html` + `js/app.js` (~4,500 lines) + `js/data.js` (in-memory `DB`) + `css/style.css`. Served statically.

**Working features:**
- **Auth/login** (teal page) — demo users: `admin@doozipos.com` / `admin123` (Owner), `manager@doozipos.com` / `manager123`, `cashier@doozipos.com` / `cashier123`.
- **Dashboard** — teal-fade top band, "This Month" Income/Expense/Net cards, **owner ad box** (Promotions), Today's Split pie, summary stats, low-stock, recent transactions.
- **POS** — sticky "New Order" box, product list (letter badges, no emojis), customer select, discount, checkout → payment (cash/bank).
- **Inventory** — product table, restock/edit, **Stock Movements audit log** (date/type/qty/balance/user) + CSV.
- **Reports** — tabs Sales / Items / Tax / Inventory / Day-End / P&L with a **custom Year / Month / Day filter** and **CSV export**; compact daily breakdown.
- **Sales, Invoices, Customers, Costing, Quotations, Returns/Refunds, Expenses, Supplier Invoices, Settings.**
- **Invoice/receipt** — elegant cream document (Playfair serif, circular logo, "Total Due").
- **Persistence** — all business data in `localStorage` key `doozi_db`; **ads in IndexedDB** (`dooziAds`, stores file blobs, any size).
- **Footer** — floating teal-gradient **oval/pill** with a raised **yellow `+`** button (opens New Order modal). Nav: Home · POS · `+` · Inventory · More.

**Theme:** teal `#0D6B5E` primary + logo-yellow `#FFE66D` accent. Buttons/active pills are yellow w/ dark text; dropdowns, footer, and login stay teal.

## 3. KEY DECISIONS (do not redo)
- **IDs are strings** (`P001`, `TXN-1011`, `C001`…). Never `parseInt` an ID; always quote them in inline `onclick` (`fn('${x.id}')`).
- **Variants:** variant ids are strings like `P011-V1` (or `P011-V<base36>` for ones added via the editor). A cart line's `id` may be a **product id OR a variant id** — always resolve through `DB.sellable(id)` / `DB.applyStockDelta(id,…)`, never assume `it.id` is a product. Parent `stock` is **derived** from variants (don't write it directly for variant products; `syncParentStock` mirrors it).
- **Money:** `DB.money()` rounds to cents; **refunds are excluded from revenue everywhere**. `DB.addTransaction` is the single source of truth for stock decrement + CRM; `DB.reverseTransaction` handles refunds (guarded against double-refund).
- `DB.normalize()` runs on load: backfills schema + **resyncs all ID counters** from data (no collisions).
- **THEME IS TEAL — never change colors unless explicitly told.** "Change the design" = layout/structure, *not* palette. (Recoloring to purple once made the user upset.) Keep **footer** and **login page** teal regardless.
- **Products use a letter-badge `emoji`** (first letter of name), not real emojis — user asked to remove all product emojis.
- **Persistence:** `DB.save()` is hooked into `navigate()`; ads use IndexedDB (not localStorage) so any video size persists.
- **`.mov` videos** are relabeled to `video/mp4` so Chrome plays them.
- Dropdowns deliberately use the **login teal** color.

## 4. FILES TOUCHED (all under `C:\Users\aiman\Desktop\claude\POS X\`)
- `index.html` — login (title "Login", logo shadow), topbar, **bottom-nav oval**, modal shell, More drawer, font imports (Inter + Playfair Display).
- `js/app.js` — all rendering + business logic: dashboard, POS, reports, ads (IndexedDB), invoice/receipt template, persistence hook, `cleanText` sanitization, `canManage` RBAC, CSV exporters, stock-move logging.
- `js/data.js` — in-memory `DB`, seed data, helpers (`money`, `normalize`, `save`/`load`, `logStock`, `addTransaction`/`reverseTransaction`), persistence.
- `css/style.css` — design tokens + all components (footer, `.doc-*` invoice template, report bars, etc.).
- `HANDOFF.md` — this file.
- `.claude/launch.json` — dev-server config (`npx serve -p 3400 .`).

## 5. NEXT STEPS (Phase 3 remaining, in order)
1. **Inventory depth — ✅ ALL DONE (verified in browser).**
   - **Weighted-avg cost:** restock modal takes a per-unit cost; `doRestock` blends it via `weightedAvgCost(oldStock,oldCost,addQty,addCost)` (moving-average). Live preview; stock-move reason records the unit cost. For variant products the modal has a **variant dropdown** and the average is computed per-variant.
   - **Reorder report:** new **Reorder** tab in Reports (`reorderTab`, registered in `tabs` + the tab-nav array). Reorder point = `minStock`; suggests topping up to ~3× that level; KPIs + CSV via `App._reportExport`/`exportReportCSV`. Not time-based. Uses `DB.productStock`/avg cost so variant products are correct.
   - **Product variants (size/color/SKU):** per-variant price/cost/stock/SKU. A product MAY carry `variants:[{id,name,sku,price,cost,stock}]`; when present, **parent `stock` is the derived SUM** of variants and each variant is the sellable unit. Seeded on **P011 (T-Shirt: S/M/L/XL)** and **P012 (Denim: W30/32/34)**.
     - **Data model / helpers (`js/data.js`):** `hasVariants`, `getVariant(id)`, `sellable(id)` (resolves a product OR variant id to a uniform cart view; `needsVariant:true` flags a parent that must be picked), `productStock`, `stockValue`, `retailValue`, `variantMinPrice`, `syncParentStock`, `applyStockDelta(id,delta,type,reason)` (variant-or-product; logs + keeps parent synced). `logStock` resolves variant names/balances. `addTransaction`/`reverseTransaction` now route stock through `applyStockDelta` (cart `it.id` may be a variant id). `normalize()` backfills variant schema + derives parent stock.
     - **POS / cart:** a variant is just a "sellable id" the existing cart logic already handles (cart line `id` = variant id, plus `productId`/`variantName`). `addToCart`/`changeQty` use `DB.sellable`. Tapping a variant-parent **toggles an inline picker** (`variantPickerHTML`, state in `App._expandVar` for POS + product-picker, `App._noExpand` for the quick-order modal) — **no nested modals**.
     - **Inventory:** rows show "N variants" + per-variant stock; totals use `stockValue`/`retailValue`/`productStock`. **Edit-product modal has a full variant manager** (`renderEditProductBody`, `addEditVariant`, `removeEditVariant`, `syncEditVariantInputs`; transient `App._editVariants`, discarded on Cancel). Restock modal is variant-aware (`restockTargetId`, `onRestockVariantChange`).
   - **KNOWN GAP:** the **Add-New-Product** modal still creates a *simple* product (no variant fields at creation) — variants are added afterward via **Edit**. Fine for now; add a variant section to `saveNewProduct`/its modal if desired.
2. **Sales/marketing — ✅ ALL DONE (verified in browser).**
   - **Promo codes:** managed `DB.promoCodes:[{code,type:'percent'|'fixed',value,minSpend,expiry,usageLimit,used,active}]` (seeded SAVE10, FLAT5, WELCOME15). `DB.validatePromo(code,subtotal)` enforces active/expiry/min-spend/usage-limit and returns the exact discount; `DB.findPromo`/`addPromo`/`deletePromo`. POS `applyCoupon` validates against the list and sets `App.promoCode`+`App.discountLabel`; `confirmPayment` records `promoCode` on the txn and `addTransaction` increments `promo.used`.
   - **Pricing tiers:** `DB.pricingTiers:[{id,name,discountPct}]` (Standard/Silver/Gold/Wholesale). A customer carries `tier` (id); `DB.tierPct(custId)`. Selecting a tiered customer in POS auto-applies the tier % via `applyTierDiscount()` (`selectPosCustomer`); **an explicit promo overrides the tier**. Tier assignable from the customer profile (`setCustomerTier`) and the add-customer form.
   - **Discount UX:** single discount slot (`App.discount`/`discountType`) with a visible `App.discountLabel` + a ✕ (`clearDiscount`) in the POS cart summary. Promo applied = fixed amount of the exact validated value.
   - **Marketing page:** new route `marketing` (`renderMarketing`, RBAC-gated via `canManage`), linked in the **More drawer**. Manages promo codes (create/pause/delete via `openPromoModal`/`savePromo`/`togglePromo`/`deletePromoCode`) and tiers (`openTierModal`/`saveTier`/`deleteTier`). `_persistKeys` now includes `promoCodes`+`pricingTiers`.
   - **KPI charts (dashboard):** surfaced the previously-dead `barChart` as a **Sales Trend** card (6-month bars, current month highlighted) + a new **Top Products** horizontal-bar card (this month, by revenue; variant-aware names).
3. **Dead-code cleanup — ✅ DONE.** Removed both `_oldOpenQuickOrder_unused` and the earlier (shadowed) `openAddProductModal`/`saveNewProduct` (the `np_*` copies) + `openAddExpenseModal`/`saveExpense` (the `exp_*` copies). ~177 lines gone; only the active `ap*`/`expDesc…` versions remain. Verified app still runs with no console errors. **No more duplicate function definitions exist.**
4. **Validation + accessibility — ✅ DONE.**
   - **Validation helpers (`js/app.js` near `cleanText`):** `isValidEmail`, `isValidPhone`, `posNum`. Applied to `saveNewCustomer` (rejects malformed email/phone) and `sendInvoiceEmail`. Other key forms (product, promo, expense) already validate.
   - **Modal a11y (centralized in `openModal`/`closeModal`):** `#modal` is `role="dialog" aria-modal="true" aria-labelledby="modalTitle"`, toggles `aria-hidden`. On open: remembers the trigger, moves focus to the first body field (falls back to primary action); on close: restores focus. **Escape closes** any open modal and **Tab is focus-trapped** within it (global `keydown` handler).
   - **Live-region toasts:** `#toastContainer` is `role="status" aria-live="polite"` so messages are announced.
   - **Icon-button labels + keyboard:** cart qty −/＋ and remove are `role="button" tabindex="0"` with `aria-label` + Enter/Space handlers; POS add buttons, inventory edit button, and the topbar avatar menu got `aria-label`s (avatar also keyboard-operable). Decorative SVGs marked `aria-hidden`. `navigate()` sets `aria-current="page"` on the active nav item.
   - **Deliberately skipped:** resizing controls for "44px touch targets" / recoloring for contrast — the teal/yellow theme already has good contrast (dark text on yellow) and **the design is protected** (§3); semantics/keyboard were the real gaps. Revisit only if a contrast audit flags something specific.
5. **Server backup — ✅ DONE (local server). Other backend items still flagged.**
   - **Server backup + auto-sync IMPLEMENTED** — see §8 for the full architecture. The app now has a real place to back up to (disk), with auto-sync, restore, and a backup-history UI in Settings → **Backup & Sync**.
   - **Still backend-dependent / NOT done (require hosting + accounts, surfaced in the Settings "About cloud features" note):** real multi-user auth, cross-device sync over the internet, tamper-proof audit trail. (This machine has **no Node.js**; only a local PowerShell server is feasible here.)

## 6. GOTCHAS
- `js/app.js` is large (~5,000 lines) — **too large to Read whole**; use `offset`/`limit` or grep.
- **Duplicate functions removed (Step 3 done).** Add-product uses `ap*` field IDs (`openAddProductModal`/`saveNewProduct`); add-expense uses `expDesc/expCat/expAmt/expDate`. No shadowed copies remain.
- Browser caches JS — after edits, run `location.reload(true)` before testing.
- **Login animation** redirects to dashboard after `doLogin()`; if you call `navigate()` right away it may be overridden — call it again after.
- `DB.save()` runs **inside `navigate()`**, so data persists only after a re-render; a mutation that doesn't navigate won't persist until the next one.
- `localStorage` ~5 MB cap — big logos (data URLs) + many transactions can approach it; **that's why ads use IndexedDB**. Don't move ad blobs back to localStorage.
- IndexedDB ad blobs: object URLs are session-only; `adsInit()` recreates them from stored blobs on load. The transient `live` field is stripped before saving — keep it that way.
- App does a **full `innerHTML` rebuild on every navigate** (no virtual DOM) — fine at demo scale.
- To **reset demo data**: clear `localStorage` (`doozi_db`, `doozi_ads`) and IndexedDB `dooziAds`.

## 7. HOW TO VERIFY
```bash
cd "C:\Users\aiman\Desktop\claude\POS X"
npx serve -p 3400 .
# open http://localhost:3400  (or use the Claude preview server)
```
Then:
1. Log in as `admin@doozipos.com` / `admin123`.
2. **POS** → add a product → checkout. Confirm **Inventory** stock dropped **and** a row appears in **Stock Movements** (e.g. "Sale −N, balance …, by Admin User").
3. **Reload the page** → confirm the sale/data is still there (persistence).
4. **Reports** → pick a Year/Month/Day in the dropdowns → numbers filter; click **Download** → CSV downloads.
5. **Invoices** → open one → cream "INVOICE / Total Due" template renders.
6. **Promotions → Manage** → upload an image/video → it shows in the ad box and survives reload.
7. Browser **console should have no errors**. RBAC check: a Cashier visiting Settings sees a "restricted" message.

## 8. CLOUD BACKUP SERVER (optional, local)
**Goal:** give the app a real place to back up to + auto-sync, without a hosted account. Works on this Node-less Windows machine via a PowerShell server; a Node version is also included for portability.

**Files**
- `server.js` — **Node** server: serves the app *and* the API on one port (same-origin, no CORS). Use this if Node is available (it isn't on this machine).
- `backup-server.ps1` — **PowerShell** server (HttpListener on `http://localhost:3590/`), zero dependencies. This is what runs here. CORS-enabled so the statically-served app (port 3400) can call it.
- `js/cloud.js` — client sync. **Auto-detects** the backend: tries same-origin `/api/health` first (Node case), then `http://localhost:3590` (PowerShell case); remembers the winner in `Cloud._base`. Degrades silently to local-only when neither is up.

**API:** `GET /api/health`, `GET /api/latest` (204 if empty), `GET /api/backups`, `POST /api/backup`. Backups are JSON files under `./backups/` — `latest.json` (live copy) + throttled `snap-<ts>.json` history (≥5 min apart, newest 50 kept).

**Sync model (auto-sync, last-write-wins):** `DB._meta.updatedAt` is the clock. `DB.save()` bumps it and calls `Cloud.schedulePush()` (debounced 1.5 s). On load, `Cloud.init()` resolves the base, then `pull()`s: applies the server copy only if `remoteAt > localAt`, else pushes local up.
- **Critical ordering fix:** `DB._loadedUpdatedAt` (captured at the bottom of `data.js` right after load) is the comparison baseline — NOT the live `_meta.updatedAt`, which startup saves bump. Auto-pushes are **gated by `Cloud._ready`** until the first pull finishes, so a fresh seed can't clobber a populated server. `_loadedUpdatedAt` is re-synced after every successful push/pull.

**To run the backup server (PowerShell):**
```powershell
cd "C:\Users\aiman\Desktop\claude\POS X"
powershell -ExecutionPolicy Bypass -File backup-server.ps1
# leave it open; Settings → Backup & Sync should show "Synced"
```
**Settings → Backup & Sync:** status badge, auto-sync on/off (`doozi_cloud_off` flag), Back up now / Sync from cloud / Refresh history, backup-history list, and the "About cloud features" note (multi-user/internet-sync/audit still need hosting).

**Gotchas:** the Claude **preview** runner serves static files via its own `serve.ps1` (it does NOT run `server.js`; `node` isn't installed) — so in preview the app is on :3400 and the PowerShell API is the reachable backend on :3590. Don't point `launch.json` at `node`. To fully reset: stop the server, delete `backups/*.json`, clear `localStorage`, reload (the client re-seeds the empty server via the 204 path).

## 9. THEME: teal ↔ yellow swap — FULLY REVERTED ✅
A teal↔yellow swap was applied and then **fully reverted at the user's request**. **The theme is back to ORIGINAL: teal is the primary/dominant color, yellow is the accent.** `--primary #0D6B5E`, `--accent #F5C842`, teal gradients/band/footer/login-card, yellow FAB, teal-bright big numbers, etc. — exactly as before. No swap-target hexes remain (`#C8910A`/`#FFD42E`/`#FFE680`/`#0E7C6C`/`#0A5347`/etc. all gone; verified by grep). **Don't re-introduce the swap unless explicitly told.** See [[doozi-pos-conventions]] memory — "theme is teal" stands again.

## 10. PRE-ORDERS + PICKUP/DELIVERY (new)
- **Pickup/Delivery (every sale + pre-order):** `App.orderType` (`'pickup'|'delivery'`) + `App.deliveryLocation`/`deliveryContact`. Shared UI `orderTypeFieldsHTML(refreshExpr)` + `validateOrderType()` + `resetOrderType()`. Shown in the **payment modal** (`renderPaymentBody`) and the **pre-order modal**; `confirmPayment` validates (delivery requires location + valid phone) and saves `orderType/deliveryLocation/deliveryContact` on the txn. Display: `orderTypeBadge(t)` in list rows (`txnCard`); order type in the receipt meta; and a **dedicated full-width "DELIVERY ADDRESS" block** in the document (`buildDocHTML` takes `cfg.delivery`; only renders for delivery orders) so long addresses aren't crammed into the meta column. `normalize()` defaults legacy txns to `pickup`.
- **Pre-Orders:** `DB.preOrders` + `nextPreId` (persisted; in `_persistKeys` + `snapshot` counters). `DB.addPreOrder` (status `pending`), `getPreOrder`, `setPreOrderStatus`, **`fulfillPreOrder`** (→ creates a real sale via `addTransaction`, decrements stock, marks `fulfilled`, links `fulfilledTxnId`). UI: route `preorders` (`renderPreOrders`), **More-drawer** "Pre Orders" entry, status filter tabs + KPIs, `viewPreOrder` detail, status actions (`setPreStatus`, `fulfillPreOrder`). Creation modal `openPreOrderModal` mirrors the order form (customer select, item picker w/ variant support via `App.preCart`/`_poAdd`/`_poQty`, order type) — pre-orders do **not** touch stock until fulfilled. Statuses: pending → confirmed → fulfilled, or cancelled.

## 11. DELIVERY & ORDER MANAGEMENT UPGRADE (new)
Major delivery/order workflow on top of the §10 pickup/delivery plumbing. Six parts:
- **Data model (`js/data.js`):** delivery txns carry `deliveryStatus` (`pending`|`delivered`; `null` for pickup), `deliveredAt` (ISO), `scheduledDate` (defaults to order date), `postponedFrom`, `postponeLog:[{from,to,at}]`. Defaults set in **both** `addTransaction` and `normalize()`. New DB methods stand in for the brief's REST endpoints (offline app): `markDelivered`/`unmarkDelivered` (PATCH /deliver), `postponeDelivery` (PATCH /postpone; +1 day via noon-UTC, logs carry-over), `orderDate(t)`, `queryOrders({date,type,status})` (GET /orders?…; Mon–Sun week), `pendingDeliveriesOn(dateStr)`, `_findTxn`. Seed TXN-1014 pending / TXN-1015 delivered. No new `_persistKeys` (fields live on txns).
- **Part 1 — Rider message (`js/app.js`):** delivery sale → `confirmPayment` opens `openDeliveryMessageModal` (skippable). `buildDeliveryMessage` prefills; `sendDeliveryWhatsApp`/`sendDeliverySMS`/`copyDeliveryMessage`+`fallbackCopyText`. Icons `iconWhatsApp`/`iconCopy`.
- **Parts 2+3 — Txn list+detail:** `deliveryStatusBadge` in `txnCard`; `viewTransaction` prepends `deliveryManagePanelHTML` with Mark-as-Delivered toggle (`setDeliveryStatus`) + `postponeOrder`; `refreshOrderViews` re-renders live; `formatDateTime`.
- **Part 4 — Orders hub:** route `orders`→`renderOrders` (+More-drawer entry). `orderCardHTML` large cards, quick Mark/Postpone. Combinable filters `App.orderDateFilter`(today/week/all, default today)/`orderTypeFilter`/`orderStatusFilter`. CSS `.order-grid`/`.order-card`/`.reminder-banner`.
- **Part 5 — Reminder + postpone:** `deliveryReminderBannerHTML` on dashboard → `goToPendingDeliveries`.
- **GOTCHA:** "today" = `new Date().toISOString().split(T)[0]` (UTC) to match `addTransaction` row dates. Verified in browser, no console errors.

## 12. SHARE-AS-IMAGE + FOOTER ORDERS + MERGED ORDERS SCREEN (new)
Brief was written for React Native (expo-sharing/print/view-shot); this app is **vanilla web, no Node/npm**, so each part was adapted to the web stack.
- **Part 1 — Share invoice/receipt as a file (`js/app.js`):** real share now sends an **image of the document**, not text. `buildReceiptCfg(t)`/`buildInvoiceCfg(inv)` extracted so the on-screen `buildDocHTML` and the new `renderDocCanvas(cfg)` share one config. `renderDocCanvas` **hand-paints** the cream/Playfair invoice onto a 2× `<canvas>` (emblem, billed-to/meta, delivery block, item table, totals, thanks, footer) and crops to content height — done manually because DOM→canvas via SVG `foreignObject` **taints the canvas** (export blocked; verified empirically) and no `html2canvas` can be installed offline. `shareDocImage(cfg,filename,title,text)` → `canvas.toBlob` → `File` → **Web Share API** (`navigator.canShare({files})` + `navigator.share`); **fallback** = PNG download + info toast; errors → "try Print" toast (AbortError/NotAllowedError = user-cancelled, silent). Wired: receipt `shareTransaction` (repurposed, button unchanged) + new **Share** button on the invoice modal footer (`shareInvoiceDoc`). PNGs export clean (no taint).
- **Part 2 — Footer Inventory→Orders (`index.html`):** bottom-nav "Inventory" tab replaced by **Orders** (truck icon, `data-page="orders"`, resets `App.ordersTab='orders'`). Inventory wasn't elsewhere, so it was **added to the More drawer** (the old More-drawer "Orders" entry became "Inventory"). Inventory route unchanged.
- **Part 3 — Merged Orders + Pre-Orders (`js/app.js`):** `renderOrders` now renders a **segmented `[Orders][Pre Orders]` control** (`.seg-control`/`.seg-btn` CSS) over `App.ordersTab` (default `orders`). Body split into `ordersTabBody()` (KPIs + when/type/status filters + `orderCardHTML`) and `preOrdersTabBody()` (KPIs + status filters + new `preOrderCardHTML` — **large card** with "Pre Order — <status>" badge). `setOrdersTab(tab)` re-renders without resetting filters; the `preorders` route + all pre-order flows (`setPreStatus`/`fulfillPreOrder`/`savePreOrder`) now set `ordersTab='preorders'` and `navigate('orders')`. Old `renderPreOrders` deleted (kept `PRE_STATUS`/`preStatusBadge`/`viewPreOrder`). Shared card icons hoisted to `_ocPin`/`_ocPhone`/`_ocBag` + `_itemsSummary`.
- **Verified in browser:** invoice & delivery-receipt render to faithful PNGs; footer shows Orders; segmented toggle switches bodies; pre-order large card + status filters; Inventory still reachable; no console errors.
