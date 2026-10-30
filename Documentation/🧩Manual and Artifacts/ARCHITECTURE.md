# Architecture — PROCESSOR.Arrays-In-Data-Out

← [Wiki home](../README.md)

## What is in this repo

Two files: `display.json` (launcher id `Scanalyzer_ArraysInDataOut`, group `Scanalyzer`,
sub-group `0 · The Application`, class `execution`) and `README.md`. No code. The launcher opens

    APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze

`?solo=1` sets `SOLO` in `src/soloWindow.ts` so one screen is drawn inside an APK:OS window;
`#/scanalyze` is also the default tab when the hash names none (`TAB_IDS`, `src/App.tsx`).

## Data flow (in Scanalyzer's `Web_Front/`)

1. **Arrays in.** The user picks a folder (File System Access API, or a file input where it is
   missing). `ScanalyzeTab.tsx` keys every file by `stem` (relative path minus extension) and
   `folderOf`.
2. **Analyze.** Files go to a pool of Web Workers running `src/wasmWorker.ts`, which loads the
   `wasm_analyzer` package (built by `wasm-pack` from `wasm_analyzer/`, a thin wrapper over
   `PROCESSOR/PROCESSOR.SampleAnalyzer`). The desktop build (`TauriScan.tsx`) runs the same
   analyzer natively.
3. **Data out.**
   - one `.PEAK` JSON sidecar per file beside it (`writePeakSidecar`, `src/audioLinking.ts`);
   - `sample_cloud_manifest.json` at the folder root (`MANIFEST_FILE`, `buildManifest` in
     `src/manifest.ts`), slim records via `projectSlim`;
   - optionally, slimmed records (`slimForUpload`, `src/peakUpload.ts`) POSTed in chunks of
     `UPLOAD_CHUNK_SIZE` = 250 to `<base>/api/upload_peak.php` (`ScanalyzeTab.tsx` line 350).

## Data contract (from `display.json`)

| Field | Value | True in code? |
|---|---|---|
| `arraysIn` | `file_handle_array`, `wav_pcm_buffer_array` | Yes. |
| `dataOut` | `peak_sidecar_array`, `json_manifest_output` | Yes; the optional upload is not declared. |
| `dataChannels` | `APK.audio/Gui/Display/ArraysInDataOut`, `apkos/scanalyzer/pipeline` | No MQTT is spoken; see [PRINCIPLES](../%F0%9F%8F%9BPhilosophy/PRINCIPLES.md). |
