---
title: "Agro Seed: an Odoo website theme for the companies that put seed in farmers' hands"
description: "Most food starts with a seed bought from a village shop. I built an Odoo 20 website theme for seed companies: pages ready in one click, drag and drop blocks, and seed cards that read straight from the product catalogue."
tags: [Odoo, Website, Theme, eCommerce, Agriculture, Case Study]
image: /assets/img/agro-seed-cover.png
---

In most of rural Bangladesh, nobody buys seed online. A farmer walks to the shop in the bazaar, looks at the packets on the shelf and asks the shopkeeper which one is good this season. The shopkeeper asks the dealer. The dealer, if he is lucky, has a leaflet from the company.

That chain is how most of our food starts. This post is about a small thing I built to make it a bit shorter: an Odoo website theme for seed companies, called **Agro Seed**. It is on the [Odoo Apps Store](https://apps.odoo.com/apps/themes/20.0/theme_ret_agro_seed).

![The Agro Seed theme on desktop and on a phone](/assets/img/agro-seed-cover.png)

## Why seed matters so much

Every harvest starts with a seed, and the seed sets the ceiling. Good fertiliser, good weather and hard work cannot fix a variety that does not suit the soil or the season. FAO's Director-General said it in one line in 2022: "Better production starts from better seeds. We cannot have good crops if we do not have quality seeds" ([FAO](https://www.fao.org/director-general/news/details/Access-to-quality-seeds-is-critical-for-food-security-and-nutrition/en)).

The people who depend on that seed are small farmers. FAO estimates that smallholder farms produce around a third of the world's food, and that more than 608 million family farms produce around 80 percent of the world's food by value ([FAO, 2021](https://www.fao.org/newsroom/detail/small-family-farmers-produce-a-third-of-the-world-s-food/en)). In Bangladesh, those are the customers of every seed company.

For a farming family, the right packet decides three things:

- **How much food is on the table.** A variety that suits the season gives a fuller harvest of rice, maize or vegetables.
- **How much money comes in.** A better yield, or a harvest two weeks earlier, means more to sell at a better price.
- **How safe the next season is.** Flood, drought and salty soil are real here. Stress-tolerant varieties keep the harvest going.

FAO also says food production has to grow by 50 percent to feed 9.7 billion people by 2050, while the use of improved varieties and quality seed is still very low in many food-insecure regions (same [FAO page](https://www.fao.org/director-general/news/details/Access-to-quality-seeds-is-critical-for-food-security-and-nutrition/en)). Often the seed exists. What is missing is the information: which variety, for which season, how much per acre, and where to buy it.

## The problem: information gets lost on the way

Seed moves through many hands before it reaches the field. Each hand-over is a place where the facts get lost.

![How seed travels from research to the farmer, and where the website fits](/assets/img/agro-seed-chain.svg)

The dealer, the village shop and the farmer all need the same facts. A seed company's website is the obvious place to keep them. In practice, the websites I saw had the same problems:

- **A brochure site nobody updates.** Built once by an agency, then frozen. Last year's varieties, last year's prices.
- **Details in PDFs.** Sowing time and seed rate sit in a leaflet, not on the page a dealer opens on his phone.
- **A catalogue separate from the sales system.** The website says one price, the invoice says another.
- **Made for desktops.** Most dealers and farmers use a cheap Android phone on a slow connection.

Many of these companies already run Odoo for production, stock and sales. What they did not have was a website on that same Odoo that looked like an agricultural brand and that their own staff could keep up to date.

## What I built

Agro Seed is an Odoo 20 theme. I looked at how the big seed companies in Bangladesh present themselves online and kept what works: green fields, an orange button that says what to do next, big numbers that build trust, and product cards that show the facts a farmer cares about.

When you apply the theme, Odoo builds the whole site for you: Home, About Us, R&D, Products and Contact pages, the menu, the logo and six demo seed varieties. You open the site and it already looks finished.

![The homepage right after the theme is applied](/assets/img/agro-seed-home.jpg)

The homepage tells the company's story from top to bottom: a slider of maize, rice and vegetable fields, a short mission card, four purpose cards, a band of key figures, impact stories, featured seeds and partner logos.

![Purpose cards and the key figures band](/assets/img/agro-seed-purpose-figures.jpg)

![Impact stories for research results and community work](/assets/img/agro-seed-impact.jpg)

## Every section is a block

This is the part I cared about most. A theme that only looks good on day one is useless. In a month the varieties change, the numbers change, and someone has to edit the site.

So every section is a real Odoo snippet. In the website editor there is an **Agro Seed** category with ten blocks: Hero Slider, Intro Card, Purpose Cards, Key Figures, Impact Stories, Seed Cards, Seed Products (live), Partner Logos, Page Banner and Image and Text. You drag one onto any page, as often as you like.

![The Agro Seed category in the Odoo website editor](/assets/img/agro-seed-editor-blocks.jpg)

Each block has its own settings in the sidebar, so nobody needs to touch CSS:

| Block | Settings in the sidebar |
|---|---|
| Hero Slider | Height (small, medium, full screen), text shadow, slides and speed |
| Intro Card | Overlap the block above, card corners |
| Purpose and Seed Cards | Card style (shadow, bordered, flat), lift on hover, text align |
| Key Figures | Icon size or hidden, all figures on one line |
| Impact Stories | Picture on the left or the right, per story |
| Partner Logos | Greyscale logos on or off |

![Selecting the purpose cards opens their settings](/assets/img/agro-seed-editor-options.jpg)

Odoo's own tools still work inside every block: colours, backgrounds, spacing, number of columns, images. And because every colour comes from the theme palette, a company can switch to its own brand colours in one click.

## Seed cards that read from the catalogue

The block I like most is **Seed Products (live)**. It does not hold any text of its own. It reads the company's products from Odoo eCommerce and draws a card for each one:

| On the card | Where it comes from |
|---|---|
| Seed packet picture | Product image |
| Rice Seed, Maize Seed, Vegetable Seed | eCommerce category |
| Variety name, linked to its page | Product name |
| Sowing time, seed rate, harvest, fruit weight | Product attributes set to "never create variants" (up to 4) |
| Price | Price list, in the website currency |

![The products page: every card is a real product](/assets/img/agro-seed-products.jpg)

So when the sales team adds a new variety or changes a price, the website changes with it. Nobody has to remember to update a page.

The sidebar picks which category to show, how many products and how many columns. By default it shows the six demo seeds in a **Seeds** category. I tested the real flow on a fresh Odoo 20 database: apply the theme from Odoo's theme screen, open the Products page, switch the block from Seeds to Vegetable Seed and save. The public page then showed only the three vegetable varieties.

![The live block and its settings: category, columns and card design](/assets/img/agro-seed-editor-products.jpg)

## Made for a phone in a village

Here a website is read on a phone more than on a computer, often a cheap one on a weak signal. GSMA counts 4.6 billion people using mobile internet and 3.45 billion still offline, and says the coverage gap is mostly in rural, poor and sparsely populated areas ([GSMA, 2024](https://www.gsma.com/newsroom/press-release/new-gsma-report-shows-mobile-internet-connectivity-continues-to-grow-globally-but-barriers-for-3-45-billion-unconnected-people-remain/)). So I made a few choices on purpose:

- Every block stacks into one column on a phone, with big buttons. I checked every page at 390 px wide: no sideways scrolling.
- The demo pictures are vector drawings of a few kilobytes each, and pictures further down the page load only when you scroll to them.
- The cards lead with what decides a purchase (season, seed rate, harvest, price), not marketing text.
- The key figures, research stories and partner logos are there for trust. Counterfeit seed is a known worry, and a farmer needs to see that the company is real.
- Odoo's website translations mean the same pages can run in Bangla next to English.

![The homepage and the product cards on a phone](/assets/img/agro-seed-mobile.jpg)

## Get the theme

Agro Seed is on the Odoo Apps Store: **[Agro Seed on apps.odoo.com](https://apps.odoo.com/apps/themes/20.0/theme_ret_agro_seed)**. Install it on Odoo 20 with the Website and eCommerce apps, then choose it in the website's theme screen.

## See it in two minutes

The video shows the whole thing: the pages the theme builds, the blocks in the editor, changing card styles and icon sizes, and switching the seed category.

<div style="position:relative; width:100%; aspect-ratio:16/9; border-radius:14px; overflow:hidden; border:1px solid #d8d6d1;">
  <iframe src="https://www.youtube.com/embed/wtincjOPzQs" title="Agro Seed: Odoo 20 website theme demo" style="position:absolute; inset:0; width:100%; height:100%; border:0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

If the video does not load, [watch it on YouTube](https://youtu.be/wtincjOPzQs).

## Two problems I did not expect

**A page the editor could not save.** My first version built the homepage by calling the blocks from the template. It looked perfect, but every block in the editor said "can't be dropped here". The reason: Odoo's editor can only save an area that contains plain HTML. A single QWeb instruction inside it, even a harmless one, makes the whole area read-only. So now the theme keeps the pages as a "recipe" in the code, and when you apply it, it renders that recipe into plain HTML once, the same way Odoo's own website setup does. After that the pages are yours, and a theme update never overwrites your edits.

**A product block that loaded nothing.** The live block needs the ID of a product filter and of the Seeds category, and those IDs are different in every database. The editor fills them in when you drag the block onto a page, but my pages were built by code, so the block just showed its loading placeholder. The fix was to look the IDs up at the moment the theme renders the pages.

## Before and after

| | A typical seed company site | With Agro Seed on Odoo |
|---|---|---|
| Getting started | An agency project of weeks or months | Pages, menu, logo and demo seeds in one click |
| Changing text or numbers | Wait for the developer | Edit in place, in the website editor |
| New sections | Another quote from the agency | Drag a block from the Agro Seed category |
| Product details | PDFs and leaflets | Season, seed rate, harvest and price on every card |
| Prices and varieties | Updated by hand, often out of date | Read from the same products the sales team uses |
| On a phone | Desktop pages squeezed down | Every block built to stack on a small screen |

## What I learned

- **Build for the person who edits the site next month, not for the screenshot.** Blocks and sidebar settings matter more than the first impression.
- **One source of truth.** If the price lives in two places, one of them will be wrong.
- **In Odoo, a page the editor can save must be plain HTML.** Render once, then hand it over.
- **Anything that depends on database IDs has to be resolved in that database.** Never hard-code them in XML.
- **Design for the cheapest phone first.** The desktop version takes care of itself.

Agro Seed is built for Odoo 20 and needs the Website and eCommerce apps. You can get it on the [Odoo Apps Store](https://apps.odoo.com/apps/themes/20.0/theme_ret_agro_seed). If you run a seed company, an agro dealership or a farmer cooperative and want your catalogue online before the next planting season, you can reach me through this site.

- Odoo Apps Store: <https://apps.odoo.com/apps/themes/20.0/theme_ret_agro_seed>

— Toru
