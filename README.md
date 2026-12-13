# RNASAKS — Apurbo Sarker

A content-rich personal technology website for the RNASAKS identity. Built with React, TypeScript, Vite, Tailwind CSS, Framer Motion and Lucide.

## Product areas
- Home: identity, focus areas, selected work, live GitHub repositories and recent public activity.
- About and profile: biography, interests, skills and verified public profiles.
- Projects: live repository discovery, language filters, search, stars, forks and update dates.
- Journal: searchable and filterable articles with full reading pages.
- Learning hub: beginner roadmaps, interactive module checklist and curated references.
- Contact: validated browser form connected to a Vercel serverless API that sends email through SMTP.
- Responsive light/dark theme, accessible navigation, reduced-motion support, SEO metadata, sitemap, robots, PWA manifest and 404 route.

## Local development
Node.js 20+ is recommended.

```bash
npm install
npm run dev
npm run typecheck
npm run build
npm run preview
```

## Backend API
Vercel Functions are implemented in `api/`:
- `GET /api/health` — backend status and whether SMTP is configured.
- `GET /api/github?type=repos` — server-side public repository proxy.
- `GET /api/github?type=events` — server-side public activity proxy.
- `POST /api/contact` — validates and forwards contact messages by email.

The contact API requires SMTP environment variables. Copy `.env.example` as a reference and configure the following in Vercel Project Settings → Environment Variables (Production and Preview as needed):

| Variable | Required | Description |
|---|---|---|
| `SMTP_HOST` | Yes | SMTP server hostname |
| `SMTP_PORT` | No | Usually 587 or 465; default 587 |
| `SMTP_SECURE` | No | `true` for implicit TLS, otherwise `false` |
| `SMTP_USER` | Yes | SMTP username |
| `SMTP_PASS` | Yes | SMTP password or app password |
| `CONTACT_FROM` | No | Verified sender address; defaults to SMTP_USER |
| `CONTACT_TO` | Yes | Inbox receiving website messages |

Never commit real credentials. After adding environment variables, redeploy. `GET /api/health` reports whether the email configuration is present. Actual delivery also depends on valid SMTP credentials and provider policy.

The contact handler includes server-side validation, same-host origin checking, a honeypot field, output escaping, timeouts, and a basic per-instance rate limit. The in-memory limiter is best-effort in a serverless environment; add a distributed rate limiter (for example, managed Redis) before expecting high-volume public traffic.

## Deployment on Vercel
1. Import `Rnasaks/Apurbo-Sarker0` from GitHub.
2. Framework preset: Vite.
3. Build command: `npm run build`.
4. Output directory: `dist`.
5. Add the SMTP environment variables above if the contact form should deliver email.
6. Deploy and verify `/api/health`, `/api/github?type=repos`, and a real contact test.

## Content editing
Edit `src/data/site.ts` to update biography, skills, project seed data, articles, learning paths, social profiles and resources. GitHub repository cards are populated from the official public API. No private token is shipped to the browser.

## Accuracy and boundaries
No unverified education, employment, certification, awards, client statistics or project achievements are claimed. Original CV content is not republished. The website does not include fake authentication or an admin dashboard. There is no database-backed CMS yet; article and profile content is maintained in the centralized TypeScript data file.

Cybersecurity material is educational and defensive. Test only systems you own or are explicitly authorized to assess.
