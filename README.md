# xchannuity.app (GitHub Pages deploy)

Static export of the Xchannuity streamed-CAT annuity dApp, served by GitHub Pages.

- Source: `C:\Users\micha\workspace\dig_network\dig_ecosystem\modules\dapps\xchannuity.app\app`
  (Next.js 15 static export, `output: "export"`; artifact is `app/out/`).
- Built with `NEXT_PUBLIC_SITE_URL=https://xchannuity.app`. WalletConnect project id: shared id from the Chia wallet .env.local (rebuilt 2026-12-13).
  the repo, so this build has none and wallet connection fails until rebuilt with one.
- Runtime dependency: api.coinset.org (third-party).

## Update

```
cd <source>\app
npm ci
npm run build:wasm          # wasm-pack; needs Rust + wasm32 target + clang
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=<id> NEXT_PUBLIC_SITE_URL=https://xchannuity.app npm run build
# copy out/* here (keep CNAME, .nojekyll, README.md)
git add -A && git commit -m "Update build" && git push
```
