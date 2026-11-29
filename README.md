# POPULARIZATION ASSIGNMENT

A one-page blog (WRTG 316) that popularizes an academic paper, with author's notes in the margin for peer reviewers. It's built with Jekyll and hosted on GitHub Pages.

Live site: https://mn-munoz.github.io/Popularization/

## Editing the article

Everything you write goes in `index.md`.

- **Title, subtitle, paper citation:** edit the block between the `---` lines at the top.
- **Body:** regular Markdown (`## Heading`, `*italic*`, `**bold**`, `> quote`, `![alt](image.png)`).

## Adding a margin note

Put the note on the line **directly above** the paragraph it's about, with **no blank line** between them:

```markdown
{% include note.html text="Why I chose this analogy. Does it work for you?" %}
Your paragraph text starts here...
```

- On wide screens the note shows in the right margin next to that paragraph.
- On phones it shows as a shaded box at the top of the paragraph.
- Markdown such as `**bold**` and `*italic*` works inside notes.
- Inside a note, use single quotes `'like this'` rather than double quotes.

## Adding a video

Put the include on its own line in `index.md`, with a blank line above and below:

```markdown
{% include video.html youtube="dQw4w9WgXcQ" title="What the video shows" %}
```

- **YouTube:** the ID is the part after `watch?v=` in the URL (or after `youtu.be/`).
- **Vimeo:** `vimeo="123456789"` (the number at the end of the URL).
- **Your own file:** save a small `.mp4` in `assets/video/` and use `src="/assets/video/clip.mp4"`. GitHub rejects files over 100 MB.
- **Optional:** `caption="Text under the video"`, and `start="90"` to start a YouTube video at 1:30.

The video fills the article column and keeps its 16:9 shape on phones.

## Previewing locally

Jekyll is installed for Ruby 4.0.10 (`~/.rubies/ruby-4.0.10`). The Mac's built-in Ruby 2.6 is too old to run it. From this folder:

```sh
chruby ruby-4.0.10        # or: export PATH="$HOME/.rubies/ruby-4.0.10/bin:$PATH"
jekyll serve --livereload
```

Then open http://localhost:4000/Popularization/. The page reloads by itself each time you save `index.md`. Press Ctrl+C to stop the server.

## Publishing

1. Commit and push to `main`.
2. One-time setup: on GitHub go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**.
3. Each push rebuilds the site within a minute or two. Build status shows on the repo's **Actions** tab.

## Files

| File | Purpose |
|---|---|
| `index.md` | The article and notes |
| `_config.yml` | Site title, author, base URL |
| `_layouts/default.html` | Page structure (header, article, footer) |
| `_includes/note.html` | Margin note markup |
| `assets/css/style.css` | Layout, typography, margin-note styling |
