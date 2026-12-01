# AutoSlides Extractor CLI reference

Source of truth: `SlidesExtractor --help` and `src/clirunner.cpp` in
https://github.com/bit-admin/AutoSlides-Extractor. This file mirrors the README's
Command Line Guide.

Values not given on the command line come from the saved GUI configuration
(detection and pHash/ML thresholds) or the Slides Export defaults (`--pdf-*`,
`--video-*`). Phase flags (`--phash-*`, `--ml-classify`, `--ml-autocrop-maybe`,
`--ml-postcrop-dedup`, `--write-timeline`, `--export-*`) are always off unless given.
Boolean values accept `true`, `false`, `1`, `0`, `yes`, `no`, `on`, `off`.

## Options

| Option | Value | Description |
| --- | --- | --- |
| `--video` | path | Input video file. Required. |
| `--output` | dir | Output directory. Required. |
| `--ssim-threshold` | float | Custom SSIM threshold, for example `0.9985`. Forces custom preset behavior for the run. |
| `--enable-downsampling` | bool | `true` or `false`. |
| `--downsample-width` | int | Downsample width in pixels. |
| `--downsample-height` | int | Downsample height in pixels. |
| `--chunk-size` | int | Frame chunk size. |
| `--jpeg-quality` | int | JPEG quality from `1` to `100`. |
| `--phash-redundant` | flag | Remove redundant slides with pHash. |
| `--phash-exclusion` | flag | Compare against the saved GUI pHash exclusion list. |
| `--phash-exclusion-hashes` | CSV | Comma-separated 64-character pHash hex strings. |
| `--hamming-threshold` | int | Shared Hamming threshold for pHash duplicate and exclusion matching. |
| `--ml-classify` | flag | Run ML classification. |
| `--ml-model` | path | Custom ONNX classifier path. Omit or pass empty to use the built-in model. |
| `--ml-execution-provider` | name | `Auto`, `CoreML`, `CUDA`, `DirectML`, or `CPU`. |
| `--ml-not-slide-high` | float | High threshold for `not_slide`. |
| `--ml-not-slide-low` | float | Low threshold for `not_slide`. |
| `--ml-maybe-slide-high` | float | High threshold for `may_be_slide`. |
| `--ml-maybe-slide-low` | float | Low threshold for `may_be_slide`. |
| `--ml-slide-max` | float | Maximum `slide` probability for medium-confidence deletion. |
| `--ml-delete-maybe-slides` | bool | Whether to delete `may_be_slide` images. |
| `--ml-autocrop-maybe` | flag | Auto-crop `may_be_slide` images before deletion and keep if crop succeeds. |
| `--ml-postcrop-dedup` | flag | Re-check pHash duplicates after post-process auto-cropping. |
| `--write-timeline` | flag | Write `timeline.json` media-time map in output slide folders. |
| `--export-pdf` | flag | Also write `<output>/<name>.pdf` with the remaining slides, as Slides Export does. Not allowed with `--compatible`. |
| `--pdf-reduce-size` | bool | Crop to `--pdf-aspect`, scale to `--pdf-height` and re-encode as JPEG. Default `true`; `false` keeps every image as-is. |
| `--pdf-aspect` | ratio | `16:9` or `4:3`. Default `16:9`. |
| `--pdf-height` | int | Page height in pixels, for example `1080`, `720`, `480`, `360`; `0` = original. Default `720`. |
| `--pdf-jpeg-quality` | int | JPEG quality `1` to `100`. Default `50`. |
| `--export-video` | flag | Also write `<output>/<name>.mp4`: the slides as a video following the timeline, with the input video's audio. Implies `--write-timeline`. |
| `--video-height` | int | Video height in pixels, for example `1080`, `720`, `480`; `0` = slide size. Never scales slides up. Default `1080`. |
| `--video-crf` | int | H.264 quality `0` to `51`, lower is better (`18` high, `23` standard, `28` small). Default `23`. |
| `--video-repeat` | int | Repeat the current slide every N seconds; `0` = only at slide changes. Default `120`. |
| `--video-audio` | mode | `aac`, `opus`, `copy`, or `none` (`compress` = `aac`). Default `aac`. |
| `--video-audio-bitrate` | int | Bitrate in kbps: AAC `16` to `320` (default `48`), Opus `6` to `256` (default `16`). AAC/Opus only. |
| `--video-audio-channels` | int | `1` (mono) or `2` (stereo). Default `1`. AAC/Opus only. |
| `--video-audio-rate` | int | AAC sample rate in Hz, `8000` to `48000`; `0` = source rate (at most 48000). Default `0`. AAC only. |
| `--compatible` | flag | Electron-compatible mode (PNG slides, no `screen_` prefix, skips post-processing). |
| `--json` | flag | Emit JSON Lines events and suppress the progress bar. |
| `--help` | flag | Print help. |
| `--version` | flag | Print version. |

Rules enforced by the parser (violations exit with code 2):

- `--video` and `--output` are required.
- `--pdf-*` options require `--export-pdf`; `--video-*` options require `--export-video`.
- `--compatible` cannot be combined with `--phash-*`, `--hamming-threshold`, `--ml-*` or
  `--export-pdf`.
- `--video-audio-bitrate/-channels/-rate` only apply to `aac` or `opus`;
  `--video-audio-rate` does not apply to `opus` (always 48 kHz).
- `--ml-postcrop-dedup` without `--ml-autocrop-maybe` is silently ignored.

## JSON Lines events (`--json`)

Every line is a compact JSON object with `v` (always `1`), `event` and `ts` (ISO-8601
UTC) plus the fields below. Events go to stdout; `error` goes to stderr.

| Event | Fields |
| --- | --- |
| `start` | `schemaVersion`, `appVersion`, `video`, `output`, `ssimThreshold`, `phases` (array), `compatible`, `pid` |
| `info` | video metadata, or `kind: "warning"` + `message` |
| `frame_progress` | `percent`, `videoIndex` |
| `slides_extracted` | `count`, `slidesDir` |
| `post_progress` | `current`, `total`, `stage` |
| `trash` | `file`, `path`, `reason`, `category` (`phash_duplicate`, `phash_excluded`, `ml_not_slide`, `ml_maybe_slide`) |
| `ml_started` | execution provider in use |
| `ml_failed` | ML could not initialize or run (extraction results are kept) |
| `post_complete` | `totalRemoved`, `removedByPHash`, `removedByML` |
| `pdf_exported` | `path`, `bytes`, `pages` |
| `video_progress` | `percent` |
| `video_exported` | `path`, `bytes`, `durationSeconds`, `frames`, `chapters`, `audio` |
| `done` | `slideCount`, `slidesDir`, `exitCode` (`0`) |
| `cancelled` | run stopped by SIGINT / SIGTERM |
| `error` | `category` (`bad_args`, `bad_input`, `processing_failed`, `video_export`, `pdf_export`), `message`, `exitCode` |

Example:

```json
{"count":42,"event":"slides_extracted","slidesDir":"/out/slides_Lecture01","ts":"2026-12-01T10:00:00.000Z","v":1}
```

## Exit codes

| Code | Meaning |
| ---: | --- |
| `0` | Success. |
| `2` | Invalid command-line arguments. |
| `3` | Bad input or output path. |
| `4` | Video processing failed. |
| `5` | Post-processing failed. |
| `6` | Video export failed. |
| `7` | PDF export failed. |
| `130` | Cancelled by SIGINT, usually Ctrl-C. |
| `143` | Cancelled by SIGTERM. |

