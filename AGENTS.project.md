# Tepuy Pages project instructions

## Planning

Use `tepuy-pages` in Planning. Follow Planning’s `docs/agents/issue-tracker.md`. Keep specs and ADRs here. Put `Planning: tepuy-pages#<number>` in the landing commit, including squash merges.

File concrete follow-ups with `capture-issue` from this checkout.

## Pages

After changing a page or moving an asset, check the home page and the privacy, support and roadmap sections locally. Leave publication to the configured workflow.

Each section must redirect to its English page and provide a working English fallback link. Keep nonempty translations for de, en, es, fr, it, nl and pt-PT with matching HTML language tags. Local links and fragments must resolve, including links on new pages.

When adding a language or changing a default destination, update these instructions and verify every affected route.

## Risky areas

- Check privacy, support and store claims against the approved product information in each affected language. Review previews with synthetic data. Check what external embeds and analytics disclose.
- For navigation and publishing changes, verify language links, redirects, canonical URLs and the English fallback. Check HTML escaping with punctuation in translated content and links.
