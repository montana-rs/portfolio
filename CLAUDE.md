# CLAUDE.md: Portfolio

For Codex sessions, read `AGENTS.md` first. This file is retained for Claude-compatible sessions and does not override Codex instructions.

## What this is

Portfolio site for Montana Stake. Type: live Astro site. Delivery: static output on Cloudflare Pages, deployed by GitHub Actions on every push to `main`. The repository is public and repository-authored.

## Stack

- Astro 7, static output
- Repository-authored Astro, TypeScript, JavaScript, CSS, and inline SVG
- Cloudflare Pages direct-upload project `montanars`, deployed from `dist/` by `.github/workflows/deploy.yml`
- Isolated client runtimes for Proof Sheet, Input Sigil, First Known Use, and the site shell
- No CMS, authentication, analytics, or contact-form backend

## Working rules

1. Read `SPEC.md` and `PROGRESS.md` before working.
2. Build in vertical slices: `npm run build`, visual check, update `PROGRESS.md`, then commit.
3. Preserve the IT Systems + Security front door, existing interactive routes, canonical redirects, and public-safe claim boundaries.
4. Treat web-development and creative experiments as secondary, route-isolated work. Do not migrate First Known Use content into this repository.
5. After two unsuccessful attempts at the same bug, document it in `PROGRESS.md` and escalate.
6. Do not touch DNS, payment settings, or `.env`; propose changes first.
7. Preserve keyboard access, alt text, visible focus, responsive layouts, and reduced-motion fallbacks.
8. Log notable decisions in `DECISIONS.md`.

## Commands

```bash
npm run dev
npm run build
npm run preview
```

Production deploys happen in GitHub Actions on push to `main`; see `AGENTS.md`.
