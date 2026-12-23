# Local AI, Simply

A calm, quiet blog about running AI on your own machine. Built with
[Hugo](https://gohugo.io) as a **static site** - plain HTML files, no database, no
login, nothing running on the server except the web server handing out files.

- **You write** on your own machine, in plain Markdown.
- **Git** is your save button, your history, and your backup.
- **The rules that keep it calm live in [PRINCIPLES.md](PRINCIPLES.md)** - read that first.

---

## Write a post (the easy way)

```bash
./new-post.sh beginner "How to pick your first model"
```

That makes `content/beginner/how-to-pick-your-first-model.md`, with the date filled
in, tagged `organic`, and marked as a draft. Open it, write, and when it's ready
**delete the `draft = true` line**. That's the whole workflow.

Sections you can use: `beginner`, `advanced`, `wellbeing`.

### The top of every post (front matter)

```
+++
title = "How to pick your first model"
date = 2026-07-30
authorship = "organic"
+++
```

`authorship` is the little sticker. Two choices only:

| value      | sticker      | meaning                     |
|------------|--------------|-----------------------------|
| `organic`  | Organic      | written entirely by you     |
| `human-ai` | Human + AI   | written with AI help        |

### Code blocks - just fence them

Put three backticks and the language, and it colours itself. Nothing else to do:

    ```bash
    ollama run qwen3.5
    ```

### Images

Drop the image in the same folder as the post and link it: `![](diagram.png)`.
(For a post with its own files, make a folder with an `index.md` inside - see
`content/advanced/how-a-local-model-answers/` if you kept it.)

### Videos (link to YouTube)

Videos live on your YouTube channel - short and quiet, no background music. In a post,
just link to them:

```
[Watch: your first local model (3 min)](https://youtu.be/your-video-id)
```

A plain link is safe - it does not track your readers. Never paste YouTube's **embed**
iframe, which loads Google's trackers onto your page before anyone even presses play.

---

## Preview while you write

```bash
hugo server -D
```

Open <http://localhost:1313>. It reloads as you type. `-D` shows drafts so you can
see work in progress. (If `hugo` isn't found, use the full path `~/.local/bin/hugo`.)

---

## Publish it

There is no manual deploy. The live site follows GitHub.

1. Save and push your writing:
   ```bash
   git add -A && git commit -m "New post" && git push
   ```
2. That's it. The server checks GitHub every few minutes, pulls anything new, and
   rebuilds itself. Your post appears on its own.

(`public/` is git-ignored on purpose - git tracks your writing, the server builds the HTML.)

Caddy needs one block in its config so a dead link shows the 404 page instead of a blank one:

```
handle_errors {
    @notfound expression {http.error.status_code} == 404
    rewrite @notfound /404.html
    file_server
}
```

---

## What each thing is (so nothing is a mystery)

```
content/            your writing (one .md file per post)
  beginner/  advanced/  wellbeing/   the three sections
  about.md          your About page
  search.md         the search page (empty - it just triggers the layout)
layouts/            the HTML templates (all commented)
  _default/         baseof (page shell), single (a post), list (a section), search,
                    rss (the feed - sends whole posts, not just the first lines)
  partials/         head, header (nav), authorship (sticker), box (homepage), pager
  index.html        the homepage (the posts in its two boxes are picked by name here)
  wellbeing/        the Pause page: every note in full
  index.json        builds the search index (auto - don't edit)
  404.html          the "that page is not here" page (Caddy serves it, see below)
static/
  css/style.css     the one stylesheet (colours + fonts at the top)
  favicon.svg       the tab icon
archetypes/default.md   the template new posts are made from
new-post.sh         the helper above
hugo.toml           settings (site title, your name, colours theme, etc.)
PRINCIPLES.md       what this site must never become - the guardrail
```

---

## First-time setup on a new machine

Install Hugo (one binary): `sudo apt install hugo`, or grab the latest from
<https://github.com/gohugoio/hugo/releases>. Nothing else is needed to write or preview.

## Later: more languages

Hugo has this built in. When you're ready, uncomment the `[languages]` block in
`hugo.toml` and add posts under `content/fr/`, `content/es/`, etc. English works on
its own until then.

## License

The code - templates, styles, and scripts - is under the [MIT license](LICENSE).
