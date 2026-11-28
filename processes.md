# Processes & Lessons

Durable rules and lessons from the myzill build. New agents: read this before
touching the repo or the databases.

## Process rules (from the image-deletion work, 2026-11-23/24)

1. **Verify every agent claim from its source.** Executors fabricate fix claims,
   misreport counts, misclassify port collisions, stall asking plan-vs-execute,
   and give up on multi-file work. The reviewer's verdict is the gate; Muse's
   own GitHub API reads are ground truth.
2. **Copy agent outputs word for word when relaying.** Do not paraphrase a
   verdict, a SHA, or a CI count.
3. **Always state the resource name next to any DB result.** A resource FORM
   being correct does NOT mean the agent's queries use it.
4. **A new head after ACCEPT = a new review.** Never relay a merge on a stale
   ACCEPT.

## Documented nits / non-blocking gaps (from the image-deletion program)

- (a) 0031 double-claim test — fixed in PR #25.
- (b) 42703 stage classification — fixed in PR #25.
- (c) 0031 double-claim test (concurrency) — documented non-blocking gap.
- (d) 42703 stage classification — documented non-blocking gap.
- (e) fixed in PR #25.

## Verification lessons (condensed, all still binding)

1. An annotation/import existing in bytes is NOT enough — verify the NAME RESOLVES.
2. Executor CI classifications AND counts are unreliable — read job logs directly;
   Muse's own GitHub jobs-API read is the decisive check.
3. /tmp on Muse's VM does NOT persist across turns — keep durable files under
   ~/workspace/. The LAB's /tmp is separate.
4. Nested heredocs / `$(...)` / single quotes inside ssh commands get mangled —
   pass the whole script via the exec tool's `stdin` field to `ssh... 'bash -s'`
   or `'python3 -'`. The ssh invocation goes in `command`, the script in `stdin`
   (the other way round runs the script LOCALLY).
5. A test that never ran can hide MULTIPLE latent defects. Expect a chain when a
   suite runs for the first time.
6. Never stack two tasks on the same browser window. Never open a NEW browser
   window for signed-in work — continue window 08e4e999. An update sent while
   the USER controls the window is neither sent nor queued — ask him to hand the
   browser back first, then resend.
7. A git diff that "looks right" is NOT byte verification — grep the EXACT token
   and `cat -A` the EXACT line; confirm byte count first.
8. Native confirm() dialogs block cloud-browser automation. A real human click
   is the only UI route — or, with the owner's explicit order, a direct execution
   replicating the designed steps.
9. Retool credit displays can lie (0/0 placeholders ≠ exhausted) — verify
   empirically. The duck1 (2026-11-24) and duck4 (2026-11-27) exhaustion blocks
   were HARD observed blocks (banner + disabled composer).
10. A literal-string search proves nothing about structure — count actual entries;
    read the whole REGION, not just pattern hits.
11. Single-job re-run via API exists: `githubApi2.actions.reRunJobForWorkflowRun`.
12. Cookies in a browser profile do NOT prove a sign-in (a new window on the same
    profile hits login pages; the live session is in window 08e4e999).
13. Arabic text through the agents' write path corrupts in TWO modes (dropped
    UTF-8 bytes; whole-file double-encoding). Only exact-string/byte comparison
    vs main catches it. Blob-copy from main (base64) PRESERVES bytes. Agents can
    FALSELY report mojibake in clean files — a mojibake claim needs byte-level
    proof.
14. J01 placement rule (see executor brief).
15. Lab process inspection beats agent CI reports (`ss -tlnp` + `ps aux`).
16. A resource FORM being correct does NOT mean the agent's queries use it.
17. The Supabase Table Editor sidebar can show only part of its list.
18. zoll1's web tool rejects URLs via the question form AND mangles raw-URL
    fetches — paste file CONTENT as a normal chat message instead.
19. An executor APPROVED verdict can contradict its own CI numbers in the same
    reply — never relay a verdict without the CI result agreeing with it.
20. A "clean" PR can be clean only within a narrow scope — judge feature
    completion by end-to-end live verification.
21. The store must stay Arabic. Do NOT propose switching it to English.
22. The reviewer's test-write setting blocks CI test-expectation files — it
    specifies the fix precisely but does NOT apply it.
23. GitHub's Contents API returns base64 WRAPPED with a newline every 60 chars.
24. JSON key order inside baseline_compare.sql snapshot entries is IRRELEVANT.
25. Muse CAN derive a corrected baseline snapshot end-to-end on the lab.
26. The Contents API cannot DELETE files on a branch — empty the file instead.
27. A big SQL paste can silently drop a token — split REVOKE/GRANT into a
    separate short message and count signature types before running.
28. Retool's agent-chat query guardrail blocks DROP statements — the zoll1 agent
    cannot wipe/reset a target DB via its SQL tool.
29. **A restored Supabase Auth schema can carry stale session state that breaks
    NEW logins** (proven 2026-11-28): the password can be correct (hash identical)
    yet sign-in fails with a 500 on POST /token — duplicate key on
    auth.refresh_tokens_pkey. Diagnose via the project's Auth logs, not by
    re-asking for the password; fix = delete the user's stale
    auth.refresh_tokens + auth.sessions rows in the target project, then retry.
30. **A restore can miss column-level grants** (proven 2026-11-28): the restore
    reproduced tables/rows/functions/triggers but NOT the column-level grants
    (orders UPDATE, order_items SELECT). After any restore, audit the app roles'
    grants against production (read-only) and apply the missing ones.

## The restore gap (2026-11-28)

The copy→new restore verified identical on tables (74/74), rows (428/428),
functions (120/120), triggers (48/48) and storage (41/41 byte-verified) — but it
did NOT carry over column-level grants. Two defects resulted, both fixed by
granting the production-matching column-level permissions to zell_order_definer:
- Admin cancel button did nothing (missing column-level UPDATE on orders).
- Store track page said "order not found" (missing column-level SELECT on
  order_items, so zell_checkout_track_order errored inside the DB).
Lesson: a restore comparison must include role grants, not just schema + data.
