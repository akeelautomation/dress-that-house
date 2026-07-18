# Dress that House — website

A static site for the [Dress that House Pinterest profile](https://www.pinterest.com/dressthathouse/).
No build step, no framework — just HTML, `styles.css`, and a `_headers` file for Cloudflare.

Pages:
- `index.html` — landing page (profile, stats, boards)
- `blog/index.html` — blog index
- `blog/*.html` — 8 articles (~1,100 words each), one per room category

To add a blog post, copy any existing article in `blog/`, edit the content, and add a
matching card to `blog/index.html`.

## Deploy to Cloudflare Pages

### Option A — drag & drop (easiest)
1. Go to https://dash.cloudflare.com → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Give the project a name (e.g. `dressthathouse`).
3. Drag this whole folder into the upload box and click **Deploy**.
4. Your site is live at `https://<project-name>.pages.dev`. Add a custom domain (e.g. `dressthathouse.com`) under **Custom domains**.

### Option B — Wrangler CLI
```sh
npm install -g wrangler
wrangler login
wrangler pages deploy . --project-name dressthathouse
```

### Option C — Git integration
Push this folder to a GitHub repo, then in the Cloudflare dashboard create a Pages project
connected to that repo. Build command: *(none)*. Output directory: `/`.

## Updating board data

Board covers, pin counts, and stats are hard-coded in `index.html` (they were pulled from the
live Pinterest profile). To refresh them, update the numbers and image URLs in the
`<section class="boards">` block.
