# Principles — PROCESSOR.Arrays-In-Data-Out

This repo is a launcher manifest; the code it opens is the `scanalyze` tab of Scanalyzer (`PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/`). Every file below is relative to that `Web_Front/`. Ecosystem rules are cited, not copied: [Soft Apps](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Soft%20Apps/readme.Soft%20Apps.md), [Data handoff](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/DATA%20HANDOFF%20PHILOSOPHY.md), [Refusal over fabrication](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Doctrine/readme.Refusal%20over%20fabrication.md).

← [Wiki home](../README.md)

| Principle | Kept by | Where it breaks |
|---|---|---|
| **Analysis results live next to the audio.** One `.PEAK` sidecar per file, paired by full relative path so the `Kick.wav` in every drum folder keeps its own. | `stem` in `src/components/ScanalyzeTab/ScanalyzeTab.tsx` (line 22); `writePeakSidecar` in `src/audioLinking.ts` (line 125) | Written only when the browser grants write access; otherwise the sidecars exist in memory only. |
| **Analyze once, reopen for free.** A reopened folder reads its sidecars or `sample_cloud_manifest.json` back; nothing is re-analyzed unless the analyzer version changed. | `manifestIsCurrent` in `src/manifest.ts` (line 79); reopen state in `src/App.tsx` (line 112); `open_sidecars` in `TauriScan.tsx` (line 300) | — |
| **Say "unknown", not a placeholder.** A root-level file is filed under `''`, never a word like "folder", because the UCS classifier reads the folder as evidence. | `folderOf` in `ScanalyzeTab.tsx` (lines 14–17) | — |
| **One engine, two hosts.** Browser and desktop run the same Rust analyzer, `PROCESSOR.SampleAnalyzer`. | `wasm_analyzer/Cargo.toml` line 15 (`oa-sample-analyzer = { path = … }`) | — |
| **Keep going on an error.** A worker that is not ready answers each file with an error result instead of stopping the batch. | `src/wasmWorker.ts` line 28 | — |
| **Say only what is true about the bus.** | `display.json` declares no `dataChannels` | The front end has no MQTT client, so the manifest promises no bus channel (the `arraysIn`/`dataOut`/`dataChannels` it once declared were dropped). Its only messages out are `{ apkos: 'scanalyzer', … }` `postMessage`s to the parent frame (`src/soloWindow.ts`). |
