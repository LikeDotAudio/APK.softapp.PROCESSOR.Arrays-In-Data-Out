# Arrays In & Data Out (`PROCESSOR.Arrays-In-Data-Out`)

> **Type**: `web` Softapp Launcher Manifest Entry  
> **Target App Route**: `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze`

---

## 📌 Architectural Purpose & Role

This directory serves as a **Softapp Launcher & Manifest Declaration** for the APK.audio WebPortal launcher.

### Why this directory contains no standalone executable source code:
- **UI & Frontend Implementation**: Built directly within the consolidated Single-Page Application (SPA) frontend in [`Scanalyzer.Like.audio`](../Scanalyzer.Like.audio/Web_Front) and loaded via deep-link routes (e.g. `APK:Softapps/Scanalyzer.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze`).
- **Backend / DSP Engine**: Feature extraction and data processing are handled by high-performance Rust WASM engines in `oaRustCore` or centralized Python MQTT storage services.
- **Manifest Definition**: This folder registers `Arrays In & Data Out` on the WebPortal launch grid via `display.json`.

---

## ⚙️ Manifest Metadata

- **Description**: EXECUTION: DEVICE UNDER TEST — Array processor softapp. Ingests raw WAV buffer arrays, executes Rust WASM feature extraction, and emits parsed JSON/PEAK data arrays.
- **Arrays In**: `['file_handle_array', 'wav_pcm_buffer_array']`
- **Data Out**: `['peak_sidecar_array', 'json_manifest_output']`
- **Data Channels**: `['APK.audio/Gui/Display/ArraysInDataOut', 'apkos/scanalyzer/pipeline']`
