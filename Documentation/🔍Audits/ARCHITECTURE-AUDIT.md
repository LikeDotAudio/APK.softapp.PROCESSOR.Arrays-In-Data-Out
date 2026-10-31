# 🔍 Architecture audit — PROCESSOR.Arrays-In-Data-Out (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
A launcher manifest. It puts *Arrays In & Data Out* on the WebPortal grid, opening the Scanalyzer's `scanalyze` tab (`?solo=1#/scanalyze`). Was two files, `display.json` and `README.md`; now `README.md` only, no code. The behaviour it describes (WASM analysis, `.PEAK` sidecars, the manifest, PHP upload) is owned by SCANALYZER.Like.audio.

**Sampled:** every tracked file plus the wiki.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| OS display `Scanalyzer_Scan` | names this folder as its `launcher`; owns the `app` path into SCANALYZER.Like.audio | Customer–Supplier (the OS describes, this folder is the place) |
| WEB.OsApi project walker | `launcher_mirrors()` → `project-apps.json` | Conformist |

**Remediated 2026-10-30:** every improvement delivered on this repo's side — see [🌍Publishing/DELIVERY.md](../%F0%9F%8C%8DPublishing/DELIVERY.md#delivered-from-the-2026-10-30-audit). Two follow-ups sit with the OS/root (handoffs filed): the `launcher` line in `OS/Scanalyzer Scan/display.json`, and a smoke check that OS display targets resolve.

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | No code, no manifest: nothing here names another repo's build path. |
| Boundary Integrity | 3 | Nothing to wrap. |
| Duplication Control | 3 | The window is described once, by the OS display; the README links the Scanalyzer instead of re-describing it. |
| Testing & Contracts | 3 | Nothing in this repo to test; the tile's target is the OS display's (smoke check handed off). |
| Change management | 3 | README, wiki and (absent) manifest agree. |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good: honest about the bus.** No MQTT channel is declared for a screen that speaks none.
2. **Good: one description of the window.** The tile follows the OS display's `launcher` convention.
