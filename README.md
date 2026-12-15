# Garage Admin

Operations panel for Garage roadside assistance (Next.js App Router + Tailwind), with the shared
workspace packages it uses. The mobile app and API live in the **Garage-App** repository.

| Path                    | What                                                  |
| ----------------------- | ----------------------------------------------------- |
| `apps/admin`            | Admin panel (Next.js, port 3001)                      |
| `packages/shared-types` | Shared types and enums (keep in sync with Garage-App) |
| `packages/api-client`   | Typed fetch client for the Garage API                 |
| `packages/validation`   | zod schemas                                           |
| `packages/ui-tokens`    | Design tokens (Plus Jakarta Sans, azure palette)      |
| `packages/config`       | Shared ESLint / TypeScript config                     |

## Run

Node >= 22.11 and pnpm 10. The admin talks to the Garage API (from Garage-App) on `http://localhost:3000`.

```bash
pnpm install
# optional: apps/admin/.env.local with GARAGE_API_URL=http://<api-host>:3000/v1 (default localhost)
pnpm dev:admin                                      # http://localhost:3001
pnpm lint && pnpm typecheck
```

The `packages/` folder is a copy of the one in Garage-App: change shared types or tokens in both.
