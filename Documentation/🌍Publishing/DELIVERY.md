# Delivery — PROCESSOR.Arrays-In-Data-Out

← [Wiki home](../README.md)

## This repo

Nothing to build: `display.json` and `README.md` ship as committed, in two places:

- **The bench.** The repo is a submodule at `PODS/POD.THIN/Softapps/PROCESSOR/PROCESSOR.Arrays-In-Data-Out`;
  the whole `PODS/POD.THIN/Softapps` tree is copied into the **web-static** image
  (`PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile`), where the launcher reads
  `display.json`. Storage-Portal (:8080) proxies `/APK:Softapps/` to it. After an edit:
  `up-stack.sh WEB.Frontend-Assets`.
- **The public site.** A push of the APK.audio monorepo runs its `.github/workflows/ci.yml`,
  which FTPS-uploads the Softapps tree to https://apk.audio/APK:Softapps/ through
  `PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/deploy.py` (`.md` and `.py` are left out by
  `deploy_excludes.py`, so only `display.json` lands).

## The screen it opens

The tab ships with Scanalyzer. Its `Web_Front/dist/` is gitignored: the monorepo CI builds it
("Build the Scanalyzer": two `wasm-pack` builds, `npm ci`, `npx vite build --base ./`, `tsc`
skipped on purpose) before the upload. On the bench, `dist/` must be built on disk
(`npm run build` in `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front`) before web-static is baked, because that image
copies sources, not builds. Scanalyzer's public home is https://scanalyzer.like.audio.

## Not automated

- No CI in this repo; nothing checks that the `display.json` route resolves.
- No test covers the scanalyze tab end to end; Scanalyzer's `npm test` runs unit tests only,
  and the monorepo CI runs no tests at all (its header says so).
