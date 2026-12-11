# How to write a blog post

This site uses Jekyll, the blog engine built into GitHub Pages. Each post is one Markdown file in `_posts/`.
When you push, GitHub builds the page for you in about a minute. There's nothing to install.

## Option 1: write in the browser (easiest)

Open this link. It opens GitHub's editor with a ready-made post template:

https://github.com/ruhullahil/ruhullahil.github.io/new/main/_posts?filename=2026-12-31-your-post-title.md&value=---%0Atitle%3A%20%22Your%20post%20title%22%0Adescription%3A%20%22One%20or%20two%20sentences%20that%20show%20up%20on%20the%20blog%20list%20and%20in%20Google.%22%0Atags%3A%20%5BOdoo%2C%20Python%5D%0A---%0A%0AStart%20writing%20here.%20This%20is%20Markdown%3A%0A%0A%23%23%20A%20section%20heading%0A%0ANormal%20paragraph%20text.%20%2A%2ABold%2A%2A%2C%20%2Aitalic%2A%2C%20and%20%5Ba%20link%5D%28https%3A//example.com%29.%0A%0A-%20a%20bullet%20point%0A-%20another%20one%0A%0A%60%60%60python%0Aprint%28%22code%20blocks%20get%20syntax%20highlighting%22%29%0A%60%60%60%0A

1. Change the file name: `YYYY-MM-DD-your-title.md` (the date is the publish date, the rest becomes the URL).
2. Edit the title, description and tags at the top, then write your post below the `---` lines.
3. Use the **Preview** tab to see the formatting.
4. Click **Commit changes**. The post is live at `https://ruhullahil.github.io/blog/` about a minute later.

Bookmark the link and you have your "write a new post" page.

## Option 2: write on your computer

1. Create `_posts/YYYY-MM-DD-your-title.md`, starting with:

   ```
   ---
   title: "Your post title"
   description: "One or two sentences for the blog list and Google."
   tags: [Odoo, Python]
   ---
   ```

2. Write the post in Markdown below that.
3. `git add . && git commit -m "New post: ..." && git push`

## Drafts

Files in `_drafts/` are **not** published. Keep half-finished posts there.
To publish a draft, move it into `_posts/` and add the date to the file name:

```
git mv _drafts/one-collection-one-journal-entry.md _posts/2026-12-12-one-collection-one-journal-entry.md
```

## Images

Put images in `assets/img/` and use them like this:

```
![What the screenshot shows](/assets/img/my-screenshot.png)
```

## Preview on your computer (optional)

With Docker installed, run this in the repo folder and open http://localhost:4000:

```
docker run --rm -it -p 4000:4000 -v "$PWD":/srv/jekyll jekyll/jekyll:3.8 jekyll serve --drafts --force_polling
```

`--drafts` also shows the posts in `_drafts/`, so you can check them before publishing.

## Good to know

- The homepage shows your 3 newest posts. `/blog/` lists all of them by year.
- Readers can follow the blog through RSS at `/blog/feed.xml`.
- A post dated in the future won't appear until that date (on the next build).
