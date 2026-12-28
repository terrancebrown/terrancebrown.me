# terrancebrown.me

The source for [terrancebrown.me](https://terrancebrown.me), a personal blog.

## What this is

A Hugo static site using the Congo theme. Posts go back to 2014 and cover personal writing, privacy and tools, web and blogging, and Cape Town and South African topics.

## Build and deploy

The site is served by Cloudflare Pages, which builds and deploys on every push to `main`.

- Build command: `hugo --minify`
- Hugo version: 0.173.1 extended, set via the `HUGO_VERSION` environment variable in Cloudflare Pages (Production and Preview)
- Theme: Congo, included as a git submodule under `themes/`

To build locally, clone with submodules and run Hugo:

```bash
git clone --recurse-submodules git@github.com:terrancebrown/terrancebrown.me.git
cd terrancebrown.me
hugo --minify
hugo server
```

## Adding a post

Posts live in `content/post/` (singular), with date-prefixed slugs:

```bash
hugo new content/post/YYYY-MM-DD-slug.md
```

Front matter is YAML:

```yaml
date: YYYY-MM-DD
title: Post Title
tags: ["tag"]
draft: true
```

Flip `draft` to `false` to publish.

## Updating Hugo and the theme

Hugo and the theme are pinned separately: Hugo in the Cloudflare Pages dashboard (`HUGO_VERSION`),
the theme as a git submodule. A theme release may need a newer Hugo, so change the Hugo pin before
pushing a theme update, never after.

1. Check the Hugo range the theme declares in `config/_default/module.toml`.
2. Pick a version inside that range. If the theme's range and the latest Hugo do not overlap,
   stay inside the theme's range and wait for the theme to catch up.
3. In Cloudflare Pages, Settings, Variables and secrets, set `HUGO_VERSION` to the new version
   for both Production and Preview.
4. Update the theme: `git submodule update --remote themes/congo`.
5. Build locally with `hugo --minify` and read the warnings; a "Module ... is not compatible"
   warning means the Hugo pin and the theme range do not overlap.
6. Commit, push, then check the build log for the Hugo version line and the live page's
   generator meta tag.
