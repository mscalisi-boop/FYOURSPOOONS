# Fuck Your Spoons

A choose-your-own-misadventure about navigating daily life with chronic illness.

## Local Dev

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Output goes to `dist/`.

## Deploy to Cloudflare Pages

### Option A: Git Integration (recommended — same as NapkinPlot)

1. Push this repo to GitHub:
   ```bash
   git init
   git add .
   git commit -m "initial commit"
   gh repo create fuck-your-spoons --public --push --source=.
   ```

2. In the Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**

3. Select the repo, configure build:
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
   - **Framework preset:** Vite

4. Deploy. Cloudflare gives you a `*.pages.dev` URL automatically.

5. To add a custom domain (e.g. `fuckyourspoons.com`):
   - Pages project → **Custom domains** → **Set up a custom domain**
   - Add a CNAME record pointing to your `*.pages.dev` URL

### Option B: Direct Upload (no Git needed)

```bash
npm run build
npx wrangler pages deploy dist --project-name=fuck-your-spoons
```

(Requires `wrangler` installed: `npm i -g wrangler` and `wrangler login`)

## Every push to main auto-deploys.
# FYOURSPOOONS
