# Penumbra website

1. Install Node.js (current LTS).
2. `npm install`, then `npm run dev` to preview.
3. Edit links and scenes in `src/site.js`, and the footer in `src/pages/index.astro`.
4. Put videos in `public/videos/` (H.264 MP4; each pair needs the same size, length and frame rate).

## Deploy
- Vercel or Cloudflare: import the Git repo. Build command `npm run build`, output folder `dist`.
- Hostinger: run `npm run build` and upload the contents of `dist` to `public_html`.
