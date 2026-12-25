# Principles — PROCESSOR.Arrays-In-Data-Out

← [Wiki home](../README.md)

This repository holds a README and a wiki. It has no code and no manifest.

| Principle | Kept by | Where it breaks |
|---|---|---|
| **No twin cards.** Two tiles that open one screen are one tile. The solo Scanalyze window was removed (owner 2026-11-11). | commit `a7472c2`; no OS display names this folder | — |
| **One description of a window.** A tile here comes only from an OS display that names the folder, never from a copy. | `launcher_mirrors()` in `PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:235` | No display names it, so there is no tile. |
| **Do not describe another repository.** The screen belongs to the Scanalyzer. | `README.md` links it | — |
| **Say only what is true about the bus.** Nothing here declares a channel. | repository tree | — |
