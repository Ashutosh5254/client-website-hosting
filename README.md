# How to add a blog post, article, PPT, or news item

You never need to touch blog.html or index.html again. Everything below
happens directly in the GitHub repo, the same way you already upload files.

## 1. Add the file (if there is one)
If it's a PDF, PPTX, or a standalone article image — drag and drop it into
this folder (content/files/) using GitHub's "Add file -> Upload files" button.
If it's a blog post you want as its own page, copy an existing post's HTML
page (or ask Claude to build one), and drop that .html file in this repo too.

## 2. Add one entry to content/manifest.json
Open content/manifest.json in GitHub, click the pencil icon to edit, and
add one object to the "posts" array. Copy this block, fill it in, done:

  {
    "id": "unique-short-name",
    "type": "blog",
    "tag": "Warm Intros",
    "title": "Why warm introductions close deals 3x faster",
    "excerpt": "A short one- or two-sentence summary shown on the card.",
    "date": "2026-08-15",
    "url": "content/files/your-file-name.pdf",
    "cta": "Read Article"
  }

Field notes:
- type: just a label for your own reference (blog / ppt / article / news) —
  doesn't change how it's displayed.
- url: point this at whatever the visitor should open — a PDF/PPTX in this
  folder, an HTML page you added, or even an external link.
- cta: the button text. Examples: "Read Article", "Download PPT", "Read More".
- date: controls sort order — newest date shows first automatically.

## 3. Commit
Commit the change on GitHub. It goes live automatically within a minute or
two — no other files need editing, and the site keeps working exactly the
same whether this array has 0 posts or 100.
