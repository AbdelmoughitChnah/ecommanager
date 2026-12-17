# EcomManager

An e-commerce management dashboard prototype built with Next.js and Supabase, exploring centralized store integrations and email workflows.

## Project highlights

- Dashboard, user and administrative interfaces.
- Authentication and session middleware backed by Supabase.
- Integration screens and API routes for Shopify and Gmail.
- Database migrations for integration-related records.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 15, React 19, JavaScript, Tailwind CSS |
| Backend | Next.js API routes |
| Database and authentication | Supabase |
| Integrations | Shopify, Google APIs, IMAP |
| UI | Radix UI, Lucide |

## Local development

Prerequisites: Node.js 20+, npm and a development Supabase project.

```bash
git clone https://github.com/abdo-ch9/ecommanager.git
cd ecommanager
npm ci
```

Create `.env.local` using your own development Supabase project values:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

Review the SQL migrations in [supabase/migrations](supabase/migrations) and apply them to a disposable development database as appropriate. External Shopify and email integrations require additional provider configuration; see [app/api](app/api). Use test accounts and least-privilege credentials.

```bash
npm run dev
```

Open http://localhost:3000. To check the production build locally, run `npm run build`.

## Repository structure

```text
app/dashboard/        Dashboard interface
app/admin-panel/      Administration interface
app/user-panel/       User interface
app/integration/      Integration screens
app/gmail-inbox/      Email interface
app/api/              Server endpoints and integration handlers
supabase/migrations/  Database schema migrations
utils/supabase.js     Supabase client
middleware.js         Authentication/session middleware
```

## Engineering roadmap

- Verify end-to-end authentication and integration flows.
- Audit authorization, row-level security and diagnostic endpoints.
- Add automated tests and continuous integration.
- Document provider setup with current authentication methods and publish a synthetic-data demo.

## Status

Portfolio prototype. Third-party integrations, production readiness and build behavior have not been independently validated. Never commit API tokens, service-role keys or customer data.
