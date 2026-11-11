# Building from Source

Charcoal is a Next.js app exported as a static site. CI uses Node.js 24.

## Run it locally

```sh
git clone https://github.com/n1th1n-19/charcoal.git
cd charcoal
npm install
npm run dev
```

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the Next.js development server |
| `npm run build` | Type checks and writes a static site to `out/` |
| `npm run check` | Runs the tests in `test/check.ts` |

`npm run check` tests glyph mapping, compares CLAHE output with real OpenCV results (`test/clahe-golden.json`), checks that every 3D preset loops seamlessly and renders deterministically, checks the four 3D text-based exports, and round-trips a GIF.

## Serve the build

Serve `out/` over HTTP. Module workers do not run from `file://`, so opening `out/index.html` directly will not work.

## Deploy

On Vercel, use the Next.js framework preset. `vercel.json` sets it, along with the security headers listed on [Privacy](Privacy#security-headers).

On another host, deploy `out/` and add those headers yourself.

To deploy under your own domain, set `NEXT_PUBLIC_SITE_URL`. It feeds canonical links, the sitemap and social cards. It defaults to `https://charcoal.daystack.space`.

If you fork the project, remove Vercel Web Analytics and Speed Insights from `app/layout.tsx`, or update the privacy policy to match your setup.

## Continuous integration

`.github/workflows/ci.yml` runs on every push to `main` and every pull request:

```sh
npm ci
npm run check
npm run build
```
