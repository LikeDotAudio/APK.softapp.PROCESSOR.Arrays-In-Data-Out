# Architecture — PROCESSOR.Arrays-In-Data-Out

← [Wiki home](../README.md)

## What is in this repo

`README.md` and this wiki. No code, no `display.json`.

## How the tile is made

`walk_project()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py` reads every OS display; one that names
`"launcher": "APK:Softapps/PROCESSOR/PROCESSOR.Arrays-In-Data-Out"` becomes this folder's manifest
(`launcher_mirrors()`: its name, icon, description, group, sub-group and stage, plus a `route` to the OS window).
That display is `PODS/POD.THIN/OS/Scanalyzer Scan/display.json` (id `Scanalyzer_Scan`), whose `app` is

    APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze

The Scanalyzer owns that path and the `scanalyze` tab id; its own documentation describes the data flow
(folder of audio in → WASM analyser → `.PEAK` sidecars and `sample_cloud_manifest.json` out).
