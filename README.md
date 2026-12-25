# 🔄 Arrays In & Data Out (`PROCESSOR.Arrays-In-Data-Out`)

> **Type**: Softapp launcher place, retired as a tile on 2026-11-11 — this README and its wiki only, no manifest and no code.
> **The window**: the whole 🌌 Scanalyzer (OS display `Scanalyzer`), which opens on its **Scanalyze** tab.

Until 2026-11-11 the OS display `Scanalyzer_Scan` (🔭 Scanalyze) named this folder as its `launcher`, so the Launch Pad showed a tile here for the Scanalyzer's Scanalyze screen opened solo (`?solo=1#/scanalyze`). The owner saw it beside 🌌 Scanalyzer in Data Process › Scan and said they are "the same thing": the whole app already opens on that tab. The solo window was removed (root commit f584a82f9), so this folder no longer produces a tile. Its old display is in git history.

How the screen works — what goes in, what comes out, and where in `Web_Front/` — is the Scanalyzer's to describe: [SCANALYZER.Like.audio](../../SCANALYZER_SUITE/SCANALYZER.Like.audio) and its wiki.

Until 2026-10-30 this folder carried its own `display.json` (id `Scanalyzer_ArraysInDataOut`), a second tile naming the same `#/scanalyze` page by the Scanalyzer's build path; it and the README that walked through the Scanalyzer file by file are at commit `4f3aa38`.

## Change it

To bring a tile back here, give an OS display `"launcher": "APK:Softapps/PROCESSOR/PROCESSOR.Arrays-In-Data-Out"` and regenerate the Launch Pad snapshot (`python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`).

**Remote repository**: `https://github.com/LikeDotAudio/APK.softapp.PROCESSOR.Arrays-In-Data-Out.git` — a submodule of the monorepo.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-11-12 00:40 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).

## Documentation

- [Manual](Documentation/🧩Manual%20and%20Artifacts/MANUAL.md)
- [Contracts](Documentation/🤝Standards%20and%20Protocols/CONTRACTS.md)
- [Character](Documentation/🏛Philosophy/CHARACTER.md)
- [Development ideas](Documentation/💡Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)
