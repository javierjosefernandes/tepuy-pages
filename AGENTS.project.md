# Tepuy Pages project instructions

## Planning

Use `tepuy-pages` in Planning. Follow Planning’s `docs/agents/issue-tracker.md`. Keep specs and ADRs here. Put `Planning: tepuy-pages#<number>` in the landing commit, including squash merges.

Factory handles status and follow-ups for its jobs. For direct work, file concrete follow-ups with `capture-issue` from this checkout.

## Pages

Check local links after changing a page or moving an asset. Leave publication to the configured workflow.

Factory checks the home page and the privacy, support and roadmap sections. Each section must redirect to its English page and provide a working English fallback link. Keep nonempty translations for de, en, es, fr, it, nl and pt-PT with matching HTML language tags. Local links and fragments must resolve, including links on new pages.

When adding a language or changing a default destination, update the expected routes in Factory’s `integrations/checks/pages-links.py` and its fixtures in the same rollout.

## Risky areas

- Check privacy, support and store claims against the approved product information in each affected language. Review previews with synthetic data. Check what external embeds and analytics disclose.
- For navigation and publishing changes, verify language links, redirects, canonical URLs and the English fallback. Check HTML escaping with punctuation in translated content and links.
