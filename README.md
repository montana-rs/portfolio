# Montana Stake Portfolio

Public portfolio for Montana Stake's IT systems, infrastructure, security practice, and related web work.

Live site: https://montanars.com/

## Primary paths

- `/work/it-systems-security/`: Proxmox, Linux and Windows systems, networking, recovery, Wazuh, and security-learning work
- `/resume/`: current public resume with PDF and DOCX downloads
- `/contact/`: email, phone, GitHub, and LinkedIn
- `/about/`: professional background and current evidence boundaries

Web development and browser experiments remain available under `/work/web-development/` as a secondary, route-isolated section. The old `/work/networking/` URL redirects to the current IT Systems + Security route.

## Development

```bash
npm install
npm run dev
npm run build
npm run preview
```

The site is repository-authored Astro with no CMS. A GitHub Actions workflow builds the site and uploads `dist/` to the Cloudflare Pages project `montanars` on every push to `main`.
