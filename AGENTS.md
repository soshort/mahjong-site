# Mazhobe Mahjong · GitHub Pages

Read `../mahjong/.agents/mahjong.md` for shared project agreements and skill
routing. Follow the site's publishing notes in `store-growth-plan.md` when
available. Answer in Russian. Use English for instructions, Russian for
comments and commit subjects, and the existing `site` scope for site commits.

**Pushing publishes the site.** Wait for explicit approval to publish.
Keep domain, verification files, app-ads.txt and the Play policy URLs intact.
Check privacy and deletion claims against the actual clients and server.

## Editing and checking

- Start at `_src/build.py`. Change templates there and translations in
  `_src/i18n/<code>.json`. English at the root and Russian under `ru/` are
  originals. Keep all 22 languages aligned with in-game names and Play texts.
  Use native language names without flags. Check how long labels fit.
- Edit `privacy.html`, `delete.html` and their Russian counterparts by hand.
  Other locales link to English. The builder stamps asset versions in these
  four pages. Keep their paths stable.
- Run `python3 _src/build.py` here after template, locale, CSS or JS changes.
  Review generated home and how-to pages, cache hashes, hreflang links and
  sitemap.xml. Check mobile and wide layouts and interactive layers for visual
  changes. For a site audit apply the shared ledger to site commits and use
  these checks. Game or Go tests apply when those projects also change.
- Use `--assets` or `--icons` in separate runs only when refreshing media.
  Check inputs first, including local trailer and raw screenshots for assets.
  The builder reads the sibling game checkout. Follow its AGENTS.md before
  changing the clients or generating game assets. Check licenses for web use.
