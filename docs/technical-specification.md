# Technical and Flagstone dry run

Static Astro + strict TypeScript + Tailwind CSS; choose compatible stable versions after checking official documentation. Minimal JS and no UI framework unless justified. npm lockfile and supported Node LTS documented; avoid unnecessary packages. Suggested source structure: src/components, layouts, pages, content, styles; public/assets. Centralise design tokens and copy. Use semantic HTML, optimized responsive images, local assets and clear alt text. Build output dist/; static Cloudflare Pages-compatible (verify current hosting requirements before any future deployment). No server adapter for static output, no live forms or database.

## Local development on Flagstone
Run in a dedicated checkout; never overwrite other projects. Inspect available ports and existing services.
After implementation:
- npm ci (or npm install for the first lockfile creation)
- npm run dev -- --host 0.0.0.0 --port 4321 (choose a free port)
- npm run build
- npm run preview -- --host 0.0.0.0 --port 4174 (prefer 4174 to avoid conflict with other sites)
- Verify via localhost and another authorised LAN device; use http://flagstone:4174 only if hostname resolves and port is confirmed, otherwise report actual LAN hostname/IP and port.
- Bind only to a trusted LAN; restrict firewall scope; no router forwarding, public tunnel or DNS changes. If network restrictions prevent testing, report them. Keep the user informed of actual start/stop commands and process location.
- Save test screenshots in docs/qa/ or an ignored artifacts folder with report. Use a development branch; no deployment or public hosting without approval.

For local enquiry form, validate and show “Preview only — no message sent.” Do not store submissions or send data. Use mock data only. Future live form requires chosen provider, privacy review, server-side validation, abuse prevention, data minimisation and approval. No secrets in Git. No tracking by default.

References: https://docs.astro.build/ ; https://tailwindcss.com/docs ; https://developers.cloudflare.com/pages/ ; https://playwright.dev/docs/intro
