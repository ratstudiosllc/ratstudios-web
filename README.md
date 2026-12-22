# RaT Studios — Company Site

Public website for **RaT Studios LLC** — the software company behind ToldYourStory, StitchLogic, MedTrack, HarvestIQ, MowPro, and related products.

## Stack

- **Framework:** Next.js 16.1 (App Router) · React 19 · TypeScript
- **Styling:** Tailwind CSS / PostCSS
- **QA:** smoke-test script (`npm run qa:smoke` → `scripts/run-qa-smoke.mjs`)

## Getting started

```bash
npm install
npm run dev     # development server
npm run build && npm start   # production
npm run lint
npm run qa:smoke             # post-deploy smoke check
```

## Repository layout

| Path | Purpose |
|---|---|
| `app/` | Next.js App Router pages |
| `components/` | Shared UI components |
| `data/` | Site content data |
| `lib/` | Utilities |
| `scripts/` | QA and maintenance scripts |
| `docs/` | Documentation (e.g. `customer-support-agent.md`) |
| `supabase_admin_domain_registrations.sql` | Admin SQL for domain registration records |

## Documentation policy

This README is the canonical entry point. **Documentation is updated with every release** (RaT Studios standing default): keep this file, `docs/`, and release tags in sync when shipping.

## Related

- Company GitHub: `ratstudiosllc` (this repo is public)
- Product repos: `tys`, `stitchlogic-ios`, `stitchlogic-web`, `agalmanac` (HarvestIQ), `Expired_FDA` (MedTrack), `mowpro`, `StorageHQ` (StorageSheds)
