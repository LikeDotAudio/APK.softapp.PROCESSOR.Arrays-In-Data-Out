# Delivery — PROCESSOR.Arrays-In-Data-Out

← [Wiki home](../README.md)

## This repo

Nothing to build: `README.md` and the wiki ship as committed (there is no `display.json` — the tile comes from the OS display `Scanalyzer_Scan`), in two places:

- **The bench.** The repo is a submodule at `PODS/POD.THIN/Softapps/PROCESSOR/PROCESSOR.Arrays-In-Data-Out`;
  the whole `PODS/POD.THIN/Softapps` tree is copied into the **web-static** image
  (`PODS/POD.THIN/WEB.Frontend-Assets/Docker/Dockerfile`), where the launcher walks it
  and mirrors the OS display that names it. Storage-Portal (:8080) proxies `/APK:Softapps/` to it. After an edit:
  `up-stack.sh WEB.Frontend-Assets`.
- **The public site.** A push of the APK.audio monorepo runs its `.github/workflows/ci.yml`,
  which FTPS-uploads the Softapps tree to https://apk.audio/APK:Softapps/ through
  `.apk.scripts/deploy.py (root)` (`.md` and `.py` are left out by
  `deploy_excludes.py`, so nothing of this repo lands; the tile is the OS's).

## The screen it opens

The tab ships with Scanalyzer. Its `Web_Front/dist/` is gitignored: the monorepo CI builds it
("Build the Scanalyzer": two `wasm-pack` builds, `npm ci`, `npx vite build --base ./`, `tsc`
skipped on purpose) before the upload. On the bench, `dist/` must be built on disk
(`npm run build` in `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front`) before web-static is baked, because that image
copies sources, not builds. Scanalyzer's public home is https://scanalyzer.like.audio.

## Not automated

- No CI in this repo (nothing here to check). That the OS display's `app` target resolves is a
  monorepo smoke check (`.apk.scripts/smoke.py`, handoff filed 2026-10-30).
- No test covers the scanalyze tab end to end; Scanalyzer's `npm test` runs unit tests only,
  and the monorepo CI runs no tests at all (its header says so).

## Delivered from the 2026-10-30 audit

- **The Scanalyzer's OS display owns the tile** — this repo's `display.json` (a second tile, id `Scanalyzer_ArraysInDataOut`, naming `SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze`) is deleted, following the CAPTURE.Extractor / VISUALIZER.Examiner convention; the OS display `PODS/POD.THIN/OS/Scanalyzer Scan/display.json` (same page) is to name `"launcher": "APK:Softapps/PROCESSOR/PROCESSOR.Arrays-In-Data-Out"` (handoff filed to the root/OS owner). Until then the screen opens from the OS's own **Scanalyze** tile. README and wiki describe the folder as a launcher place.
- **Stale manifest lines gone** — the README's `Arrays In` / `Data Out` / `Data Channels` lines are deleted with the "Manifest Metadata" section.
- **Smoke check of the target** — there is no target in this repo any more to check; the target lives only in the OS display, and a check that every OS display's `app` file exists is a root `.apk.scripts/smoke.py` change (handoff filed).
- **Walkthrough cut to a link** — the README's and PRINCIPLES' file-by-file Scanalyzer description is replaced by a link to SCANALYZER.Like.audio, which owns it.
- **PR-01 README header says what the folder is** (from the SDK/contracts audit) — `README.md:3` reads "Softapp launcher place — the screen lives in SCANALYZER.Like.audio/Web_Front (scanalyze tab)".

## Delivered 2026-11-11 – 2026-11-12

From this repository's own commits (the commit message is the record):

- README: the solo Scanalyze tile is retired; the whole Scanalyzer opens on that tab (owner 2026-11-11) (`a7472c2`)
- wiki: lanes, README and smoke result refreshed (wiki.py + smoke.py) (`42defa0`)
- docs(smoke): pass — results in the wiki (`083f61a`)

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-01, ROAD-3452, the owner's V2) — no SDK pin; every manifest says 2.0.0; GitHub release `v2.0.0`.
