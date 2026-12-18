# danielelolli.it

[![Release](https://github.com/danielelolli-site/danielelolli-site.github.io/actions/workflows/release.yml/badge.svg)](https://github.com/danielelolli-site/danielelolli-site.github.io/actions/workflows/release.yml)

Source of the personal website [www.danielelolli.it](https://www.danielelolli.it/), published with **GitHub Pages**.

## Repository & Branching

- **Repository:** [danielelolli-site/danielelolli-site.github.io](https://github.com/danielelolli-site/danielelolli-site.github.io)
- **Main branch:** [`main`](https://github.com/danielelolli-site/danielelolli-site.github.io/tree/main) holds the readable source of the site. Changes reach it through pull requests.
- **Versions:** every published version is a [release](https://github.com/danielelolli-site/danielelolli-site.github.io/releases) with its tag (`v1.0.0`, `v1.1.0`, …).

## Publishing

The site is published only by a release, through the [Release workflow](.github/workflows/release.yml):

1. **Actions → Release → Run workflow**, enter the release name (for example `v1.2.1`) and start it. A release created from the Releases page works too.
2. The workflow copies the site without dotfiles, `README.md` and the Sass sources, minifies the HTML and CSS, attaches the result to the release as a zip and deploys it to GitHub Pages.

Pushing to `main` does not change the live site. The custom domain `www.danielelolli.it` is set in **Settings → Pages**.

## Branch Maintenance & Historical Records

> [!NOTE]
> The `production-2026` branch published the site until December 2026. It and the other old branches are kept only as historical records: their content is in `main` and in the releases.

## Credits & Attributions

- **Theme:** Identity by [HTML5 UP](https://html5up.net), free for personal and commercial use under the [CCA 3.0 license](https://html5up.net/license).
- **Icons:** [Font Awesome Free](https://fontawesome.com) 7.3.1 ([license](https://fontawesome.com/license/free)).
- **Font:** [Source Sans 3](https://fonts.google.com/specimen/Source+Sans+3) via Google Fonts (SIL Open Font License).
- **Photography:** Basketball photo by Abhishek Chandra via [Unsplash](https://unsplash.com/it/foto/fotografia-di-pallacanestro-kXJksx1kdJ0).

---
*Copyright © Daniele Lolli (UncleDan).*
