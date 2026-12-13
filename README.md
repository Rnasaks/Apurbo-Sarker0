# RNASAKS — Apurbo Sarker (2027)

Responsive personal technology website built with React, TypeScript, Vite, Tailwind CSS, Framer Motion and Lucide icons.

## Features
- Home, digital profile, journal, article and cybersecurity learning routes
- Centralized editable content in src/data/site.ts
- Live public GitHub repository discovery with graceful API failure state
- Light/dark theme, responsive navigation, scroll progress and back-to-top
- Email-based contact link; no fake backend or message storage
- SEO metadata, Open Graph, sitemap, robots.txt, PWA manifest and favicon
- Vercel SPA routing and baseline security headers

## Local development
Requires Node.js 20 or newer.
- npm install
- npm run dev
- npm run typecheck
- npm run build
- npm run preview

## Vercel
Import Rnasaks/Apurbo-Sarker0. Select Vite, build command npm run build, output directory dist. No environment variables are required.

GitHub repository cards use the unauthenticated public GitHub API; its rate limits apply. No token is embedded in frontend code.

## Content integrity
Education, employment, certifications, awards and numerical achievement claims are omitted because they have not been verified. Archived articles link to original HTML sources and display title/summary extracts. The old CV and unrelated personal pages were not copied automatically. Update src/data/site.ts to change profile data, links, skills, articles and learning topics.

The contact email opens a mailto draft. No server-side delivery, spam filtering or message storage is claimed. Add a trusted backend/email provider before implementing server-submitted contact forms.

Cybersecurity topics are limited to defensive learning and authorized testing.