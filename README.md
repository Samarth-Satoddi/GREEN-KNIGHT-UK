# Green Knights of Tech & AI

The company website and enquiry platform for Green Knights of Tech & AI, an enterprise technology consultancy.

[Main website](https://greenknights.tech/) | [Vercel deployment](https://green-knight-hqtb.vercel.app/)

## What’s included

- Service and technology pages covering AI, software development, cloud, cybersecurity, digital transformation, ERP, IT consulting, and data analytics.
- An interactive Round Table that lets visitors explore the eight service areas.
- A Green Knight AI assistant that answers questions about services and guides visitors through a project enquiry. It can use Gemini, OpenAI, or Groq, with a built-in knowledge base as a fallback.
- Contact forms and a protected admin portal for reviewing enquiries, updating their status, and viewing audit history. Supabase provides authentication and storage, and Resend sends optional email notifications.

The site uses Next.js 16 (App Router and Turbopack), React 19, TypeScript, Tailwind CSS 4, and Framer Motion.

## Run locally

Use Node.js 24 or newer and npm.

```bash
git clone https://github.com/Samarth-Satoddi/GREEN-KNIGHT-UK.git
cd GREEN-KNIGHT-UK
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). You can browse the public pages and try the chatbot’s built-in knowledge base without API credentials.

## Configure integrations

Copy [`.env.example`](.env.example) to `.env.local` in the repository root. Use `cp .env.example .env.local` in Bash or `Copy-Item .env.example .env.local` in PowerShell. Keep server credentials in `.env.local` or in your hosting provider’s environment settings.

| Feature | Variables |
| --- | --- |
| Enquiry storage and admin sign-in | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (or `NEXT_PUBLIC_SUPABASE_ANON_KEY`), and `SUPABASE_SECRET_KEY` (or `SUPABASE_SERVICE_ROLE_KEY`) |
| External chatbot providers | `GEMINI_API_KEY` (or `GOOGLE_AI_API_KEY`), `OPENAI_API_KEY`, or `GROQ_API_KEY`. Use the corresponding `GEMINI_MODEL`, `OPENAI_MODEL`, or `GROQ_MODEL` to override the default model. |
| Enquiry email notifications | `RESEND_API_KEY` enables email delivery. `CONTACT_NOTIFICATION_EMAIL` sets the recipient, and `NEXT_PUBLIC_SITE_URL` sets the base URL for links in the email. |

### Set up Supabase and the admin portal

1. For a new Supabase project, run [`supabase/schema.sql`](supabase/schema.sql) in its SQL Editor. If you’re upgrading an existing database that lacks the chatbot lead columns, run [`20260918_chatbot_leads.sql`](supabase/migrations/20260918_chatbot_leads.sql).
2. In Supabase Authentication, create an email/password user. Add that user’s ID and email to `public.admin_users` using the example at the end of the schema file.
3. Restart the development server after setting the environment variables. Open [`/admin/login`](http://localhost:3000/admin/login) to sign in and [`/api/health`](http://localhost:3000/api/health) to check database connectivity.

## Build and deploy

```bash
npm run lint
npm run build
npm run start
```

Deploy to a Next.js host with server runtime support for the contact, chat, and admin routes. Set the integration variables in the hosting environment before building, and set `NEXT_PUBLIC_SITE_URL` to the deployed URL if you enable email notifications.

## Project structure

| Path | What lives there |
| --- | --- |
| [`src/app/`](src/app) | Public pages, admin views, and API route handlers |
| [`src/components/`](src/components) | Shared UI, Round Table, chatbot, and enquiry components |
| [`src/data/`](src/data) | Service and technology page content |
| [`src/lib/`](src/lib) | Supabase clients, chatbot knowledge and provider logic, and email delivery |
| [`public/`](public) | Brand artwork, logos, and other static assets |
| [`supabase/`](supabase) | Database schema and migrations |

© 2026 Green Knights of Tech & AI. All rights reserved.
