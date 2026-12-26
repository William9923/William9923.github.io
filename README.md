# William Ong — Personal Site

Built with [Hugo](https://gohugo.io/) and the [hugo-bearblog](https://github.com/janraasch/hugo-bearblog) theme.

## Local development

```bash
hugo server -D
```

Then open http://localhost:1313.

## Adding content

### New blog post

Create a draft and open it in your editor (defaults to Neovim; set `EDITOR` or `VISUAL` to change it):

```bash
./scripts/new-post my-post-slug
```

Run `mise exec -- hugo server -D` in another terminal to preview drafts. The native Hugo command also works:

```bash
mise exec -- hugo new content blog/my-post-slug.md
```

### Browser editor (local only)

Requires Node.js 20+ and Python 3. Start the writing environment with one command:

```bash
./scripts/write-blog
```

It starts Hugo preview, Decap's local file proxy, and the admin page, then opens http://localhost:8000/admin/. Press Ctrl+C to stop them. Posts are saved locally, not committed or pushed. The proxy has no authentication and is bound to localhost; don't expose it to your network. The editor files live outside `static/`, so Hugo/Vercel won't publish them.

### Front matter template

```toml
+++
title = 'Post Title'
date = '2024-01-15'
slug = 'optional-custom-slug'
+++
```

- `slug` is optional. If omitted, Hugo uses the filename.
- Posts use the permalink `/[:slug]/` (configured in `hugo.toml`).

### Migrating existing content

| Source | Approach |
|--------|----------|
| **Medium** | Open the article → copy the text → paste into a new `.md` file → clean up formatting and images. Or use a Medium-to-Markdown converter, then review. |
| **Old blog (williamong.netlify.app)** | Scrape or manually copy posts → convert to markdown → preserve original dates in front matter. |
| **LinkedIn posts** | Treat short posts as brief blog entries, or collect a few into a single "Notes" post under Misc. |

### Sample post

`content/blog/hello-world.md` exists as a verification placeholder. Replace or delete it when adding real articles.

## Deploy to Vercel

1. Push this repo to GitHub.
2. Import the repo in Vercel.
3. Set the environment variable `HUGO_VERSION` to `0.163.3` in Vercel project settings.
4. Vercel will run `hugo --minify` and serve the `public/` directory.

The included `vercel.json` pins the build command explicitly.
