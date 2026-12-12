# Visual design system

The exact original core palette is mandatory unless the user approves a change.

| Token | Hex | Role |
| --- | --- | --- |
| Midnight | #0B1423 | hero, dark surface |
| Slate blue | #233B50 | secondary surfaces, linework |
| Scientific blue | #77B6CD | accents, scientific motifs |
| Ice blue | #D7E8ED | primary CTA on dark, light section |
| Off-white | #F5F6F8 | main light background |

Original supporting colours: #142235 card surface, #334155 border, #BAC7D8 muted dark-surface text, #8CBED1 icon/eyebrow, #BAE5F1 wave nodes, #FFFFFF hero heading, #64748B outline. On light surfaces use midnight/slate for text; never use low-contrast cyan as body text. Test contrast.

## Proposed implementation tokens
Typography (not previously fixed): Manrope or a similarly refined sans for headings, Inter or system sans for body. Prefer self-hosted licensed WOFF2, minimal weights, system fallback; verify license and avoid external font requests. Headline clamp(2.5rem, 5.5vw, 5rem), line-height 1.05–1.12; H2 2–3rem fluid; body 1–1.125rem, 1.6 line-height. Eyebrow small uppercase, tracked. Use sentence case except eyebrow.

Spacing: 4px base; 8, 12, 16, 24, 32, 48, 64, 96, 128px. Max content width 1240px, generous gutters 20–64px. Text measure 60–72 characters. Buttons 48–52px high, small radius 6–8px. Cards 12px radius, fine borders, no heavy shadows. Focus ring 2–3px with offset and contrast. Prefer editorial asymmetry and clear hierarchy over uniform grids.

Dark hero uses wave lines and five luminous nodes; reproduce SVG motif as a responsive decorative asset, aria-hidden. Use six concise tile labels: Science & Engineering; AI & Technology; Clinical Innovation; Legal & Ethics; Research & Validation; Commercialisation. Suggested icons: atom, brain-circuit, stethoscope, scale, flask-conical, chart-no-axes-combined (Lucide or equivalent licensed icons). Primary button ice blue with midnight text, secondary transparent with border. Subtle hover and reveal motion 150–250ms; no scroll hijacking, honour reduced motion.

Imagery: scientific X-ray/tomography, precision CAD engineering, clinical research instrumentation, computational networks. Avoid generic handshakes and invented clinical/research evidence. Reference SVGs are stylised illustrative concepts; if photos are used, obtain approved licensed sources, record provenance and label illustrative imagery appropriately. No fake logos or portraits.
