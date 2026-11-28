# خريطة المشروع

## الريبو `mostafagaddafi-ctrl/zell-store` (pnpm monorepo)

> **تعديل 2026-11-28:** الريبو الشغّال دلوقتي هو `itsmrfinish-dot/zell-store` (**PUBLIC**)، main `348121d0`، heroku-admin `2001417e` — شوف `11-NOV-2026.md` §٢. الخريطة اللي تحت دي لسه صح لكود التطبيق (الكود ماتغيّرش في النقل — اللي اتغيّر مالك الريبو وCI والهدف بتاع النشر).
- `apps/storefront` — Next.js 15 (App Router) — المتجر. مشروع Vercel اسمه **zell-store**.
- `apps/admin` — Next.js 15 — لوحة التحكم (Supabase Auth). مشروع Vercel اسمه **admin**.
- `packages/core` — منطق مشترك صافي: `types.ts` (الأنواع + helpers) · `pricing.ts` (الحساب) · `validation.ts` ·
  `installation.ts` (إعداد الفني وحساب أجره — 0018) · `addons.ts` (أدوات التركيب + رابطها) ·
  `coupons.ts` (0019: `normalizeCouponCode` · `couponDiscountPiastres` · `parseCouponPreview` — مطابق لحساب الداتابيز بالحرف).
- `backend/db/migrations/` — كل الـ migrations (حالة التطبيق على Production في `08-HANDOFF-NOW.md` بس؛ «لحد 0020» كان قديم).
- `backend/` و`frontend/` التانيين = نسخة Retool قديمة، مرجع تاريخي بس.
- `docs/` — ARCHITECTURE · DEVELOPMENT · OPERATIONS · COLLECTIONS · …
- `vercel.json` — `git.deploymentEnabled` قافل النشر على فروع `feat/** fix/** docs/** db/** design/** chore/**`.

## TypeScript (strict جدًا)
`noUncheckedIndexedAccess` · `exactOptionalPropertyTypes` (في المتجر) · `noUnusedLocals/Parameters`
→ أي import أو دالة مش مستخدمة = build فاشل. `arr[i]` نوعه `T | undefined`.

