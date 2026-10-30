# Arrays In & Data Out (`PROCESSOR.Arrays-In-Data-Out`)

> **Type**: `web` Softapp Launcher Manifest Entry  
> **Target App Route**: `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze`

---

## 📌 Architectural Purpose & Role

This directory is a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher. It holds two files: this README and `display.json`.

### Why this directory contains no executable source code
- **UI**: the screen is the `scanalyze` tab of the Scanalyzer single-page app in [`SCANALYZER.Like.audio`](../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front) — `Web_Front/src/components/ScanalyzeTab/ScanalyzeTab.tsx` (browser) and `TauriScan.tsx` (desktop build).
- **Engine**: in the browser, audio is analyzed by the `wasm_analyzer` WebAssembly package in a Web Worker (`Web_Front/src/wasmWorker.ts`); the crate `Web_Front/wasm_analyzer/` wraps the shared Rust analyzer [`PROCESSOR.SampleAnalyzer`](../PROCESSOR.SampleAnalyzer). The desktop (Tauri) build runs the same analyzer natively.
- **Arrays in**: a folder of audio files the user picks (File System Access API, or a file input where that is not supported).
- **Data out**:
  - one `.PEAK` JSON sidecar per audio file, written beside it when the browser grants write access (`writePeakSidecar` in `Web_Front/src/audioLinking.ts`);
  - `sample_cloud_manifest.json`, the slim manifest of the whole library, at the folder root (`Web_Front/src/manifest.ts`);
  - optionally, slimmed records posted in chunks of 250 to `<base>/api/upload_peak.php` (`Web_Front/src/peakUpload.ts`).
- **Manifest**: this folder registers `Arrays In & Data Out` on the WebPortal launch grid via `display.json` (`id: Scanalyzer_ArraysInDataOut`, group `Scanalyzer`, sub-group `0 · The Application`).

### How it opens
`?solo=1` tells the Scanalyzer build to draw only this one screen inside an APK:OS window (`Web_Front/src/soloWindow.ts`); `#/scanalyze` selects the tab, and is also the default when the hash names no known tab (`Web_Front/src/App.tsx`).

---

## ⚙️ Manifest Metadata

- **Description**: EXECUTION: DEVICE UNDER TEST — Array processor softapp. Ingests raw WAV buffer arrays, executes Rust WASM feature extraction, and emits parsed JSON/PEAK data arrays.
- **Arrays In**: `['file_handle_array', 'wav_pcm_buffer_array']`
- **Data Out**: `['peak_sidecar_array', 'json_manifest_output']`
- **Data Channels**: `['APK.audio/Gui/Display/ArraysInDataOut', 'apkos/scanalyzer/pipeline']`
  - The Scanalyzer front end has no MQTT client: neither channel is published by the code. Its only messages to the OS are the `{ apkos: 'scanalyzer', … }` `postMessage` hand-offs to the parent frame (`soloWindow.ts`).

---

## 🏛 Philosophy
The principles the code follows, and where it shows them:

- **Analysis results live next to the audio.** Each file gets its own `.PEAK` sidecar, paired by full relative path so the `Kick.wav` in every drum folder keeps its own. — `ScanalyzeTab.tsx` (`stem`), `audioLinking.ts`
- **Analyze once, reopen for free.** Reopening a folder reads the cached sidecars or the slim manifest back in; nothing is re-analyzed unless asked. — `App.tsx` (reopen), `TauriScan.tsx` (`open_sidecars`)
- **Say "unknown", not a placeholder.** A file at the root is filed under `''`, never a word like "folder", because the UCS classifier reads the folder as evidence. — `ScanalyzeTab.tsx` (`folderOf`)
- **One engine, two hosts.** The browser and the desktop build run the same Rust analyzer (`PROCESSOR.SampleAnalyzer`); only the shell differs. — `Web_Front/wasm_analyzer/Cargo.toml`
- **Keep going on an error.** A worker that is not ready answers each file with an error result instead of stopping the batch. — `Web_Front/src/wasmWorker.ts`
- **Where it does not hold:** the manifest declares bus channels, but the screen speaks no MQTT.

The wiki — [start here](Documentation/README.md): [PRINCIPLES](Documentation/%F0%9F%8F%9BPhilosophy/PRINCIPLES.md), [ARCHITECTURE](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/ARCHITECTURE.md), [DELIVERY](Documentation/%F0%9F%8C%8DPublishing/DELIVERY.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
