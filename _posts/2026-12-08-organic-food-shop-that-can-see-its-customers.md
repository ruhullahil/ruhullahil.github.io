---
title: "From inbox orders to a shop that knows its customers: an Odoo theme for organic food stores"
description: "Most small organic food sellers in Bangladesh run on a Facebook page, a phone and a notebook. They cannot see which product sells, who buys again or which post brought an order. I built an Odoo 20 theme so they can open a real shop and finally track all three."
tags: [Odoo, Website, eCommerce, Theme, Marketing, Case Study]
image: /assets/img/organic-food-cover.png
---

Open Facebook in Dhaka and you will find dozens of organic food sellers. Raw honey from the Sundarbans, ghee from Pabna, cold-pressed mustard oil, red rice, moringa powder. The products are good, and the people behind them care.

But look at how they sell. A photo, a price "in the inbox", a phone number. Orders arrive as messages and calls, and someone writes them in a notebook or a spreadsheet at the end of the day.

This post is about what that costs a small organic business, and about a theme I built for Odoo 20, called **Organic Food**, that turns that page into a real shop. It is on the [Odoo Apps Store](https://apps.odoo.com/apps/themes/20.0/theme_rt_organic_food).

![The Organic Food theme on desktop and on a phone](/assets/img/organic-food-cover.png)

## Three things a Facebook page cannot tell you

Selling through posts and inbox messages works when you have twenty orders a week. After that, three questions get harder every month.

**Which products really sell?** The owner remembers the busy days, not the numbers. Honey feels popular because people ask about it, but maybe ghee brings more money. Stock runs out on the item that was selling quietly, and nobody saw it coming.

**Who are my customers?** A message thread is not a customer record. When a family buys honey every month for a year, there is no history that shows it. There is no way to thank them, remind them, or notice when they stop coming back.

**Which campaign brought the order?** The shop boosts a post, shares in two groups and pays a page to mention it. Orders come in. Which of those four things worked? Nobody knows, so next month the money goes to the same mix again.

None of this is about effort. The information simply never gets written down in a place where it can be counted.

## What changes with a real shop on Odoo

When the customer orders on a website, the customer fills in the order. When that website is Odoo, the order lands in the same system as the products, the stock and the customer list. Nothing is retyped, so nothing is lost on the way.

![Before: posts, calls and a notebook. After: one order in Odoo feeds product, customer and campaign reports](/assets/img/organic-food-tracking.svg)

Here is how each question gets answered, using features Odoo already has:

| Question | Where Odoo answers it |
|---|---|
| Which products sell, and what is left? | Every website order is a sale order. Sales reports show quantity and revenue per product; with Inventory installed, stock goes down with each delivery. |
| Who buys, and how often? | Each buyer becomes a contact with their full order history, and can log in to see their own orders. |
| Which post or ad brought the order? | Add `utm_campaign`, `utm_source` and `utm_medium` to the link you share. Odoo stores them on the order, so you can group orders and revenue by campaign. |
| Who visited the shop? | The website records visitors and the pages they looked at, so you can see interest before it becomes an order. |

The last point is the one that changes marketing. A link like `https://shop.example.com/shop?utm_campaign=honey-december&utm_source=facebook` in a post, and another with `utm_source=whatsapp` in a group message, are enough to compare the two at the end of the month.

## The theme: a shop that looks like an organic brand

Odoo can do all of the above with its default website. But a small organic shop also needs to look the part: fresh, green, trustworthy, and easy to buy from on a cheap phone. That is what the theme adds.

When the theme is applied, Odoo builds the whole shop in one click: the homepage, an About Us page, nine product categories, twenty demo products with pictures, the menus and the logo. The owner replaces the demo products with real ones and the shop is ready.

![The homepage right after the theme is applied](/assets/img/organic-food-home.jpg)

### Two mega menus

Organic shops sell many small categories: honey, ghee, oils, rice, herbal powders, nuts, fish, tea, gift boxes. The theme has two mega menus so every category is one click away.

A green **Browse Categories** button opens a compact list with a picture and a badge for each category. **Organic Products** opens a six-column menu with a product picture, a heading, the first products and a "view more" link.

![The Organic Products mega menu](/assets/img/organic-food-mega-menu.jpg)

![The Browse Categories list](/assets/img/organic-food-categories-menu.jpg)

Both menus link to the real categories and products, and both layouts are added to the editor's mega menu **Template** list, so the owner can reuse them on any other menu.

### Product cards that sell

The product blocks read the real catalogue. Each card shows the discount badge, the ribbon (Sale, New), the weight, the price and an **Add to Cart** button that works from any page. Round category icons sit on top, and tabs split the new products into Best Selling, Herbal Powder, Essential Oil and Fish and Meat.

![Round categories and the product tabs with live cards](/assets/img/organic-food-products.jpg)

### Everything is a block

The owner, not a developer, will update this shop every week. So every section is a real Odoo block in its own **Organic Food** category of the website editor: promo slider, round categories, product tabs, carousel and grid, features, offer banners, a decorated collection, health tips, a call-to-action band, a page banner and a story block. Each one has its own settings in the sidebar.

![The Organic Food blocks in the website editor](/assets/img/organic-food-editor-blocks.jpg)

![The theme's mega menu layouts in the Template option](/assets/img/organic-food-editor-mega.jpg)

### Made for the phone

Most of these customers will order from a phone. Every block stacks for small screens, with two products per row and large buttons, and the mega menus fold into Odoo's mobile menu.

![The homepage and the product tabs on a phone](/assets/img/organic-food-mobile.jpg)

## Get the theme

Organic Food is on the Odoo Apps Store: **[Organic Food on apps.odoo.com](https://apps.odoo.com/apps/themes/20.0/theme_rt_organic_food)**. Install it on Odoo 20 with the Website and eCommerce apps, then choose it in the website's theme screen.

## See it in action

The video walks through the whole thing: the problem, the shop the theme builds, the mega menus, adding a product to the cart, the blocks and settings in the editor, and the phone view.

<video controls preload="metadata" poster="/assets/img/organic-food-video.jpg" style="width:100%; border-radius:14px; border:1px solid #d8d6d1;">
  <source src="/assets/video/organic-food-demo.mp4" type="video/mp4">
  Your browser cannot play this video.
</video>

## Tested from end to end

A theme is only useful if it works on a fresh database, not just on mine. So the module ships with an end-to-end test. It applies the theme to a website the same way Odoo's theme screen does, then checks what an owner and a shopper get:

| Test | What it checks |
|---|---|
| Demo catalogue | 9 categories, 20 published products with pictures, prices, compare prices, ribbons and weights |
| Menus | Both mega menus exist and link to real categories and products; About Us and Contact are there |
| Editable pages | The pages contain plain HTML the editor can save, and each product block shows the right category |
| Pages render | Home, About Us and the shop answer, with every section present |
| Product cards | The live cards show the discount badge, the weight and the Add to Cart button |
| Editor | All 12 blocks are in the Organic Food category, and both mega menu layouts render for the editor |
| Apply twice | Applying the theme again creates no duplicate products, menus or pages |
| Shopper | A browser opens the homepage, adds the first product to the cart and finds it in the cart |

All eight pass on Odoo 20.

## What I learned

- **You cannot improve what you do not record.** The problem of these shops is not selling, it is that sales leave no trace.
- **Let the customer type the order.** Every order typed by staff is a chance to lose a detail.
- **Put the campaign in the link.** Three `utm_` parameters cost nothing and answer the question every small shop asks about its ad money.
- **Build for the person who edits it next week.** Blocks, sidebar settings and reusable mega menus matter more than the first screenshot.
- **Test the whole path.** From applying the theme to a product in the cart, in a browser, on a fresh database.

Organic Food is built for Odoo 20 and needs the Website and eCommerce apps. You can get it on the [Odoo Apps Store](https://apps.odoo.com/apps/themes/20.0/theme_rt_organic_food). If you sell organic food, farm products or groceries, and you want to stop guessing which products, customers and campaigns work, you can reach me through this site.

- Odoo Apps Store: <https://apps.odoo.com/apps/themes/20.0/theme_rt_organic_food>

— Toru
