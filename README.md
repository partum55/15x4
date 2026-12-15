<h1 align="center">15x4</h1>

<p align="center">
  <b>Bilingual platform for a public lecture community.</b><br>
  Visitors browse events and lectures, speakers manage their own talks, and admins moderate the rest from one dashboard.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-live-brightgreen" alt="Live">
  <img src="https://img.shields.io/badge/Next.js-16-000000" alt="Next.js 16">
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3ecf8e" alt="Supabase">
  <img src="https://img.shields.io/badge/languages-UA%20%7C%20EN-blue" alt="Ukrainian and English">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

<p align="center">
  <b><a href="https://15x4.partum55.me">Open the site</a></b> &nbsp;|&nbsp; <a href="#development">Run it locally</a>
</p>

- **Events and lectures** are public pages, in Ukrainian and English.
- **Speakers** (the `lector` role) create and edit their own lectures and events from a personal dashboard.
- **Admins** manage users, lectures and events in a separate admin panel.
- **Accounts** sign up with email confirmation; routes are protected by role.
- **Translation help:** a signed-in user can translate a text between Ukrainian and English with an AI model (Groq).

## Install

Nothing to install: open [15x4.partum55.me](https://15x4.partum55.me). To run your own copy, see
[Development](#development).

## How it works

| Part | Stack |
|---|---|
| Web app and API routes | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS |
| Data and sign-in | Supabase: PostgreSQL, Auth, migrations in `supabase/migrations` |
| Email | SMTP (`src/lib/email.ts`) |
| Translation | Groq chat completions (`src/app/api/ai/translate`) |

| Role | Can |
|---|---|
| Guest | read public events and lectures |
| `user` | the above, plus a personal account |
| `lector` | the above, plus create and edit their own lectures and events |
| `admin` | everything, plus the admin panel |

## Development

You need Node.js, npm and a Supabase project. Copy `.env.example` to `.env.local` and fill it in: the Supabase URL and
keys, the Groq key, the site URL, SMTP for confirmation mail, and the two form links shown on the join section.

Apply every migration in `supabase/migrations` to your Supabase project, then:

**Install**

```bash
npm ci
```

**Run**

```bash
npm run dev
```

**Lint**

```bash
npm run lint
```

**Test**

```bash
npm test
```

The app opens at http://localhost:3000.

## Status

Live at [15x4.partum55.me](https://15x4.partum55.me).

## Team

Built by [partum55](https://github.com/partum55) with [yagodanr](https://github.com/yagodanr),
[Oleksii-Lasiichuk](https://github.com/Oleksii-Lasiichuk) and [mohinska](https://github.com/mohinska).

## License

[MIT](LICENSE)
