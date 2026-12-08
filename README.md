# terrancebrown.me

The source for [terrancebrown.me](https://terrancebrown.me), a personal blog.

## What this is

A Hugo static site using the Congo theme. Posts go back to 2014 and cover personal writing, privacy and tools, web and blogging, and Cape Town and South African topics.

## Build and deploy

The site is served by Cloudflare Pages, which builds and deploys on every push to `main`.

- Build command: `hugo --minify`
- Hugo version: 0.161.1 extended, set via the `HUGO_VERSION` environment variable in Cloudflare Pages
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
