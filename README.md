# Shopify sections

[![Theme Check](https://github.com/bhlabsglobal/shopify-sections/actions/workflows/theme-check.yml/badge.svg)](https://github.com/bhlabsglobal/shopify-sections/actions/workflows/theme-check.yml)

Drop-in Online Store 2.0 sections for Horizon, Dawn and other Shopify themes.

Each section is one Liquid file. The merchant edits everything in the theme editor (text, layout, colors, spacing, order of blocks), nothing is hard-coded. No app, no build step, and no storefront JavaScript where plain HTML does the job. Every file passes [Theme Check](https://shopify.dev/docs/storefronts/themes/tools/theme-check) with no offenses, checked on every push.

| Section | What it does | File |
|---|---|---|
| [FAQ](#faq) | Accessible accordion with optional FAQPage structured data | [`sections/faq.liquid`](sections/faq.liquid) |
| [Product cards](#product-cards) | Products from a collection with quick add, sale badges and a mobile swipe row | [`sections/product-cards.liquid`](sections/product-cards.liquid) |

**Demo store:** [bh-labs-demo.myshopify.com](https://bh-labs-demo.myshopify.com), password `rewhug` (a Shopify development store is always password protected; this password is for the demo only). Horizon 4.5 with these sections on the home page.  
**Designs (Figma):** [BH Labs – Shopify sections](https://www.figma.com/design/T5X67HQBeY0rrwVOhhzUeO/BH-Labs-%E2%80%93-Shopify-sections?node-id=4-2) (desktop, mobile, editor settings and components for each section)

## Install

1. Copy the file into your theme's `sections/` folder:
   - in the admin: **Online Store → Themes → ⋯ → Edit code → sections → Add a new section**, name it `faq` and paste the file, or
   - with Shopify CLI, on a development or unpublished theme: copy the file into `sections/` and run `shopify theme push --only sections/faq.liquid`.
2. Open the theme editor, click **Add section** and pick **FAQ**. It starts with four example questions.

The sections use only the theme's own fonts, `h2` styles and `.button` class, so they take on the look of the theme they are installed in.

## FAQ

Questions are blocks, so the merchant can add, reorder and hide them. Settings live on the section; a question has only two fields.

![FAQ section in the Shopify theme editor, desktop preview](docs/faq/editor-desktop.jpg)

![FAQ section in the Shopify theme editor, mobile preview](docs/faq/editor-mobile.jpg)

**Section settings**

| Setting | Type | Default |
|---|---|---|
| Caption, Heading | text | Help centre, Frequently asked questions |
| Heading level | H1 / H2 / H3 | H2 (size stays the same) |
| Text | rich text | short intro |
| Button label, Button link | text, URL | Contact us, empty (the button shows when both are set) |
| Layout | Heading left / Stacked | Heading left (always stacked on mobile) |
| Icon | Plus / Chevron | Plus |
| Open the first question | checkbox | on |
| Allow several answers open at once | checkbox | off |
| Add FAQ structured data (JSON-LD) | checkbox | on |
| Background, Text | color | empty = theme colors |
| Top, Bottom padding | 0–160 px | 64 px (75% of the value on mobile) |

**Block: Question** – Question (text), Answer (rich text). Up to 30 per section.

**How it works**

- Built on native `<details>` and `<summary>`: keyboard support is built in, answers stay in the HTML when closed, and there is no storefront JavaScript. How screen readers announce `<summary>` varies by browser ([Scott O'Hara's tests](https://www.scottohara.me/blog/2022/09/12/details-summary.html)).
- Width and side margins follow the theme. In Horizon the section uses the theme's page width and margins, so it lines up with the header and footer; in other themes it falls back to 1200 px with 20 / 40 px margins.
- Smooth open and close in CSS only: browsers with `interpolate-size` animate the height, others open instantly with a short fade. Off when the visitor prefers reduced motion.
- "One answer open at a time" is the `name` attribute on `<details>` ([exclusive accordion](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details#name)): Chrome 120+, Safari 17.2+, Firefox 130+. Older browsers simply allow several open.
- Structured data is built from the same blocks with the `json` filter, so quotes and HTML in answers can't break it. Empty questions are skipped.
- In the theme editor only, a short script opens a question when its block is selected in the sidebar.
- With no questions, the section renders nothing on the storefront and shows a hint in the theme editor.

**About structured data:** the markup is valid [FAQPage](https://schema.org/FAQPage) schema (0 errors on [validator.schema.org](https://validator.schema.org)). Google no longer shows FAQ rich results: they stopped on 7 May 2026 ([Google Search changelog](https://developers.google.com/search/updates)). Other search engines and AI tools may still read the markup, so it stays as an option. Turn it on for one FAQ section per page so the same questions aren't marked up twice (some SEO apps add their own FAQ markup, check before using both). If the questions have no answers yet, no markup is output.

**Design decisions**

- Questions are `<summary>` elements, not headings. A heading inside `<summary>` is announced inconsistently, so screen reader users move between questions with the Tab key instead of heading navigation.
- Two color pickers (Background, Text) instead of a color scheme setting: Horizon 4.5 has no color schemes, and the pickers work in every theme. Check the contrast if you set only one of them.
- Labels in the theme editor are in English and not translation keys, so the section stays a single file you can paste in.

**Tested in:** Horizon 4.5.0 on the demo store (desktop and mobile, theme editor and storefront). Dawn: Theme Check only.

## Product cards

Pick a collection and the cards do the rest: image (and a second image on hover), title, price, badges and an add button. No blocks, so the merchant has one place to change things.

![Product cards section in the Shopify theme editor, desktop preview](docs/product-cards/editor-desktop.jpg)

![Product cards section in the Shopify theme editor, mobile preview with the swipe row](docs/product-cards/editor-mobile.jpg)

**Section settings**

| Setting | Type | Default |
|---|---|---|
| Caption, Heading | text | New in, Best sellers this week |
| Heading level | H1 / H2 / H3 | H2 (product titles use the next level) |
| Collection | collection | empty (the theme editor shows four placeholder cards) |
| Products to show | 2–12 | 8 |
| "View all" link | text | View all (links to the collection; empty hides it) |
| Columns on desktop | 2–5 | 4 (3 at most on tablets) |
| Mobile layout | Swipe / Two columns | Swipe |
| Image ratio | Portrait 3:4 / Square / Landscape 4:3 | Portrait |
| Show second image on hover | checkbox | on |
| Show vendor | checkbox | off |
| Sale badge | Off / Text only / With percentage | With percentage |
| Quick add | checkbox | on |
| Labels | text | Add to cart, Choose options, Added, View cart, Sold out, Sale, From |
| Background, Text | color | empty = theme colors |
| Top, Bottom padding | 0–160 px | 64 px (75% of the value on mobile) |

**What the card shows**

| Product | Card |
|---|---|
| One variant | "Add to cart" button |
| One option (e.g. size or color) | The values as buttons, on hover or keyboard focus. On touch screens a + button opens them. Sold-out values are disabled. |
| Two or more options, or a subscription is required | "Choose options", a link to the product page |
| Sold out | "Sold out" badge, no button |
| Compare-at price higher than the price | Sale badge and the old price struck through |
| Metafield `custom.badge` set | Your own badge, e.g. "New" (create a single line text product metafield `custom.badge`) |

**How it works**

- Every add button is a real form posting to `/cart/add`. Without JavaScript it still works and opens the cart page.
- With JavaScript, one small script (only when Quick add is on) adds through the [Cart AJAX API](https://shopify.dev/docs/api/ajax/reference/cart) and sends Shopify's standard cart event. In Horizon this updates the cart count and the cart drawer, and opens the drawer when the theme setting for it is on, the same as the theme's own buttons.
- In every theme, the card then shows "Added · View cart", or the Cart API's message if something went wrong (announced to screen readers).
- The mobile swipe row is CSS scroll-snap, no slider library. The next card peeks in, and a progress bar under the row follows the scroll in browsers with scroll-driven animations.
- Add buttons line up at the bottom of the cards, also when a title wraps to two lines.
- Images have a fixed ratio, so the page doesn't jump while they load. They use `srcset`, and only the first row of a section near the top of the page loads eagerly.
- The title is the card's one link. The image link is skipped by the Tab key and screen readers, so each product is announced once.
- Width and side margins follow the theme, like the FAQ section.

**Tested in:** Horizon 4.5.0 on the demo store (theme editor and storefront, desktop and mobile; add with one variant, add a chosen color, error message, mobile swipe row). Dawn: Theme Check only.

## License

[MIT](LICENSE). Made by Blaz Dakic, [BH Labs Global](https://bhlabsglobal.com).
