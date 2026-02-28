# AGENTS.md

## Cursor Cloud specific instructions

### Codebase overview

MP4 DAO is a Web3 dApp for music copyright registration in Angola. The monorepo lives under `mp4dao-dapp/` with two main services:

| Service | Tech | Port | Dev command |
|---------|------|------|-------------|
| Frontend | Next.js 14 + TypeScript + Tailwind | 3000 | `cd mp4dao-dapp/frontend && npx next dev` |
| Backend | NestJS + TypeORM + Redis/Bull | 3001 | `cd mp4dao-dapp/backend && npx nest start --watch` |

Infrastructure (PostgreSQL 15, Redis 7) is defined in `mp4dao-dapp/docker-compose.yml`.

### Important gotchas

- **Workspace stubs required**: The root `mp4dao-dapp/package.json` declares npm workspaces for `contracts`, `mobile`, and `shared`, but only `backend` and `frontend` exist in this repo. Stub `package.json` files must exist in those directories for `npm install` to work from the root. The update script handles this.
- **Backend does not compile**: The backend has ~30 TypeScript errors due to missing source files (modules: `disputes`, `notifications`, `analytics`; auth guards/DTOs/strategies). This is a work-in-progress codebase issue, not an environment problem.
- **Frontend builds fine**: `next.config.js` sets `ignoreBuildErrors: true` and `output: 'export'` (static export). The frontend compiles and runs in dev mode without issues.
- **Backend env file**: The backend `app.module.ts` loads env from `envFilePath: '../env.example'` (relative to `backend/`), which resolves to `mp4dao-dapp/env.example`. No separate `.env` file is needed.
- **No automated tests**: Neither backend nor frontend has any test files (`.spec.ts` or `.test.ts`).

### Running services

Standard commands from the READMEs. Infrastructure services:

```bash
cd mp4dao-dapp && sudo docker compose up -d postgres redis
```

Frontend dev server:

```bash
cd mp4dao-dapp/frontend && npx next dev -p 3000
```

### Lint commands

- Frontend: `cd mp4dao-dapp/frontend && npx next lint`
- Backend: `cd mp4dao-dapp/backend && npx eslint "{src,apps,libs,test}/**/*.ts"`
