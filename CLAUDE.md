# Claude Code — implementation brief

Act as a senior frontend designer, UX engineer and Astro/TypeScript developer. Build a beautiful, distinctive, responsive consultancy website on Flagstone for local review only. This is a multidisciplinary product innovation consultancy, not a generic management consultancy.

## Read before coding
Read all Markdown under docs/ and inspect every SVG under docs/references/. Start with business-context.md, website-specification.md, website-content.md, design-system.md and quality-acceptance-criteria.md. The SVGs are design references, not website source or screenshots of an existing site. Preserve the exact palette and the core visual direction, improve the composition thoughtfully, and do not merely embed mockups as page images.

## Workflow
1. Inspect git status, existing files, Node/npm versions, operating environment, available ports and Claude skills. Preserve existing work. Report the plan and gaps briefly, then proceed with the local build.
2. Use the official frontend-design skill if available; follow docs/skills-and-tooling.md. Use the project-local website-quality skill. Avoid unnecessary dependencies and do not install untrusted plugins.
3. Build a static-first Astro + strict TypeScript + Tailwind site, using current mutually compatible stable versions and a lockfile. Use semantic HTML and reusable components; minimal client JS. Implement the information architecture and copy in the docs, keeping placeholders in a central content config. No invented claims or credentials.
4. Create a premium, editorial, scientific visual language: midnight hero, flowing wave/node motif, precise typography, generous whitespace, selective cyan, deliberate hierarchy, light content sections and purposeful imagery. Avoid generic startup layouts, gradient overload, excessive cards, generic stock imagery and decorative motion. Use responsive layout rather than scaling a desktop page.
5. Implement navigation, accessible mobile menu, internal links, local enquiry demo with validation and explicit non-delivery state, SEO metadata, sitemap strategy, 404 and privacy placeholder. No live collection or backend until approved.
6. Use Playwright screenshots and tests at all required viewports, Chromium/Firefox/WebKit, accessibility checks, Lighthouse and manual visual review. Iterate, not just generate once. Record results honestly, including untested real devices and unresolved defects.
7. Run on Flagstone using the instructions in docs/technical-specification.md. Prefer port 4174 for preview to avoid existing projects; verify availability and use a different free port if needed. Give the user the actual working LAN URL, commands and screenshot paths. Never expose to public internet.
8. Commit local implementation in a separate development branch, preserving this brief. Do not merge or push implementation to the approved branch without user review. No Cloudflare deployment, DNS change, public publishing, paid services, or external integrations until explicit approval.

## Done means
A local production build works, cross-platform tests are documented, screenshots are saved, links and keyboard navigation work, design is polished, and the user can review on Flagstone. Acknowledge anything not verified. The brief itself is not authorization to publish.
