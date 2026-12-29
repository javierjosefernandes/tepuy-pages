# Tepuy Pages project instructions

## Site structure

Edit the tracked HTML in place. Start at `index.html`. Each of `privacy/`, `support/` and `roadmap/` has a section index and a page for each language. Keep HTML language tags consistent with the directory. Preserve the English redirect and a visible fallback link that works without scripts.

## Direct work checks

- Check the home page and each section locally after changing a page or moving an asset. Inspect links and fragments in the rendered HTML, including new pages. Resolve relative paths from the referring page.
- Check the three section indexes and all 21 translations for `de`, `en`, `es`, `fr`, `it`, `nl` and `pt-PT`. Verify nonempty text and correct language tags. For a locale or default destination change, update this matrix and verify every affected route.
- Leave publication to the configured workflow. Keep screenshots and local test output outside the site.

## Risky areas

- Verify privacy, support and store claims against approved product information in each affected language. Check what external embeds and analytics disclose. Use synthetic examples only.
- Exercise navigation, canonical URLs, language switches, redirects and fallback links. Check translated punctuation, escaping and missing anchors before publishing.
