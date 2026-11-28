# myzill — Project State

Rebuilt from scratch 2026-11-28 from Muse's notes. The original repo lived on the
suspended GitHub account (zellegypt-prog); its commits are gone. The content here is
accurate as of the rebuild date; files are rewritten, history is not recovered.

Last updated: 2026-11-28 ~10:30 EET (Africa/Cairo).

## The store

- **myzill.com** — Arabic e-commerce selling glass films/stickers **by the metre**.
  Customer must enter measurements (width + length) before ordering.
  Next.js on Vercel (production), Supabase backend, cash on delivery, WhatsApp support.
- **Production admin:** admin.myzill.com (myzill.com/admin returns 404).
- **Production Supabase project:** ref `rzonftjmcnfmvjvekonu`, eu-central-1.
  Production is NEVER modified without the owner's explicit order.
- **Pricing (binding, reverted 2026-11-27):** film per LINEAR metre; installation per
  LINEAR metre (default 100 EGP/m, dashboard-settable); travel per area (once per
  order). Measurements are shared, picked once. Example 3m × 50cm: self-install =
  film 450 + shipping; technician = 450 + 300 + 200 = 950 EGP.
  The per-square-metre installation fee was built, live-verified, then REVERTED on the
  owner's order («هيتلغبط وهيلاقي في سعرين فا هيمشي»). Do NOT re-propose per-m².
- **Inspection feature (LIVE on the copy):** optional «محتاج معاينة» box under
  technician installation. Two dashboard-editable texts («شرح المعاينة»,
  «رسالة الواتساب») in the Installation editor. Displayed WhatsApp message == sent
  message. Toggle `inspection_enabled`, default ON. The two texts still say per-m²;
  owner will rewrite them himself — do NOT change them.
- **Coupons:** the DB is the judge at order time (`zell_create_order`). Delete/revoke
  (migration 0030): hard delete ONLY when zero surviving `orders.coupon_id`
  references, via an atomic server path; a used coupon becomes a non-reactivatable
  tombstone. Rejection code 45070 unified.
