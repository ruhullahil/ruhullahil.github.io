---
title: "Which feed, how much, and can I trust it? An Odoo theme for poultry and fish feed mills"
description: "Feed is the biggest cost on a poultry or fish farm, yet the facts about it often travel by phone. I built an Odoo 20 website theme for feed mills that puts the feed range, the feeding guide and the mill process where a farmer can read them."
tags: [Odoo, Website, Theme, Agriculture, Case Study]
image: /assets/img/poultry-feed-cover.png
---

A broiler farmer has a shed full of birds in their third week. Is it time to move from starter to finisher? How much should they eat today? The bag has a name and a weight on it. For the rest, the farmer calls the dealer.

That call matters, because feed is where the money goes. This post is about an Odoo 20 website theme I built for the companies that make the feed. It is called **Poultry & Fish Feed**.

![The Poultry & Fish Feed theme on desktop and on a phone](/assets/img/poultry-feed-cover.png)

## Feed is the biggest bill on the farm

A study of the Bangladesh poultry sector for the Dutch embassy puts feed at roughly 70 percent of total costs ([Larive and LightCastle, 2020](https://www.rvo.nl/sites/default/files/2023-08/Poultry%20sector%20study%20Bangladesh_Revise%202023.pdf)).

Fish is no different. An FAO case study of 60 pangas farms in Mymensingh found that feed was 76 percent of total costs on intensive farms, 69 percent on semi-intensive farms and 59 percent on traditional ones ([Ahmed, FAO, 2007](https://www.fao.org/docrep/pdf/010/a1456e/a1456e02.pdf)). It is an older study, but the order of the bills is clear.

So when a farmer gives the wrong feed, or the right feed a week late, the mistake lands on the largest line in the budget.

## The problem: the answer travels by phone

The feed company knows the answers. Its nutritionist wrote the formula, the age range and the daily intake. But between the nutritionist and the farmer there is a chain of people, and each one answers from memory.

![Before: the farmer's question passes through dealer, sales officer and nutritionist. After: the website answers it](/assets/img/poultry-feed-questions.svg)

A farmer really has four questions:

1. **Which feed?** For this animal, at this age.
2. **How much?** Per bird, per day, this week.
3. **Can I trust it?** What is in it, and who checked.
4. **Who do I ask?** When the first three are not enough.

The theme puts an answer to each of them on the website.

## What I built

When you apply the theme, Odoo builds the whole site: Home, About Us, Our Feeds, Sustainability, Farmers First and Contact, with the menus, a logo and all the pictures. The brand you see, "NutriFarm Feeds", is a placeholder, and so are its numbers. The company replaces them with its own.

![The homepage right after the theme is applied](/assets/img/poultry-feed-home.jpg)

### Which feed: the range, by species and stage

The feed range has three tabs: poultry, fish and shrimp, and cattle. Each card is one product at one stage, with the three facts that decide the choice: age or size, protein, and form (crumble, pellet, floating, sinking).

![The fish and shrimp tab of the feed range](/assets/img/poultry-feed-range.jpg)

The **Our Feeds** mega menu lists the same products, so a visitor can go straight to them from any page.

![The Our Feeds mega menu with poultry, fish and cattle columns](/assets/img/poultry-feed-mega-menu.jpg)

### How much: a feeding guide on the page, not in a PDF

The feeding guide is a plain table: week, feed, intake per bird per day, form, and water per 100 birds. It is text, so it opens fast, Google can read it, and the nutritionist can correct a number in the website editor. The figures in the theme are samples, so the mill must enter its own programme before going live.

![The broiler feeding programme table](/assets/img/poultry-feed-guide.jpg)

### Can I trust it: show the mill

Trust in feed comes from how it is made. The process block walks through seven steps, from raw material testing to bagging, and the quality badges name what is checked.

![Seven steps from grain to bag](/assets/img/poultry-feed-process.jpg)

### Who do I ask: one form that names the division

A dealership request and a question about shrimp feed need different people. So the contact form has an **Inquiry Division** list: poultry, fish and shrimp, cattle, dealership or general. The message arrives by email with the division in it, so whoever opens the inbox knows who should answer.

![The contact page with the Inquiry Division list](/assets/img/poultry-feed-contact.jpg)

## Why there is no shop

My last two themes, [Agro Seed](/blog/2026/12/agro-seed-odoo-theme-for-seed-companies/) and [Organic Food](/blog/2026/12/organic-food-shop-that-can-see-its-customers/), both read live products from Odoo eCommerce. This one does not, on purpose.

A feed mill mostly sells by the tonne through dealers, and the price depends on the dealer, the quantity and the week. A cart would promise something the company does not do. So the cards say **Ask for Price**, the other button says **Find a Dealer**, and the theme needs only Odoo's Website app.

The trade-off is real: the feed cards are text on a page, not products from the database. When a formula changes, someone has to edit the card. For a range of a dozen feeds, I think that is the right deal.

## Every section is a block

As in the other themes, every section is a real Odoo block. There are 15 of them, in their own **Poultry & Fish Feed** category of the website editor.

![The Poultry & Fish Feed blocks in the website editor](/assets/img/poultry-feed-editor-blocks.jpg)

The settings are in the sidebar, so nobody has to touch CSS:

| Block | Settings in the sidebar |
|---|---|
| Hero | Numbers on or off, glass or plain style |
| Divisions, Feed Range, Values, Leadership | Card style (shadow, bordered, flat), hover effect |
| Mill Process | Connecting line and step numbers on or off |
| Timeline | Alternating or one side |

![The division cards selected, with their card style and hover settings](/assets/img/poultry-feed-editor-options.jpg)

There are two colour palettes: a green one, and a blue one for companies that lead with fish feed. On a phone, the cards stack into one column, and the feeding table scrolls sideways inside its own box.

![The homepage and the feeds page on a phone](/assets/img/poultry-feed-mobile.jpg)

## See it in two minutes

The video shows the pages the theme builds, the feed tabs, the mega menu, the contact form, and changing the blocks in the editor.

<video controls preload="metadata" poster="/assets/img/poultry-feed-video.jpg" style="width:100%; border-radius:14px; border:1px solid #d8d6d1;">
  <source src="/assets/video/poultry-feed-demo.mp4" type="video/mp4">
  Your browser cannot play this video.
</video>

## Three problems I did not expect

**Text that disappeared when you scrolled back.** I first used Odoo's "on scroll" animation. It looked good going down the page, but it is tied to the scroll position, so blocks faded out again on the way up. I switched to "on appearance", which plays once and leaves the text alone.

**One line of SCSS broke every style on the site.** I used `@extend` inside a media query for the timeline. Sass does not allow that, and in Odoo all the website's styles compile into one bundle, so the error took the whole bundle down with it, not just my block. A mixin does the same job safely. A browser test caught it.

**A form with nobody to send to.** The theme writes the company's email into the contact form when it is applied. If that field is still empty in Odoo, the form has no recipient. So set the company email first, then apply the theme. You can also change the recipient later in the form's settings.

## Tested from end to end

The module ships with seven tests. They apply the theme to a website, then check what the owner and the visitor get:

| Test | What it checks |
|---|---|
| Menus | The mega menu and every submenu exist and point to the right page |
| Editable pages | The pages are plain HTML the editor can save, with the sections the submenus jump to |
| Pages render | All six pages answer, with their main sections present |
| Contact form | The recipient is the company email, and the division list is there |
| Editor | All 15 blocks and the mega menu layout reach the website editor |
| Apply twice | Applying the theme again adds no duplicate menus and changes nothing on the homepage |
| Visitor | A browser watches the numbers count up, opens the fish tab, uses the mega menu and reaches the contact form |

All seven pass on Odoo 20.

## What I learned

- **Start from the customer's questions.** A block that answers one is worth more than a block that only looks good.
- **Leave the shop out when nobody buys that way.** A button that says "Ask for Price" is more honest than a cart.
- **Put the table on the page.** A PDF is where a feeding guide goes to be forgotten.
- **Say what is sample data.** Intake figures affect real animals, so the mill has to check every number before going live.
- **Test in a browser.** The broken stylesheet only showed up when a page was really opened.

Poultry & Fish Feed is built for Odoo 20 and needs only the Website app. I am preparing it for the Odoo Apps Store. If you run a feed mill, a hatchery or an animal nutrition company and want your range and feeding guide where farmers can read them, you can reach me through this site.

— Toru
