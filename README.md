# myzill-memory

The standing memory for the myzill build: ready briefs for the Retool agents and
the current project state, so any agent who looks at it afterwards can understand
it and continue the work.

Rebuilt from scratch 2026-11-28 from Muse's notes. The original repo lived on the
suspended GitHub account (zellegypt-prog); its commits are gone. The content here
is accurate as of the rebuild date; files are rewritten, history is not recovered.

## Files

- **state.md** — the current project state: the store, the repos, Heroku, Supabase,
  Retool, roles, the fix program, later work, and open items. Read this first.
- **briefs/executor.md** — the standing brief for the executor (implements, never
  merges, never touches production). Paste it into a new executor chat.
- **briefs/reviewer.md** — the standing brief for the reviewer (the merge gate).
  Paste it into a new reviewer chat.
- **processes.md** — durable process rules, documented nits, and verification
  lessons (including the 2026-11-28 restore grant gap).

## The project in one paragraph

myzill.com is an Arabic e-commerce store selling glass films by the metre (Next.js
on Vercel, Supabase backend, cash on delivery). The working repo is
`itsmrfinish-dot/zell-store` (main `348121d0`, heroku-admin `2001417e`). The Heroku
copy (myzill-store + myzill-admin) is the intended real home; it now reads the NEW
Supabase project (`vycibpaltrlurusnfttd`, Frankfurt, company account), which holds
the cleaned copy's DB + storage, verified identical. Production (Vercel +
production Supabase) is separate and is never touched without the owner's explicit
order. The fix program is complete on the copy; per-m² installation pricing was
built then reverted to linear on the owner's order; the inspection feature is live.

## Roles

Executor IMPLEMENTS, reviewer is the MERGE GATE, Muse is OVERSEER + ASSISTANT.
The deputy mandate: do not wait for the owner's replies, never let work stop,
take work end-to-end, report at item completion. Production still needs the
owner's separate word.
