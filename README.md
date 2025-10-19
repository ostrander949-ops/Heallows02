# Heallows (Next.js + Tailwind) — Vercel-ready

Gentle, personalized gifts for moments that need extra care.

## Run locally
```bash
npm i
npm run dev
# open http://localhost:3000
```

## Test build (CI-style)
```bash
npm run build
```

## Deploy
1. Push to GitHub.
2. Import the repo in Vercel → Deploy (Next.js preset).

## Notes
- Tailwind is configured via `tailwind.config.js` (JS).
- Global styles live in `app/globals.css` and are imported in `app/layout.tsx`.
- Icons: lucide-react. Animations: framer-motion.