## المتجر — الصفحات
`/` · `/products` · `/collections` · `/collection/[slug]` · `/product/[productId]` · `/cart` · `/checkout` · `/installation-tools` ·
`/order/[orderNumber]` (إيصال بكوكي HttpOnly) · `/track` («تتبّع طلبك» — TRACK-ORDER) · `/api/orders` · `/api/coupons/preview` (0019) · `/api/revalidate` · `/api/health`.
- البيانات: `lib/data/queries.ts` (REST بـ service role، كاش بتاج) → `lib/data/mappers.ts` → أنواع core.
- **الإعدادات العامة** محصورة في `PUBLIC_SETTING_KEYS` في mappers — أي مفتاح جديد لازم يتضاف هناك.
- السلة في localStorage (`lib/cart.tsx`, مفتاح `zell-cart-v2`) + نية التركيب في مفتاح لوحده `zell-install-mode-v1`
  (`'unset' | 'self' | 'installer'` من #84 — `unset` = لسه مااختارش، فكارت «هتركّبه إزاي؟» بيظهر والتأكيد مقفول لحد ما يختار).
  النية مش جوه الطلب لحد Checkout.
- مسودات التاب (`lib/drafts.ts`, sessionStorage): `zell-checkout-draft-v1` (بيانات التوصيل + **الكود المطبّق بس** من 0019) ·
  `zell-size-draft-v1:<id>` (المقاس). مفيش أي سر أو مبلغ بيتحفظ فيها.
- الطلب: `CheckoutForm` → `/api/orders` (تحقق شكل + `canonical.ts` + هاش + idempotency) → `zell_create_order`.
  من 0018: المنطقة `area` والفني `installation: true` حقول صريحة (`p_area` · `p_installation`) — مش جوه العنوان ولا الملاحظات.
  من 0019: `couponCode` (الكود بس) → `p_coupon_code` لو موجود. حراس الطلب في `lib/orders/requestGuards.ts`،
  ونتيجة الدالة ورد الواجهة في `lib/orders/result.ts`، والمعاينة في `lib/orders/couponPreview.ts`.
  واجهة الكوبون: `components/store/CouponBox.tsx` + `lib/useCheckoutCoupon.ts` + `lib/orders/couponCheckout.ts` (الحالة والقفل).
- تيليجرام بعد الطلب: `lib/orders/notify.ts`.
- اللوحة بعد أي حفظ بتنادي `/api/revalidate` (`REVALIDATE_SECRET`) فالمتجر بيتحدّث على طول.

## اللوحة — الصفحات
الرئيسية · الطلبات · المنتجات (+ `/products/new`, `?kind=piece` للقطعة) · الأقسام · المحتوى · هوية المتجر ·
الشحن · فني التركيب · **أكواد الخصم** (المالك بس — 0019) · الإعدادات (حالة النظام). كل Server Action في `lib/actions.ts` بتبدأ بـ
`requireAdminAction()` ثم `guardMutations()` ثم التحقق ثم الكتابة ثم `refreshAfter` (إعادة تحميل المتجر).
أكواد الخصم في `lib/couponActions.ts`: `requireAdminAction()` ثم **`ownerGate(identity.role)`** ثم `guardMutations()` —
الـadmin بياخد FORBIDDEN حتى لو نادى الـaction مباشرة. التحقق الخالص في `lib/coupons/form.ts`، والكتابة في `lib/mutations/coupons.ts`.

## الداتابيز (Supabase Postgres)

> **تعديل 2026-11-28:** Production هو المشروع ref `rzonftjmcnfmvjvekonu` (eu-central-1) — من غير تنضيف ومن غير الإصلاحات؛ قراية/مقارنة بس. البيت الجديد هو المشروع `vycibpaltrlurusnfttd` (فرانكفورت، حساب الشركة) — شوف `11-NOV-2026.md` §٤. النسخة القديمة `ehaczxnfelphlfwnpeus` بقت backup بس.
**جداول أساسية:** `products` · `product_images` · `product_widths` (0015) · `product_addons` (0016) ·
`collections` · `product_collections` · `site_images` · `settings` (key/value jsonb) · `orders` · `order_items` · `storage_orphans` ·
`coupons` (0019 — RLS من غير policies، service_role بس: select/insert/update، مفيش delete).

**(اتشالت في 0023، 2026-11-03) جداول المخزون (0020):** `inventory_locations` (MAIN) · `suppliers` · `purchase_docs` · `purchase_doc_lines` · `purchase_doc_charges` ·
`opening_stock_docs` · `opening_stock_lines` · `stock_lots` · `inventory_commands` · `inventory_audit_log` — RLS + policy واحدة للدور
`zell_inventory_definer` بس، و`service_role` مالوش أي صلاحية عليها (القراءة والكتابة من الـRPCs). مفيش DELETE/TRUNCATE (triggers).
الفلوس `bigint` بالقرش. المسودة `draft_payload` jsonb بيبقى NULL بعد الترحيل (الصفوف هي مصدر الحقيقة). كل رول = lot، وكل دفعة قطع = lot.

**أعمدة مهمة في products:** `price_per_meter_piastres` (للقطعة = سعر القطعة) · `width_cm` (العرض الأساسي) ·
`lock_width` · `min_length_cm/step_cm/max_length_cm` · `compare_at_piastres` (0014) ·
`sale_unit` 'meter'|'piece' · `is_listed` · `max_quantity` (0016) · `is_active` · `sort_order`.

**order_items:** `sale_unit` + `quantity` (0016)، الطول والعرض null لسطر القطعة (قيد `order_items_unit_shape`).

**orders (0018):** `shipping_area` · `installation_requested` · `installation_rate_piastres` · `installation_length_cm` ·
`installation_piastres` · `installation_travel_piastres` (لقطة وقت الأوردر) + قيود `orders_shipping_area_shape` ·
`orders_installation_shape` · `orders_total_consistent`.

**orders (0019):** `coupon_id` (FK) · `coupon_code` · `coupon_kind` · `coupon_percent` · `coupon_amount_piastres` ·
`coupon_max_discount_piastres` · `discount_piastres` (لقطة وقت الأوردر) + قيد `orders_discount_shape`، و`orders_total_consistent` بقى:
**الإجمالي = أصناف − خصم + شحن + تركيب + انتقال**. trigger `orders_cancelled_final`: الملغي مايرجعش لأي حالة (45080).

**الفلوس بالقرش، الأطوال بالسنتيمتر — كله integer.**

**دوال الداتابيز:** `zell_create_order` (security definer، الوحيدة اللي بتكتب أوردرات) ·
`zell_get_order_receipt` · `zell_save_content` · `zell_save_shipping` · `zell_save_identity` ·
`zell_reorder_products` · `zell_reorder_product_images` · `zell_create_collection` · `zell_delete_collection` ·
`zell_set_collection_cover` · `zell_set_collection_products` · `zell_reorder_collections` ·
`zell_set_product_widths` (0015) · `zell_set_product_addons` (0016) · `zell_preview_coupon` (0019 — معاينة بس، مابتكتبش).
**(اتشالت في 0023، 2026-11-03) دوال 0020:** 23 RPC `zell_inv_*` (14 كتابة + 9 قراءة، `SECURITY DEFINER`، مالكها `zell_inventory_definer`، **داخلية من 0020-S (#109 · #112، 2026-10-09): `service_role` صفر، واللوحة بتنادي `zell_inv_session_*` بجلسة المستخدم** — `04-DB-SAFETY.md` §٦) +
12 دالة مساعدة + 8 دوال triggers + trigger `zinv_products_sale_unit` على `products`.
`zell_create_order` بقت **15 معامل** (0019: 13 · 0021-D: 14 `p_preferred_delivery` · EXPRESS-SHIPPING: 15 `p_shipping_method`؛ المعاملات الجديدة ليها default — النداء القديم لسه شغال). البصمة الحالية `62924d0fe9b1563e76c54bbddfb628b4` والمالك `postgres`.

**مفاتيح settings:** store_name · logo_url · offer_text · offer_enabled · whatsapp_number · whatsapp_message ·
social_links · addons_title · announcement · hero · sections · order_steps · faqs · footer_links · trust_line ·
home_products · coupons_enabled (0019 — jsonb `true` بالظبط = شغّال) · installation (0018: enabled · note · feePerMeterPiastres · areas {محافظة: {منطقة: انتقال}} ·
governorates مشتق للتوافق) · installation_tools_page · shipping_rates · shipping_default_piastres · free_shipping_threshold_piastres ·
shipping_disabled_governorates · shipping_order · shipping_areas · notify_email (ميت) · gallery/materials/testimonials (قديمة).

## الـ migrations
0002 أمان/RLS · 0003 صور المنتجات · 0004 صلاحيات · 0005 رقم الأوردر/idempotency/دالة الطلب · 0006 site_images +
أعمدة ودوال الطلب + انتهاء الإيصال · 0007 تنظيف أسرار الإشعار · 0008 شريط الإعلان · 0009 أنواع صور الموقع ·
0010/0011 الأقسام · 0012 أماكن الأقسام والغلاف · 0013 lock_width · 0014 compare_at · **0015 عروض الرول** ·
**0016 القطعة والإضافات** · 0017 `collections.catalog_layout` · **0018 فني التركيب بالسعر** · **0019 أكواد الخصم** · **0020 المخزون والمشتريات (المرحلة الأولى)** (اتشال في 0023). الأحدث (0021-* · 0022 · 0023) في `08-HANDOFF-NOW.md`.
0015 · 0016 · 0017 · 0018 · 0019 ليهم `*_rollback.sql`، و0018 ليه `0018_installation_fee_ptest.sql` (61 حالة راجعة)،
و0019 ليه `0019_coupons_ptest.sql`، و0020 ليه `_rollback` و`_ptest` (قبل التطبيق) و`_verify` (بعد التطبيق).
