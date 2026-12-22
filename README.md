# powerhouse-site

The site for [powerhouse](https://github.com/frankievalentine/powerhouse): the live orb and a scripted demo of what powerhouse does, in light and dark, followed by screenshots, the starting roles, what you need to run it, where data lives and the steps to a first job.

Plain HTML, CSS and JavaScript in `public/`, with no build step, deployed to Cloudflare Pages at https://usepowerhouse.pages.dev.

```sh
bun install
bun run dev      # http://localhost:8788
bun run deploy   # deploy public/ to Cloudflare Pages
```

## What's where

- `public/index.html`: the page.
- `public/styles.css`: color tokens (the app's own light and dark values) and layout.
- `public/theme.js`: applies a picked theme before the first paint.
- `public/main.js`: the theme switch, the orb (the app's metaball shader in plain WebGL 2) and the demo script, one chapter per feature.
- `public/approval-*.webp`, `role-*.webp`, `setup-*.webp`, `team-*.webp`, `job-*.webp`: screenshots of the real app with made-up content, one per theme.
- `public/_headers`: security headers and the Content-Security-Policy.

Everything in the demo is an example: the roles, jobs, people and costs are made up.
