# Attic Design

[View the portfolio](https://jlovell.github.io/attic-design/)

A three-page interior design portfolio built with HTML and CSS. The site serves its own images and fonts. Inquiries open the visitor’s email app. There are no scripts, tracking pixels, forms, or accounts.

## Edit the site

| Content | File |
| --- | --- |
| Home and the two room renderings | [docs/index.html](docs/index.html) |
| About | [docs/about/index.html](docs/about/index.html) |
| Contact | [docs/contact/index.html](docs/contact/index.html) |
| Colors, typography and layout | [docs/assets/site.css](docs/assets/site.css) |

Each room has a full-size WebP and three smaller exports in `docs/assets/images/`. When replacing a rendering, update all four sizes or revise its `srcset` on both pages that use it.

The header and footer appear in all three files. When changing the studio email address, update the inquiry links in each file. Keep navigation and asset paths relative so the same pages work under a project path or a custom domain. The original `/home` address redirects to the homepage.

## Preview and publish

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1 --directory docs` and visit [the local preview](http://127.0.0.1:8000/). No build or package installation is required.

GitHub Pages publishes the `docs` directory on `main`. The canonical URLs and sitemap refer to atticdesign.co. Configure a custom domain only in the repository’s Pages settings when ready to switch.

## Credits

Site text, branding and room renderings © Attic Design. The self-hosted typefaces are [Cormorant Garamond](docs/assets/fonts/cormorant-garamond-OFL.txt) and [EB Garamond](docs/assets/fonts/eb-garamond-OFL.txt), distributed under the SIL Open Font License 1.1.
