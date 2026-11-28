# Rohi Bilingual Comprehensive High School website

Static site served by Cloudflare Workers.

- `wrangler.jsonc` tells Cloudflare to publish the `public` folder.
- `public/index.html` is the whole website. Open it in a text editor: the comments at the top explain how to edit it.
- `public/images/` holds the photos (replace a file with a new photo of the same name to change it).

Cloudflare build settings: Build command: none. Deploy command: `npx wrangler deploy`. Root directory: `/`.
