---
name: autoslides-extractor
description: Extract slide images from lecture, presentation or screen-recording videos with the AutoSlides Extractor CLI (`SlidesExtractor`), optionally clean them up (pHash duplicates, exclusion list, ML not-slide filter, auto-crop) and export them as a PDF or as a slides-only MP4 with the original audio. Use when the user wants to turn a video into slides, a PDF handout or a compact slide video, batch-process a folder of recordings, or script AutoSlides Extractor.
---

# AutoSlides Extractor CLI

AutoSlides Extractor is a desktop app (macOS arm64, Windows x64, Linux x86_64) whose
executable doubles as a headless CLI: any command-line arguments run CLI mode, no
arguments open the GUI. Project: https://github.com/bit-admin/AutoSlides-Extractor

Pipeline: decode I-frames → two-stage SSIM slide detection → save JPEGs → optional
post-processing → optional PDF / MP4 export.

## 1. Find the executable

Try these in order and use the first that runs `--version` successfully:

1. `SlidesExtractor` on `PATH` (the wrapper; Windows: `SlidesExtractor.bat`). It is
   installed from the app: **Settings → CLI → Install CLI**. Default locations:
   `~/.local/bin/SlidesExtractor` (macOS/Linux),
   `%LOCALAPPDATA%\Programs\SlidesExtractor\SlidesExtractor.bat` (Windows).
2. The app binary directly:
   - macOS: `"/Applications/AutoSlides Extractor.app/Contents/MacOS/AutoSlidesExtractor"`
   - Linux `.deb`: `AutoSlidesExtractor` (on `PATH`, installed under `/opt/autoslides-extractor`)
   - Linux AppImage / tarball: the `.AppImage` file itself, or `./AutoSlidesExtractor` in the extracted folder
   - Windows installer: `"C:\Program Files\AutoSlides Extractor\AutoSlidesExtractor.exe"`

If none is found, tell the user to install a release from
https://github.com/bit-admin/AutoSlides-Extractor/releases (on macOS, after copying to
`/Applications`, they may need `sudo xattr -d com.apple.quarantine "/Applications/AutoSlides Extractor.app"`)
and to install the wrapper from Settings → CLI. Do not try to build it from source
unless asked.

Below, `SlidesExtractor` means whichever command you found. Run `SlidesExtractor --help`
once if you need to confirm which options this build supports.

## 2. Pick the options from what the user wants

Only `--video <file>` and `--output <dir>` are required. **Every post-processing and
export phase is opt-in** — nothing is cleaned or exported unless you pass its flag.
Detection thresholds (SSIM, downsampling, JPEG quality, pHash/ML thresholds) default to
whatever the user last saved in the GUI.

| User wants | Add |
| --- | --- |
| Just the slide images | nothing |
| Remove near-duplicate slides | `--phash-redundant` |
| Drop frames matching the saved exclusion list (logos, title cards) | `--phash-exclusion` (or `--phash-exclusion-hashes <hex>,<hex>`) |
| Drop non-slide frames (camera shots, desktop, black frames) | `--ml-classify` |
| Rescue partially-visible slides instead of deleting them | `--ml-classify --ml-autocrop-maybe` (+ `--ml-postcrop-dedup`) |
| A "clean" result (good default when the user just says "extract the slides") | `--phash-redundant --ml-classify --ml-autocrop-maybe --ml-postcrop-dedup` |
| A PDF of the slides | `--export-pdf` (writes `<output>/<video-name>.pdf`) |
| A small video of the slides with the lecture audio | `--export-video` (writes `<output>/<video-name>.mp4`; implies `--write-timeline`) |
| Smallest speech audio in that video | `--export-video --video-audio opus` |
| A machine-readable media-time → slide map | `--write-timeline` |
| More / fewer slides detected | `--ssim-threshold` (presets: `0.9990` strict, `0.9985` normal, `0.9980` loose; higher = more sensitive, more slides) |

