# Principles — PROCESSOR.Arrays-In-Data-Out

← [Wiki home](../README.md)

This repo is a launcher **place**: a folder the Launch Pad puts a tile in. It holds no code and, since 2026-10-30, no manifest.

| Principle | Kept by | Where it breaks |
|---|---|---|
| **One description of a window.** The tile is generated from the OS display that owns the window (`PODS/POD.THIN/OS/Scanalyzer Scan/display.json`, `"launcher": "APK:Softapps/PROCESSOR/PROCESSOR.Arrays-In-Data-Out"`), never from a copy here — the convention CAPTURE.Extractor, VISUALIZER.Examiner and HARDWARE.Devices follow. | no `display.json` in this repo | The OS display's `launcher` line is the OS's change to make (filed 2026-10-30); until it lands this folder shows no tile, and the screen is still opened from the OS's own **Scanalyze** tile. |
| **Do not re-describe another repo.** What the screen does and how is the Scanalyzer's to document; this README links it. | `README.md` | — |
| **Say only what is true about the bus.** The screen speaks no MQTT, so nothing here declares a channel. | — | — |
