# Arrays In and Data Out user manual

## Purpose
This repository names a processing step: audio data goes in, measured data comes out. The step is the
**Scanalyze** tab of the Scanalyzer. This repository holds no code.

## Before you start
- You need a folder of sound files, or the public demo pack.

## Use the step
1. Open the **Scanalyzer** application.
2. Select the **SCANALYZE** tab.
3. Select **Scan a New Directory...** and pick a folder.
4. Wait while the browser measures each file.
5. Open the other tabs to see the results.

## The screen
![Scanalyze tab shown on its own](../📸Shots/scanalyze-solo.png)

The picture shows the tab opened on its own, with the demo button.

## What goes in and out
| In | Out |
|---|---|
| Audio files of a folder | One `.PEAK` record for each file |
| Existing `.PEAK` records | A cloud of samples and a manifest |

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| No tile for this folder | The tile was retired on 2026-11-11 | Open the Scanalyzer application. |
| A file is missing from the results | The format is not decoded | Read the scan log for skipped files. |

## Limits
- The audio stays in the browser unless you choose to send data.
- To restore a tile, an OS display must name this folder as its `launcher`.