Always add `--json` when you run it yourself, so you can parse the result.

Do not combine `--compatible` with any `--phash-*`, `--hamming-threshold`, `--ml-*` or `--export-pdf` flag
(it is a special mode for the Electron app; ignore it unless asked). All `--pdf-*`
options need `--export-pdf`; all `--video-*` options need `--export-video`.

Full option table, defaults, JSON event fields and exit codes:
[references/cli-reference.md](references/cli-reference.md).

## 3. Run it

```bash
SlidesExtractor --video "/path/Lecture 01.mp4" --output "/path/Slides" --json \
    --phash-redundant --ml-classify --ml-autocrop-maybe --ml-postcrop-dedup \
    --export-pdf
```

- Quote paths; Unicode and spaces are fine.
- A one-hour lecture typically takes from under a minute to several minutes (hardware
  decoding); video export adds more. Use a generous timeout or run it in the
  background and wait for exit — do not kill it because output is quiet for a while.
- To stop a run cleanly send SIGINT/SIGTERM (exit 130/143), never SIGKILL.
- Process one video per invocation. For a folder, loop over the files sequentially
  (each run already uses all cores and the hardware decoder); reuse the same `--output`
  so every video gets its own `slides_<name>/` subfolder.

## 4. Read the result

With `--json`, stdout is pure NDJSON: one object per line with `"event"`. stderr
carries the structured error `{"event":"error","category":...,"message":...,"exitCode":...}`
mixed with free-form library logs (ONNX Runtime, x264, debug lines) — parse only the
stderr lines that start with `{`, and don't treat the other lines as failures.

- `slides_extracted` → `count`, `slidesDir`
- `post_complete` → `totalRemoved`, `removedByPHash`, `removedByML`
- `pdf_exported` → `path`, `bytes`, `pages`
- `video_exported` → `path`, `bytes`, `durationSeconds`, `chapters`, `audio`
- `done` → `slideCount`, `slidesDir`, `exitCode: 0` (last line on success)

Ignore the high-frequency `frame_progress`, `post_progress` and `video_progress`
events unless you are showing progress. Treat any non-zero exit code as failure:
`2` bad arguments (fix the command), `3` bad input/output path, `4` processing,
`5` post-processing, `6` video export, `7` PDF export.

Report back to the user: number of slides kept, how many were removed and why, the
slides folder, and the PDF/MP4 paths.

## Output layout

```text
<output>/
  slides_<video-name>/            # kept slides: slide_<video-name>_001.jpg, ...
    timeline.json                 # with --write-timeline / --export-video
  <video-name>.pdf                # with --export-pdf
  <video-name>.mp4                # with --export-video
  .extractorTrash/                # slides removed by post-processing (recoverable)
  .extractorCrop/                 # originals of auto-cropped slides
```

Post-processing never deletes files: removed slides are moved to
`<output>/.extractorTrash/` (with `metadata.json` giving each file's `category`:
`phash_duplicate`, `phash_excluded`, `ml_not_slide`, `ml_maybe_slide`). If the user
thinks something good was removed, point them there, or to the GUI's **Slides Review**
for restoring, cropping and re-exporting. Don't empty these folders unless asked.

## Troubleshooting

- `--video-audio opus: this build has no Opus encoder` → use `--video-audio aac`.
- `ml_failed` event → the ML model could not load or run; the slides are still
  extracted. Retry with `--ml-execution-provider CPU`, or drop `--ml-classify`.
- Too many near-identical slides (progressive builds, cursor movement) → add
  `--phash-redundant`, or lower `--ssim-threshold` (e.g. `0.9980`).
- Missed slide changes (subtle edits) → raise `--ssim-threshold` (e.g. `0.9990`).
- macOS "app is damaged / unidentified developer" → the quarantine command in step 1.
- Linux AppImage FUSE error → install `libfuse2`, or add `--appimage-extract-and-run`
  as the first argument.
