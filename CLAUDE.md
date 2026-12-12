# Linchpin

Measures how a TV franchise's audience attention splits across its cast, from public Wikipedia page views. It also records what happened to franchise attention after past cast exits. It doesn't forecast.

## Stack
- Node (pnpm), Next.js, React, Fastify, Prisma, Tailwind, Zod, Vitest, Turborepo, TypeScript

## Commands
- `pnpm dev`: `turbo run dev`
- `pnpm build`: `turbo run build`
- `pnpm test`: `turbo run test`
- `pnpm lint`: `turbo run lint`
- `pnpm typecheck`: `turbo run typecheck`
- `pnpm format`: `prettier --write .`
- `pnpm db:deploy`: `pnpm --filter @linchpin/db exec prisma migrate deploy`
- `pnpm db:generate`: `pnpm --filter @linchpin/db exec prisma generate`
- `pnpm db:migrate`: `pnpm --filter @linchpin/db exec prisma migrate dev`
- `pnpm db:seed`: `pnpm --filter @linchpin/db exec tsx prisma/seed.ts`
- `pnpm db:studio`: `pnpm --filter @linchpin/db exec prisma studio`
- Prisma: `prisma migrate dev` locally, `prisma migrate deploy` in prod

## Layout
- `apps/`: `api`, `web`
- `data/`
- `docs/`
- `packages/`: `db`, `shared`
- `scripts/`
- `services/`: `scoring`
- Root config: `package.json`, `pnpm-workspace.yaml`, `tsconfig.base.json`, `turbo.json`

## Environment
Vars from the env example (values live in `.env`, never commit it): `DATABASE_URL`, `TMDB_API_KEY`, `WIKIMEDIA_USER_AGENT`, `SCORING_SERVICE_URL`, `API_PORT`, `NEXT_PUBLIC_API_URL`

## Decisions
- _(add as they're made)_
<!-- claude-state:start -->
## Current State
_Snapshot 2026-12-12, generated from the repo. Update this section at the end of every session._

- Branch: `feat/roadmap-phases-3-6` · remote: `https://github.com/wpf002/linchpin.git`
- Uncommitted changes at snapshot: 1 file(s)
- Recent commits:
  - 2026-11-12 Strip figures from UI: words for view changes and rank, drop counts, percents and Numbers sections
  - 2026-11-12 Replace attention jargon with concrete labels; signed change figures
  - 2026-11-12 Cut hero sentences to labels, shorten tooltips, rename two band labels
  - 2026-11-12 Rewrite UI copy: plain cast and character lines, Up/Down change labels
  - 2026-11-12 Restore and verify 4 exits against source pages (Merlyn, Mooney, Meredith Grey, Donna Noble)
  - 2026-11-12 Drop 5 exits no source page confirms; verify queue is empty
  - 2026-11-12 Strip rank prefixes in title matching; verify 28 exits against their source pages
  - 2026-11-12 Pin TVmaze id per franchise; add Doctor Who (2005) so its exits match
- Working on now: _(next session fills this in)_
- Broken / blocked: _(next session fills this in)_
- Next steps: _(next session fills this in)_

## Session Protocol
- On start: read this file, then run `git log -10 --oneline` and `git status`. Don't re-explore the whole codebase unless the task needs it.
- On end (or when Will says "wrap up" / "handoff"): rewrite **Current State** with what changed, what's broken, decisions made, and the next 1–3 steps. Keep it short. Commit it with the work.
- Record lasting decisions (stack choices, naming, constraints) under **Decisions** so they aren't re-litigated.
<!-- claude-state:end -->