- **Image deletion:** deleting a product image NEVER deletes the file from Storage —
  it registers the file in `public.storage_orphans` and deletes only the DB row.
  The IMAGE-CLEANUP process exists (PR #16). Production still holds its 23 orphans
  (production purge is a separate later owner decision; 2 are branding files).

## Repos (GitHub)

- **Working home: `itsmrfinish-dot/zell-store` (PUBLIC).**
  - main = `348121d0` (PR #1 merge: CI on ubuntu-latest, S05 allowlist 0035/0036).
  - heroku-admin = `2001417e` (reconstructed PR #36 merge, tree-identical to GitHub's).
  - 25 branches. Content = v23 (inspection + toggle + linear pricing).
  - ci.yml: 38× `runs-on: ubuntu-latest`, 0 self-hosted. Lab CI dependency ENDED.
- **Old repo (suspended account, unreachable): `zellegypt-prog/zell-store`.**
  main = `c4748630`; heroku-admin = `62eeb763` (true merge, exists only there).
  Account suspended 2026-11-27 ~14:55 EET. Appeals: tickets #5066695, #5067762.
  Follow-up on #5067762 sent 2026-11-28 ~00:18 EET asking for the specific reason.
  Waiting deadline Wed 2026-12-02 (a deadline, NOT a restoration date — GitHub gave
  no date). Owner decided «ممنستناش» — work proceeds on the new repo; the appeal
  runs in the background. One-off public check Tue 2026-12-01 10:00 EET (report only
  if restored).
- **FULL SEPARATION (owner, 2026-11-23):** myzill work lives ONLY under the company
  GitHub account `itsmrfinish-dot` — never under zellegypt-prog (suspended) and
  never under mostafagaddafi-ctrl for anything further.

## Heroku (the real home, ~5 months — NEVER call it experimental/test/sandbox)

- Account: owner's private (ispottu@gmail.com, Personal). Credits $234.32.
- **myzill-store:** https://myzill-store-727905cd77af.herokuapp.com/ (Basic).
  Deploys from branch `main`.
- **myzill-admin:** https://myzill-admin-19bcd9bcec7e.herokuapp.com/ (Eco, sleeps).
  Deploys from branch `heroku-admin` (NOT main).
- Automatic deploys OFF on both. Manual deploy via the Deploy tab; the branch
  selector defaults to 'main' — CHECK IT.
- **GitHub connection re-pointed 2026-11-28 ~04:21 EET:** store → itsmrfinish-dot/
  zell-store main; admin → itsmrfinish-dot/zell-store heroku-admin.
- **DB connection switched 2026-11-28 ~09:32 EET:** both apps' config vars now point
  at the NEW Supabase project (vycibpaltrlurusnfttd). See Supabase below.
- Live state: v23, linear pricing, live-verified.

## Supabase

- **NEW project (the new home, company account): "myzill", ref `vycibpaltrlurusnfttd`,
  org "itsmrfinish-dot's Org", Free, Frankfurt eu-central-1, Healthy.**
  URL https://vycibpaltrlurusnfttd.supabase.co.
  Pooler: aws-1-eu-central-1.pooler.supabase.com:5432 (user
  postgres.vycibpaltrlurusnfttd). DB password = owner's chosen password
  (value never recorded).
  - DB + storage FULLY RESTORED from the cleaned copy and verified identical
    2026-11-28 ~08:26 EET: 74/74 tables, 428/428 rows, 120/120 functions,
    48/48 triggers, 41/41 storage files byte-verified.
  - Auth prepared 2026-11-28 ~08:38 EET: Site URL = admin Heroku URL; 4 redirect
    URLs (admin + storefront Heroku, myzill.com, admin.myzill.com); confirm email
    ON; Email provider only; custom SMTP OFF; API keys confirmed.
  - **Grants fixed 2026-11-28 ~10:20–10:30 EET** (the restore had not carried over
    column-level grants from production): zell_order_definer now has column-level
    UPDATE on orders (paid_piastres, status, updated_at + address, customer_name,
    customer_phone, delivery_confirmed_date, delivery_confirmed_note,
    delivery_confirmed_period, internal_notes, next_follow_up_at, notes) and
    column-level SELECT on order_items (id, length_cm, line_total_piastres,
    order_id, product_name_ar, quantity, sale_unit, width_cm). This fixed the
    admin cancel button AND the store track page. Two gaps remain vs production
    (for the owner to decide): table `public.zell_order_config_log` does not exist
    in the new project, and routines `zell_order_save_delivery_periods` +
    `zell_order_set_gate` are missing (likely intentional cleanup removals — the
    old copy matches the new project).
  - Admin sign-in works on the new project (after deleting stale
    auth.refresh_tokens + auth.sessions rows for joseph@gmail.com, 2026-11-28
    ~09:55 EET — a restored Auth schema can carry stale session state that breaks
    new logins with a 500 on POST /token).
  - Switchover live-verified 2026-11-28 ~10:00 EET: test order FLM-LYDU32
    (450 + 300 + 200 = 950 EGP) placed, then CANCELLED (now «ملغى»); track page
    finds it and shows «الطلب اتلغى». FLM-8DXJ3A (yesterday's v23 test order)
    also cancelled. Both verified in the admin orders list.
- **OLD copy project: "myzill", ref `ehaczxnfelphlfwnpeus`, org "zellegypt-prog's
  Org", Free, eu-central-1.** Dashboard login BLOCKED (owned by the suspended
  GitHub account; no Google sign-in on Supabase; password reset refuses because
  the account is GitHub-linked). The DB pooler still works. Now just a backup;
  Heroku no longer reads it. Migrations 0033 + 0034 + 0035 + 0036 applied;
  installation_fee_basis = 'linear'; orders table 48 columns.
- **Production project: ref `rzonftjmcnfmvjvekonu`.** Uncleaned, without the fixes.
  Never the restore source. Read/compare only via zoll1.

## Retool

- **Current pair: leavemyduck0 = REVIEWER** (GPT 6.1 Sol,
  https://leavemyduck0.retool.com/rr/edit/9ea6d240-eabf-11f1-b5e3-87c010ac0d11)
  and **leavemyduck00 = EXECUTOR** (Claude Opus 5.5,
  https://leavemyduck00.retool.com/rr/edit/2beeda8a-eaca-11f1-a8d7-83dd0e588885).
  Approval = Never in both. Resources: GITHUB_API (itsmrfinish-dot token) +
  POSTGRES_MYZILL_TEST (OLD copy project — not yet re-pointed to the new project;
  needs the owner's DB password). SUPABASE_STORAGE headers still hold the old
  project's key (fix moot — the new project is wired into zoll1).
- **zoll1 restore chat** (https://zoll1.retool.com/rr/edit/32fa4d44-c254-11f1-b015-33165791e2bb,
  GPT 6.1 Sol): connected to both databases. Resources: SUPABASE (production,
  read/compare only), SUPABASE restore (old copy), supabaseStorageRestore (old
  copy storage), POSTGRES_MYZILL_NEW + supabaseStorageNew (new project).
  The "supabase backup zill" app in zoll1 is the backup/restore tool; its buttons
  are NOT all rewired to copy→new — do NOT use them for migration (the agent
  bypasses them with its own scripts).
- **Spares: leavemyduck3 = EXECUTOR, leavemyduck4 = REVIEWER** (both Business,
  3,000 AI credits each). duck4 AI credits EXHAUSTED 2026-11-27 (reset Dec 10).
  duck3: 1,119 credits left at 2026-11-27 read, plan renews Dec 1 2026.
- **Original pair: leavemyduck1 = REVIEWER** (credits EXHAUSTED 2026-11-24),
  **leavemyduck2 = EXECUTOR** (credits low, replenish 20 Dec).
- **Browser window rule:** the signed-in window is browser task 08e4e999.
  New browser windows do NOT inherit those sessions — ALWAYS continue work in
  08e4e999; NEVER start a fresh window for Retool/GitHub/Heroku/Supabase work.

## Roles (owner-corrected, binding)

- **Executor IMPLEMENTS, reviewer is the MERGE GATE, Muse is OVERSEER + ASSISTANT**
  (brief, relay verbatim, verify every claim against GitHub, watch CI).
- **Deputy mandate:** do NOT wait for the owner's replies, never let work stop,
  test things and fix problems as they arise, take work end-to-end. Report at
  item completion, not per step. Scope: the COPY (repo + Heroku + copied DB)
  through merge/deploy/live-verify; **production still needs his separate word.**
- **Executor-review step:** do NOT skip the executor's own review pass before
  merge/deploy. Caveat: executors' self-reviews, verdicts AND CI counts are
  unreliable — the reviewer's verdict is the gate, and Muse's own GitHub API
  reads are ground truth.
- **Kill-switch (money changes):** name the rollback plainly up front (copy only,
  production untouched, revert PR + redeploy previous version). The PLAN being
  ready is not the same as the EXECUTION being ready — do not oversell it.
- **Keep attack protections** (rate limiting, server-side validation, anti-duplicate,
  DB permissions) **and CI/tests. Drop process "protections"** (contracts, review
  rounds, chained approvals). Keep future changes SMALL and DIRECT.

## The fix program (COMPLETE on the copy, 2026-11-24)

- Item 1 (promo code "active but not working"): investigated, NOT reproducible, CLOSED.
- Item A (coupon delete/revoke, migration 0030): CLOSED 2026-11-23.
- Item B («الباقي» display): CLOSED + live-verified 2026-11-23.
- Item C (image deletion / storage orphans): CLOSED 2026-11-24. Copy purged
  (23 deleted, 0 missing, 0 failed; bucket 64 → 41).

## Later work (all on the copy, all live-verified)

- Inspection feature + two-message upgrade + ON/OFF toggle (PR #27, migration
  0033, deploys v20). Toggle default ON; no immediate feedback on click (reload).
- Per-m² installation fee: built + live-verified (PR #30/#33, migrations 0034/0035,
  deploys v21/v22), then REVERTED to linear (PR #35/#36, migration 0036, deploys
  v23, live-verified 2026-11-27 ~11:58 EET, test order FLM-8DXJ3A = 950 EGP).
- PR #24 (CI concurrency) + PR #25 (five nits) + sync PR #26, deploys v19.
- Pre-Cloudflare audit 2026-11-26: copy intact (39 tables, 0033 applied, 41
  product-images files, CI green 40/40). Three real issues: notifications
  unconfigured (Telegram token + chat ID missing; email has no transporter),
  duck3's POSTGRES resource reads empty, docs nit (admin v18 vs v20).
- Favicon: site-side 100% correct since 2026-11-16; Google has no icon on file.
  Fix = Search Console re-crawl (owner step, his Google account).
- Vercel Hobby risk: production runs on the free plan (non-commercial use only).
  Fix = Vercel Pro $20/mo or finish the Heroku switchover (planned real home).
- Launch: original target Wed 2026-11-25, DEFERRED by owner 2026-11-24
  («مش شرط بكرة احنا عايزين نخلص الاول»). No new launch date set. Do NOT nudge.
- Notifications: owner has NOT decided on Telegram/email config. Do NOT re-ask.
- Cloudflare: LAST step, not started; needs the owner's own-device sign-in.

## Open items

- GitHub appeal #5067762 (waiting; deadline Dec 2). The Dec 1 10:00 EET one-off
  public check reports ONLY if restored.
- myzill-memory rebuild on the company account — THIS REPO (in progress).
- Re-point duck0/duck00 Retool resources to the NEW project (needs owner's DB
  password). myzill.com domain move from Vercel to Heroku (later, after the new
  setup is finished and verified).
- The owner's unspecified "something very important" (2026-11-27) — still unknown.
- Production purge of its 23 orphans (separate owner decision; strict retention).
- Deadlines: AWS MFA ≈ 2026-12-01; duck-orgs GitHub PAT expires 2026-12-22
  (spares' PAT 2027-02-23); Heroku Eco renews 2026-12-01.
- X post (reyd90eo, 2026-11-28): unread — x.com blocks Muse's browser (403).
- Frosted-film ad: final film v1 REJECTED outright — DO NOT publish. Rebuild
  blocked on the lapsed Ultra login.
