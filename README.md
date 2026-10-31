# 🔄 Arrays In & Data Out (`PROCESSOR.Arrays-In-Data-Out`)

> **Type**: Softapp launcher place — the screen lives in SCANALYZER.Like.audio/Web_Front (scanalyze tab); this README and its wiki, no manifest and no code.
> **The window**: OS display `Scanalyzer_Scan` — [`PODS/POD.THIN/OS/Scanalyzer Scan/display.json`](../../../OS/Scanalyzer%20Scan/display.json)

The Launch Pad shows a tile in this folder for the Scanalyzer's **Scanalyze** screen: pick a folder of audio (arrays in), run the WASM analyser over it, and get a `.PEAK` sidecar per file plus a library manifest (data out). The tile is **generated from the OS display**, not described here: `PODS/POD.THIN/OS/Scanalyzer Scan/display.json` says `"launcher": "APK:Softapps/PROCESSOR/PROCESSOR.Arrays-In-Data-Out"`, and the walker (`launcher_mirrors()` / `walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py`) takes that display's name, icon, description, group and stage as this folder's manifest, with `"route": "#/scanalyzer-scan"`. Opening the tile opens the OS window, which frames `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze`.

How the screen works — what goes in, what comes out, and where in `Web_Front/` — is the Scanalyzer's to describe: [SCANALYZER.Like.audio](../../SCANALYZER_SUITE/SCANALYZER.Like.audio) and its wiki.

Until 2026-10-30 this folder carried its own `display.json` (id `Scanalyzer_ArraysInDataOut`), a second tile naming the same `#/scanalyze` page by the Scanalyzer's build path; it and the README that walked through the Scanalyzer file by file are at commit `4f3aa38`.

## Change it

Edit `PODS/POD.THIN/OS/Scanalyzer Scan/display.json` — the one source — then regenerate the Launch Pad snapshot (`python3 PODS/POD.THIN/WEB.Frontend-Assets/.apk.scripts/build_os_manifests.py`). Moving this folder means changing that display's `launcher`.

**Remote repository**: `https://github.com/LikeDotAudio/APK.softapp.PROCESSOR.Arrays-In-Data-Out.git` — a submodule of the monorepo.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).
