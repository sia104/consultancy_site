# Testing strategy

Use Playwright Chromium, Firefox, WebKit, plus Edge channel if installed. Viewports: 320×568, 375×812, 390×844, 430×932, 768×1024, 1024×768, 1280×800, 1440×900, 1920×1080, 2560×1440. Include mobile landscape, touch, reduced motion and keyboard-only tests. Test every route at a representative desktop/mobile size; homepage and navigation across all viewports. Capture full-page screenshots and key interactions at desktop/tablet/mobile. Inspect for clipped text, overflow, overlaps, contrast and awkward spacing. Compare to docs/references SVGs; record intentional differences. Test real devices if available; otherwise explicitly mark untested. Edge/Chrome engine compatibility is not a guarantee.

Automate internal links, menu open/close/Escape/focus, form validation/preview status, no accidental network submission, no JS exceptions and HTTP success. Run axe on representative pages, inspect keyboard order and accessible names, test 200% zoom and 320px reflow manually. Verify titles/descriptions, canonical strategy (no fake production domain), metadata and 404. Keep preview noindex until launch settings reviewed.

Run npm build/check/test and Lighthouse against production preview. Record actual commands, version, results, screenshot locations, known failures, accessibility limitations. Repeat after fixes. Never invent pass results.
