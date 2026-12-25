# Architecture — PROCESSOR.Arrays-In-Data-Out

← [Wiki home](../README.md)

## What is in this repository
`README.md` and this wiki. No code and no `display.json`.

## Where the processing happens
The **Scanalyze** tab of `SCANALYZER.Like.audio/Web_Front` reads a folder, runs the WASM analyser and writes
`.PEAK` sidecars and `sample_cloud_manifest.json`. The engine is `PROCESSOR.SampleAnalyzer`.

## Why there is no tile
`walk_project()` (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:270`) makes a tile for a folder with no manifest only
when an OS display names it with `"launcher"`. The display `Scanalyzer_Scan` did so until 2026-11-11, when the
window was removed.
