# Shopify sections

[![Theme Check](https://github.com/bhlabsglobal/shopify-sections/actions/workflows/theme-check.yml/badge.svg)](https://github.com/bhlabsglobal/shopify-sections/actions/workflows/theme-check.yml)

Drop-in Online Store 2.0 sections for Horizon, Dawn and other Shopify themes.

Each section is one Liquid file. The merchant edits the content, layout, colors, spacing and customer-facing labels in the theme editor. No app, no build step, and no storefront JavaScript where plain HTML does the job. Every file passes [Theme Check](https://shopify.dev/docs/storefronts/themes/tools/theme-check) with no offenses, checked on every push.

| Section | What it does | File |
|---|---|---|
| [FAQ](#faq) | Accessible accordion with optional FAQPage structured data | [`sections/faq.liquid`](sections/faq.liquid) |
| [Product cards](#product-cards) | Products from a collection with quick add, sale badges and a mobile swipe row | [`sections/product-cards.liquid`](sections/product-cards.liquid) |
| [Comparison table](#comparison-table) | Up to four products side by side, with rows read from product metafields | [`sections/comparison-table.liquid`](sections/comparison-table.liquid) |
| [Product buy box](#product-buy-box) | The top of a product page: images, color and size, packs with savings, subscriptions, an add-on and one add button | [`sections/product-buy-box.liquid`](sections/product-buy-box.liquid) |
| [Feature callouts](#feature-callouts) | One product image with numbered points and a list that explains them | [`sections/feature-callouts.liquid`](sections/feature-callouts.liquid) |

**Demo store:** [bh-labs-demo.myshopify.com](https://bh-labs-demo.myshopify.com), password `rewhug` (a Shopify development store is always password protected; this password is for the demo only). Horizon 4.5 with the FAQ, product cards and comparison table on the home page, and the product buy box and feature callouts on the [product page](https://bh-labs-demo.myshopify.com/products/ridge-ski-socks).  
**Designs (Figma):** [BH Labs – Shopify sections](https://www.figma.com/design/T5X67HQBeY0rrwVOhhzUeO/BH-Labs-%E2%80%93-Shopify-sections?node-id=4-2) (desktop, mobile, editor settings and components for each section)

## Install

Work on a copy of your theme (**Online Store → Themes → ⋯ → Duplicate**), check it, then publish.

1. Copy the section file into the theme's `sections/` folder:
   - in the admin: **⋯ → Edit code → sections → Add a new section**, give it the file's name (e.g. `product-cards`) and paste the file, or
   - with Shopify CLI: copy the file into `sections/` and run `shopify theme push --only sections/<name>.liquid` on an unpublished theme.
2. Open the theme editor, click **Add section** and pick the section by name.

The sections take the theme's fonts, text color and heading styles. In Horizon they follow the theme's page width; in other themes they are up to 1200 px wide. So they look at home in the theme they are installed in. Details for each section are below.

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
- Structured data is built from the same blocks with the `json` filter, so quotes and HTML in answers can't break it.
- A block with an empty question or an empty answer is left out of the storefront and the markup. The theme editor still shows it, so it can be filled in.
- In the theme editor only, a short script opens a question when its block is selected in the sidebar.
- With no questions, the section renders nothing on the storefront and shows a hint in the theme editor.

**About structured data:** the markup is valid [FAQPage](https://schema.org/FAQPage) schema (0 errors on [validator.schema.org](https://validator.schema.org)). Google no longer shows FAQ rich results: they stopped on 7 May 2026 ([Google Search changelog](https://developers.google.com/search/updates)). Other search engines and AI tools may still read the markup, so it stays as an option. Turn it on for one FAQ section per page so the same questions aren't marked up twice (some SEO apps add their own FAQ markup, check before using both). If the questions have no answers yet, no markup is output.

**Design decisions**

- Questions are `<summary>` elements, not headings. A heading inside `<summary>` is announced inconsistently, so screen reader users move between questions with the Tab key instead of heading navigation.
- Two color pickers (Background, Text) instead of a color scheme setting: Horizon 4.5 has no color schemes, and the pickers work in every theme. Check the contrast if you set only one of them (the Text setting says so too).
- In the side-by-side layout the button sits under the intro on the left, but in the HTML it comes after the questions. Keyboard and screen reader users reach "Contact us" after the answers, which is the order the content is meant to be read in.
- Labels in the theme editor are in English and not translation keys, so the section stays a single file you can paste in.
- The button has both the `button` and `btn` classes, so it takes the theme's own button style: `button` in Horizon, Dawn and Prestige, `btn` in Impulse and Symmetry.

**Tested in:** Horizon 4.5.0 on the demo store (desktop and mobile, theme editor and storefront, keyboard, right-to-left text, the accessibility tree in Chrome). Dawn 16.2.0 on an unpublished theme of the demo store: layout, text sizes, the button and a dark Background and Text. Impulse 10.0.0, Prestige 11.4.2 and Symmetry 8.3.2: layout, open / close and the button on the theme preview, desktop and mobile (see [Paid themes](#paid-themes)). Not tested yet: a real touch device and screen readers.

## Product cards

Pick a collection and the cards do the rest: image (and a second image on hover), title, price, badges and an add button. No blocks, so the merchant has one place to change things.

![Product cards section in the Shopify theme editor, desktop preview with the color values open on hover](docs/product-cards/editor-desktop.jpg)

![Product cards section in the Shopify theme editor, mobile preview with the swipe row](docs/product-cards/editor-mobile.jpg)

**Section settings**

| Setting | Type | Default |
|---|---|---|
| Caption, Heading | text | Trending now, Best sellers this week |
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
| Labels | text | Add to cart, Choose options, Added, View cart, network error message, Sold out, Sale, From, and four screen-reader labels (Sale price, Regular price, Unit price, per) |
| Background, Text | color | empty = theme colors |
| Top, Bottom padding | 0–160 px | 64 px (75% of the value on mobile) |

**What the card shows**

| Product | Card |
|---|---|
| One variant | "Add to cart" button |
| One option (e.g. size or color) | The values as buttons, on hover or keyboard focus (Esc hides them). On touch screens a + button opens them; × or a tap outside the card closes them. Sold-out values are disabled. |
| Two or more options, or the product has subscriptions | "Choose options", a link to the product page (where the subscription choice is) |
| Sold out | "Sold out" badge, no button |
| Compare-at price higher than the price | Sale badge and the old price struck through, both from the first available variant. When the variants have different prices, the card shows "From" the lowest price, and the Sale badge (without a percentage) only when a variant at that lowest price is on sale. |
| Unit price set (e.g. €2 / 100 ml) | The unit price under the price (not shown when the variants have different prices) |
| Metafield `custom.badge` set | Your own badge, e.g. "New" (create a single line text product metafield `custom.badge`) |

**How it works**

- Every add button is a real form posting to `/cart/add`. Without JavaScript it still works and opens the cart page.
- With JavaScript, a small script (in the section's `{% javascript %}` tag, which Shopify bundles once per page) adds through the [Cart AJAX API](https://shopify.dev/docs/api/ajax/reference/cart) and, when the theme loads Shopify's standard events library (Horizon and Dawn do), sends the standard [cart events](https://shopify.dev/docs/api/storefront-events-and-actions/events/cart-lines-update): `shopify:cart:lines-update` with `userErrors` when the cart declines the add, and `shopify:cart:error` when the request fails.
- The card then shows "Added · View cart", or the error message, in a `role="status"` element. The element stays in the accessibility tree while it is empty (a live region has to exist before its text changes), so screen readers can announce the message. One line is reserved, so "Added · View cart" doesn't move the card; a longer error message can add a line. The error has its own light background, so it is readable on any section color. When the theme opens its own cart drawer after the add (Horizon, Dawn), the drawer is the confirmation and gets focus; the card message is then not announced.
- After a successful add the card sends a `product-cards:added` event with `variantId`, `quantity` and the new `cart` (the shape of the Cart AJAX API's `cart.js`). No theme listens to it on its own; it is a hook for a few lines of your own code or an app.
- When a variant has a minimum quantity, quick add adds that minimum (not tested: minimums need B2B catalogs, a Shopify Plus feature). Without JavaScript, the option value buttons add one, and the cart applies its own rules.
- The mobile swipe row is CSS scroll-snap, no slider library. The next card peeks in, and a progress bar under the row follows the scroll in browsers with scroll-driven animations.
- Add buttons line up at the bottom of the cards, also when a title wraps to two lines.
- The option values sit over the image and scroll when there are many of them, so a card never changes height when they open.
- A product without an image shows a placeholder on a light tint of the text color.
- Images have a fixed ratio, so the page doesn't jump while they load. They use `srcset`, and only the first images of a section near the top of the page load eagerly.
- The title is the card's one link. The image link is skipped by the Tab key and screen readers, so each product is announced once. The add button and the "Choose options" link are named with the product title too (e.g. "Add to cart The Complete Snowboard"), so they can be told apart in a screen reader's list of buttons. The option values come after the title in the HTML (CSS places them over the image), so keyboard and screen reader users meet the product first.
- Prices have hidden "Sale price" / "Regular price" labels for screen readers, since most of them don't announce struck-through text.
- The first card image gets `fetchpriority="high"` when the section is one of the first two on the page; it is often the largest image on mobile. The second (hover) image is never downloaded on touch screens.
- Text sizes are relative to the theme's body text (em, not rem), so they are right in themes that change the root font size, such as Dawn. Width and side margins follow the theme, like the FAQ section.

**Theme compatibility**

| Theme | Cards and add to cart | Cart count and drawer after quick add |
|---|---|---|
| Horizon 4.5 | ✓ | ✓ updated through the standard cart event, with the Drawer and the Page cart type. The drawer opens when the theme's "Open cart drawer" setting is on. |
| Dawn 16.2 | ✓ | ✓ Notification and Drawer cart types: Dawn's own notification or drawer opens. Page cart type: the header count updates. On the cart page, the cart list updates (Dawn's cart update event). |
| Impulse 10.0 | Preview test, not installed ([why](#paid-themes)) | ✓ the drawer updates right away through the theme's `cart:build` event |
| Prestige 11.4 | Preview test, not installed | ✓ updated through the theme's `cart:refresh` event, sent on the `<html>` element so it also reaches listeners there |
| Symmetry 8.3 | Preview test, not installed | ✓ updated through `on:cart:change`, the event the theme sends after its own cart changes. Its `dispatch:cart-drawer:refresh` event updates the drawer but not the header count, so it isn't used. |
| Other themes, including themes built on Horizon or Dawn | Expected to work, not tested | Updated if the theme listens to Shopify's standard cart events, to one of the events above, or to `product-cards:added`; otherwise after the next page load. The card always shows "Added · View cart". |

The theme events above were found in each theme's own JavaScript and are sent only in themes without Shopify's standard cart events.

**Browser support:** current Chrome, Edge, Firefox and Safari. The swipe progress bar needs scroll-driven animations (Chrome 115+, Safari 26+, Firefox 159+) and is hidden elsewhere. Without JavaScript, every add button still works as a normal form.

**Tested in:**
- Horizon 4.5.0 on the demo store: theme editor and storefront, desktop and mobile. Add with one variant, add a chosen color, a declined add and a network error (message and cart events), Esc and the touch + / × logic, keyboard order, mobile swipe row, quick add right after adding the section in the theme editor, the Drawer and Page cart types.
- Horizon, also: two options (link to the product page), unit price, a product without an image, 12 option values on a narrow card, two columns and swipe on mobile, two sections on one page, an empty collection (placeholders in the theme editor, nothing on the storefront), right-to-left text, the accessibility tree in Chrome.
- Dawn 16.2.0 on an unpublished theme of the demo store: add with one variant and from the option values, the Notification, Drawer (also from an empty cart) and Page cart types, the section on the cart page, placeholder color, a dark Background and Text.
- Impulse 10.0.0, Prestige 11.4.2 and Symmetry 8.3.2 on the theme preview (see [Paid themes](#paid-themes)): layout, text sizes and hover values on desktop, swipe row on mobile, add to cart and the theme's cart count / drawer afterwards. These are preview tests, not installs.
- Not tested yet: a real touch device, screen readers (VoiceOver, NVDA), quantity rules (they need B2B catalogs, a Shopify Plus feature), the theme editor of the paid themes, other themes.

### Paid themes

Paid themes from the Theme Store can be tried for free, but a theme on trial can't have code added ([Shopify Help](https://help.shopify.com/en/manual/online-store/themes/adding-themes)), so the sections were not installed in them. Instead the sections were rendered on the demo store and placed into each theme's storefront preview, with their CSS and JavaScript. That shows how the theme's own styles (fonts, buttons, links, root font size) affect the sections and whether the theme's cart updates. It doesn't cover the theme editor. Impulse, Prestige and Symmetry were chosen as the most-used paid themes from three different developers ([StoreDetector](https://storedetector.com/shopify-themes), December 2026).

One fix came from this: Impulse styles every `button` with `display: inline-block`, which overrode the `hidden` attribute and showed the touch + button on desktop. The button is now hidden in the section's own CSS.

## Comparison table

Pick up to four products and add a row for each feature. A row reads one product metafield, so the values come from the product data the merchant already keeps in the admin: only the row labels are typed in the section, and the table can't go out of date when a product changes.

**Set up the data (no code)**

1. **Settings → Custom data → Products → Add definition**: e.g. "Flex", type Integer. Shopify shows its key under the name (`custom.flex`).
2. Fill the value in on each product (product page → Metafields).
3. In the theme editor, add a **Row** to the section: Label "Flex", Product metafield `custom.flex`, Text after the value "/ 10".

**Section settings**

| Setting | Type | Default |
|---|---|---|
| Caption, Heading | text | Find the right one, Compare products |
| Heading level | H1 / H2 / H3 | H2 (size stays the same) |
| Products | product list, up to 4 | empty (the theme editor shows three placeholder columns) |
| Show product images, Show price row, Show add to cart buttons | checkbox | on |
| Highlighted product, Highlight label | None / Product 1–4, text | None, Best seller |
| Show the "Show only differences" switch, Start with only differences | checkbox | on, off |
| Labels | text | Show only differences, Price, From, Add to cart, Choose options, Sold out, empty value (–) |
| Screen reader labels | text | Table name (used when the heading is empty), Yes, No, Sale price, Regular price, Unit price, per |
| Background, Text, Highlighted product background | color | empty = theme colors, a light tint of the text color |
| Top, Bottom padding | 0–160 px | 64 px (75% of the value on mobile) |

**Block: Row** – Label (text), Product metafield (`namespace.key`), Text after the value (optional, e.g. "/ 10" or "years"). Up to 20 per section.

**What a cell shows**

| Metafield type | Cell |
|---|---|
| True or false | A check or a cross icon, with "Yes" / "No" for screen readers |
| Single line text, number, dimension, weight, volume, rating, date, URL, product / collection / page / variant reference, list of single line text | The value from Shopify's [`metafield_text`](https://shopify.dev/docs/api/liquid/filters/metafield_text) filter, e.g. "159 cm", or "Intermediate and Advanced" for a list. HTML in a value is shown as text. |
| Multi-line text | The text, with its line breaks |
| Rich text | The text without formatting (`metafield_text` gives it "as simple text") |
| Money | The amount in the theme's price format, like the price row (e.g. €495,00) |
| Color | A small swatch and the color code (e.g. #8A5CF6) |
| Files, JSON, metaobjects, lists other than single line text | Left out: `metafield_text` gives a bare file URL or raw JSON, needs a field name for metaobjects, and doesn't support other lists. The cell shows the empty value, and the theme editor names the type in a hint. |
| No value | The empty value (– by default) |

**How it works**

- A real `<table>`: products are column headers (`<th scope="col">`), features are row headers (`<th scope="row">`), so screen readers can tell which feature and product a cell belongs to. The table and its scroll box are named by the section heading, or by the Table name setting when the heading is empty.
- "Show only differences" is a checkbox and one CSS rule (`:has()`): no JavaScript. It hides the feature rows where every product has the same value (the price row always stays), and it only appears when it would hide something and leave something, so never with one product. In browsers without `:has()` the switch is hidden and all rows stay visible.
- On narrow screens the table scrolls sideways inside its own box (160 px per product, 140 px for the feature column), and the box can be scrolled with the keyboard. The feature column stays fixed. A fixed column needs a solid background, so a few lines of JavaScript take it from the section's Background setting or, if that is empty, from the first solid background up the page (the theme's color scheme). On an image or gradient background, or without JavaScript, the feature column scrolls with the rest.
- Rows with no label, or where no product has a value, are left out on the storefront. The theme editor shows them with a hint: a key that isn't `namespace.key`, a metafield none of the products has, a type that can't be shown. With no rows left and the price row off, the section renders nothing on the storefront.
- Prices: price and compare-at price come from the same variant, with hidden "Sale price" / "Regular price" labels for screen readers. When the variants have different prices, the cell shows "From" the lowest price, without a sale price or unit price. The unit price shows when it is set.
- Add to cart is a plain form posting to `/cart/add` for products with one variant, so it works without JavaScript and opens the cart page. A theme or cart app that catches every add to cart form may open its cart drawer instead. Products with several variants or subscriptions link to the product page ("Choose options"); sold-out products say "Sold out". For adding without leaving the page, use the [Product cards](#product-cards) section.
- Product images are small (at most 240 px wide), square with the whole image visible, with `srcset` and a fixed ratio, so the page doesn't jump while they load. `sizes` follows the column width on desktop and mobile. They are decorative (`alt=""`) because the product title follows in the same header cell.
- The highlight label sits under the product title, so the images of all products stay on one line. It is an outlined pill, readable on any background.
- With the section's own Text color (e.g. a dark Background), the theme's buttons get an outline in that color, so their edge stays visible.
- Buttons and the checkbox are styled with two classes, so a theme stylesheet loaded later doesn't override their size. Table cells reset borders, so a theme's table grid doesn't show.

**Design decisions**

- Metafields, not text typed into blocks: the data lives with the product, is translated with the product, and is the same everywhere it is shown.
- Up to four products, in line with comparison tools in general ([Baymard](https://baymard.com/blog/provide-comparison-features): sites generally allow 3 to 5), and four columns still fit a desktop page next to the feature column. On mobile the table scrolls sideways.
- "Show only differences" instead of highlighting differences: Baymard's testing found removing identical rows the better option ([Baymard](https://baymard.com/blog/user-friendly-comparison-tools)). Product names don't stay fixed at the top while scrolling down: the table usually has a handful of rows, and a sticky header would conflict with the sideways scroll on mobile and with themes' sticky headers.
- No quick add with JavaScript: a comparison is usually the last step before the product page or the cart, and a plain form needs no theme-specific cart code.

**Tested in:**
- Horizon 4.5.0 on an unpublished copy of the demo theme: four products (one with several variants, one on sale, one highlighted), two products with the switch on and off, one sold-out product without a heading, an empty product list, rows with a single line text value containing `<b>` and quotes (shown as text), multi-line text with HTML, money, color, an integer with text after it, true / false, a list of single line text, a list of integers (hint), a dimension, a key without a namespace and a metafield that doesn't exist; a product with several prices ("From") and a sold-out gift card; the price row off with no rows left. Add to cart (cart page, count up by one), the fixed feature column while scrolling sideways in a 606 px wide window, a dark Background and Text, right-to-left text, keyboard order, the accessibility tree in Chrome.
- Dawn 16.2.0 on an unpublished theme: layout, text sizes, theme buttons and their keyboard focus ring, add to cart. Dark Background and Text: checked with the section's HTML, rendered by Shopify with three products, placed in a Dawn page.
- The theme editor's placeholders and hints were checked by rendering the editor-only branches on the storefront of a QA copy; the theme editor itself was opened, but its preview couldn't be checked visually in the test browser.
- Not tested yet: the paid themes, a real touch device, screen readers, a product with subscriptions (the code links it to the product page), files, JSON, metaobjects and rich text (left out or passed through `metafield_text` as documented, not tried).

## Product buy box

The part of a product page where the customer decides: images, color and size, "1 pair / 2 pairs / 3 pairs" with the saving on each, subscriptions, an add-on, and one button with the total. It can take the place of the theme's product section on a product template, or sell one product anywhere else (home page, landing page).

![Product buy box in the Shopify theme editor: images, colors, sizes, three packs with savings, an add-on and the buy button, with the blocks on the left and the settings on the right](docs/product-buy-box/editor-desktop.jpg)

![Product buy box in the Shopify theme editor, mobile preview](docs/product-buy-box/editor-mobile.jpg)

**Set up packs (no code)**

1. On the product, add an option, e.g. **Pack** with the values *1 pair*, *2 pairs*, *3 pairs*. Give each variant its price, and the packs a compare-at price (what the items cost one by one).
2. In the section, set **Option shown as offers** to `Pack`.
3. Add an **Offer** block for each value with its text: a note, what is included, how many items are in the pack.

Price and stock are the variant's own, so the page can't promise a price the cart doesn't charge. The saving comes from the variant's compare-at price, and the price of one item from **Items in the pack**, so check those two when you fill them in.

**One stock for all packs (optional).** By default every variant has its own stock, so "2 pairs" is counted separately from "1 pair". The section reads each variant's availability, so it also works when Shopify derives the packs' stock from the single item ([variant fixed bundles](https://shopify.dev/docs/apps/build/product-merchandising/bundles/add-variant-fixed-bundle)). Tested on the demo store: with 40 pairs in stock Shopify offers 20 packs of two and 13 packs of three, with one pair left both packs are sold out, and the cart counts the pairs across its lines. Before you use it in a client store:

- Only the app or script that made a bundle can change what is in it. If the merchant should manage it alone, start with the free [Shopify Bundles](https://help.shopify.com/en/manual/products/bundles/shopify-bundles) app; it makes a separate product, which is not tested with this section.
- With subscriptions, the subscription app must support bundles. If it doesn't, [Shopify removes the pack from the cart](https://shopify.dev/docs/apps/build/product-merchandising/bundles).
- Bundles can't be imported, exported, bulk edited or used in exchanges ([limits](https://help.shopify.com/en/manual/products/bundles/eligibility-and-considerations)).
- Linking through the Admin API sets the pack's price to the sum of its parts. Pass `priceInput: { calculation: NONE }` to keep the price you set.

**Section settings**

| Setting | Type | Default |
|---|---|---|
| Product | product | empty = the product of the page |
| Line under the title, Note under the price | text | empty |
| Heading level | H1 / H2 | H1 (size stays the same) |
| Option shown as offers, Heading above the offers | text | empty, Choose your pack |
| Image ratio | Same as the first image / Square / Portrait 3:4 | Same as the first image |
| Keep images in view while scrolling (desktop) | checkbox | on |
| Show the total on the button | checkbox | on |
| Note under the button | text | empty |
| Add Product structured data | checkbox | on (only on product pages) |
| Labels | text | Add to cart, Adding…, Added, View cart, error message, Sold out, Unavailable, Save, Minimum quantity:, Purchase options, One-time purchase |
| Screen reader labels | text | Sale price, Regular price, Unit price, Show image |
| Background, Text | color | empty = theme colors |
| Top, Bottom padding | 0–160 px | 40 px, 64 px (75% of the value on mobile) |

**Blocks**

| Block | Settings |
|---|---|
| Benefit | Text |
| Offer | Option value (as in the product), Short note, Included, Items in the pack, After the price of one item |
| Add-on product (up to 3) | Product, Short note |
| Assurance (up to 3) | Icon (Delivery / Returns / Guarantee), Text. A row right under the button, e.g. *30-day returns*. |
| Collapsible row (up to 8) | Heading, Text (rich text) |
| App blocks | e.g. the stars of a review app, shown under the title |

**How it works**

- Options are native radio buttons in a `<fieldset>`: arrow keys, focus and screen reader support come from the browser. A color with a [swatch](https://shopify.dev/docs/api/liquid/objects/swatch) on the product shows as a circle, every other value as a button.
- In a combined listing, a value that is another product is a link to that product's page, with the other choices kept (written from the docs, not tested: combined listings need Shopify Plus).
- A new choice is rendered by Shopify, not worked out in the browser: the section asks for itself with the chosen values ([Section Rendering API with `option_values`](https://shopify.dev/docs/storefronts/themes/product-merchandising/variants/support-high-variant-products)) and copies only what changed. It never loads all variants, so products with many variants work too.
- A value is crossed out when that exact combination can't be bought. It stays selectable, and the line under the button says why: sold out, or a combination that isn't offered.
- A click on the button right after a new choice waits for that choice, so the cart never gets the previous one. If the request fails, the previous choice comes back with a message.
- The same holds on a slow phone, where the page can be used before the section's script has run: the script picks up the choices made until then, and a click made after such a choice waits for it. With JavaScript turned off, the button adds the variant the page opened with.
- During an add the button stays busy, also when the customer makes a new choice.
- The product and the add-ons go to the cart in one request. If one of them is sold out or already in the cart up to its stock, Shopify adds nothing and its message is shown. Only with a minimum quantity above the stock does Shopify add what is left, and its message says so.
- Add-ons are never ticked in advance. An add-on that is sold out, needs a subscription or has a minimum quantity is hidden, and the theme editor says so.
- Subscriptions and other selling plans show on their own when the product has them, each with its price. The offer cards then show the price with the chosen plan. When a variant doesn't have the chosen plan, the section goes back to the one-time purchase.
- On a product page the URL follows the choice (`?variant=`), so a shared link opens the same one.
- Only the total with add-ons is added up in JavaScript, with the store's money format.
- Images are one swipe row with CSS scroll-snap. The chosen variant's image is first in the HTML and loads with high priority. Videos play in the browser's player (YouTube and Vimeo in theirs) and stop when they leave the view. 3D models show in `model-viewer`, without Shopify's extra buttons and AR.
- A benefit, assurance or row without a text is not shown to customers; the theme editor shows a hint in its place.
- The new price and stock are announced to screen readers through one status line.
- Text line item properties in the form (`properties[...]`, e.g. from an engraving app) go to the cart with the product. File uploads don't.
- The cart of the theme is refreshed in the same way as in [Product cards](#product-cards), where the paid themes were tested. One difference: in Dawn with the cart type "Page", the section goes to the cart page, like Dawn's own button. Other code can listen to `product-buy-box:change` and `product-buy-box:added`.

**Design decisions**

- Packs are variants, not a quantity with an automatic discount: a theme can't read the price after an automatic discount before the item is in the cart, so it would have to be typed by hand.
- No "Buy it now" button: it buys only the main product and would drop the add-on.
- No quantity field: the packs are the quantity, and the cart can change it. A minimum quantity (B2B) is sent and shown.
- "Included" is text. The section doesn't add free gifts to the cart: pack them with the variant, or use a Shopify discount.
- Option values are radio buttons, not dropdowns, so price and stock of every offer are visible without a click.

**Not included** (the theme's own product section may have them): product description (put it in a collapsible row), quantity field, "Buy it now", pickup availability, payment terms, the recipient form for gift cards, volume pricing.

**Tested in:**

- Horizon 4.5.0, unpublished theme on the demo store: 35 variants with three options, swatches, sold-out and missing combinations, packs with separate and with shared stock, optional subscriptions, sale price, one-variant and sold-out products, add-on, a fast click after a new choice, a choice and a click before the section's script has loaded, a new choice during an add, a double click, not enough stock, a failed request, a video and a 3D model (desktop), two sections on one page, a page that isn't a product page, dark colors, 390 px wide, right-to-left, keyboard, the theme editor.
- Dawn 16.2.0, unpublished theme on the demo store: layout, a dark background, a new choice, and adding a pack with an add-on with the cart as notification, drawer and page.
- Not tested yet: combined listings, products that need a subscription, minimum quantities (B2B), YouTube and Vimeo videos, products with more than 250 variants, app blocks, stores with several currencies, other themes, a real touch device and screen readers.

## Feature callouts

One image with up to six numbered points, and an ordered list that explains them.

![Feature callouts in the Shopify theme editor: a sock with five numbered points on a dark background and the list that explains them](docs/feature-callouts/editor-desktop.jpg)

**Section settings**

| Setting | Type | Default |
|---|---|---|
| Image | image | empty (placeholder in the theme editor) |
| Largest image width | 240–720 px | 560 px |
| Image position on desktop | First / Second | First (on mobile always above the list) |
| Heading, Text | text, rich text | What makes it different, empty |
| Heading level | H1 / H2 / H3 | H2 (the points use the next level) |
| Background, Text | color | empty = theme colors |
| Top, Bottom padding | 0–160 px | 64 px (75% of the value on mobile) |

**Block: Point** – Title (text), Text (rich text), Position from the left and from the top (% of the image). Up to 6 per section. A point without a title is left out, and the others are numbered without a gap. Without a single titled point the whole section is hidden on the storefront.

**How it works**

- The numbers on the image are decoration (`aria-hidden`); the list carries the content, so it reads the same on a phone, in a screen reader and without the image.
- The image is never cropped, so the points stay in place at every size. A point at the very edge is kept inside the image.
- No JavaScript.

**Tested in:** Horizon 4.5.0 on an unpublished theme of the demo store (desktop, 390 px wide, right-to-left, with and without an image). Dawn 16.2.0 on an unpublished theme: desktop layout and a dark background. Not tested yet: other themes, a screen reader.

## License

[MIT](LICENSE). Made by Blaz Dakic, [BH Labs Global](https://bhlabsglobal.com).
