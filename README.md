# Shopify sections

[![Theme Check](https://github.com/bhlabsglobal/shopify-sections/actions/workflows/theme-check.yml/badge.svg)](https://github.com/bhlabsglobal/shopify-sections/actions/workflows/theme-check.yml)

Drop-in Online Store 2.0 sections for Horizon, Dawn and other Shopify themes.

Each section is one Liquid file. The merchant edits everything in the theme editor (text, layout, colors, spacing, order of blocks), nothing is hard-coded. No app, no build step, and no storefront JavaScript where plain HTML does the job. Every file passes [Theme Check](https://shopify.dev/docs/storefronts/themes/tools/theme-check) with no offenses, checked on every push.

| Section | What it does | File |
|---|---|---|
| [FAQ](#faq) | Accessible accordion with optional FAQPage structured data | [`sections/faq.liquid`](sections/faq.liquid) |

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

## License

[MIT](LICENSE). Made by Blaz Dakic, [BH Labs Global](https://bhlabsglobal.com).
