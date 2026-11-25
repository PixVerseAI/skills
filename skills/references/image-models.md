# Image model fallback reference

Read when installed capability discovery is unavailable or to compare model-specific limits. Prefer `pixverse capabilities create image --model <id> --json`. This static reference describes CLI 1.4.24.

| Model | `--model` value | Resolution | Aspect ratio | Max I2I refs |
|:---|:---|:---|:---|---:|
| GPT Image 2.5 Flare | `gpt-image-2.5-flare` (global default) | `1080p` `1440p` `2160p` | `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `2:1` `1:2` `21:9` | 16 |
| GPT Image 2.5 Sunburst | `gpt-image-2.5-sunburst` | `1080p` `1440p` `2160p` | same as Flare | 16 |
| GPT Image 2.6 Flare / Sunburst | `gpt-image-2.6-flare`, `gpt-image-2.6-sunburst` (CLI 1.4.22+) | `1080p` `1440p` `2160p`; GIF frame sizes, see [GPT Image 2.6](#gpt-image-26) | same as Flare | 16 (0 for SVG) |
| GPT Image 2 | `gpt-image-2.0` | `1080p` `1440p` `2160p` | same as Flare | 9 |
| Qwen Image | `qwen-image` (CN default) | `720p` `1080p` | `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 3 |
| MiniMax H3 Image | `minimax-h3-image` (CLI 1.4.20+) | `1080p` `1440p` `2160p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 16 |
| Seedream 5.5 | `seedream-5.5` | `1080p` `1.5k` `1440p` `1800p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 10 |
| Seedream 5.0 Pro | `seedream-5.0-pro` | `1080p` `1440p` | same as Seedream 5.5 | 10 |
| Seedream 4.0 | `seedream-4.0` | `1080p` `1440p` `2160p` | same as Seedream 5.5 | 6 |
| Gemini 2.5 Flash (aka Nanobanana) | `gemini-2.5-flash` | `1080p` | same as Seedream 5.5 | 3 |
| Gemini 3.0 (aka Nano Banana Pro) | `gemini-3.0` | `1080p` `1440p` `2160p` | same as Seedream 5.5 | 9 |
| Nano Banana 2.1 | `gemini-nano-banana-2.1` | `1080p` `1440p` `2160p` | Seedream 5.5 ratios plus `1:4` `4:1` `1:8` `8:1` | 14 |
| Gemini 3.1 Flash (aka Nano Banana 2) | `gemini-3.1-flash` | `512p` `1080p` `1440p` `2160p` | same as Seedream 5.5 | 9 |
| Gemini 3.1 Flash Lite (aka Nano Banana 2 Lite) | `gemini-3.1-flash-lite` | `1080p` | same as Seedream 5.5 | 14 |
| Kling Image 4.0 | `kling-image-4.0` (CLI 1.4.22+) | `1440p` (default) `2160p` `4320p` | `auto` (default) `16:9` `9:16` `1:1` `4:3` `3:4` `3:2` `2:3` `21:9` | 10 |
| Kling Image O3 | `kling-image-o3` | `1080p` `1440p` `2160p` | `16:9` `9:16` `1:1` `4:3` `3:4` `3:2` `2:3` `21:9` | 10 |
| Kling Image V3 | `kling-image-v3` | `1080p` `1440p` | same as Kling Image O3 | 1 |

**Region:** `--region cn` defaults to `qwen-image` and allows only `qwen-image`, `minimax-h3-image`, `seedream-5.5`, and `seedream-4.0`. MiniMax H3 Image and Seedream 5.5 need CLI 1.4.24+ in CN. All other models are global only.

## Shared defaults and validation

- The global built-in default is `gpt-image-2.5-flare`. Built-in quality is `1080p` and framing is `16:9`, except Kling Image 4.0 (`1440p`, `auto`). Explicit flags and saved creation defaults take precedence. Adding an image does not select `auto`; pass it explicitly where supported.
- Quality aliases are case-insensitive: `1K`=`1080p`, `1.5K`=`1.5k`, `2K`=`1440p`, `3K`=`1800p`, `4K`=`2160p`, `8K`=`4320p`. They still require model support.
- An unsupported quality or ratio is adjusted with a warning on stderr. Unsupported models, detail levels, or backgrounds are validation errors (exit 6) raised before upload; do not retry them as transient failures.
- Reference caps (above) are validated before upload and are independent of the 1–4 output `--count`.

## Model-specific flags

| Flag | Models | Values |
|:---|:---|:---|
| `--detail-level` | GPT Image 2.5 and 2.6 Flare/Sunburst | `low` (default), `medium`, `high`, `xhigh`, `max` |
| | GPT Image 2.0 | `low`, `medium`, `high` |
| | Nano Banana 2.1 | `minimal`, `medium` (default), `high` |
| `--background` | GPT Image 2.5 and 2.6 Flare/Sunburst, Seedream 5.5 | `auto` (default), `transparent`, `opaque`. On GPT Image 2.5 and Seedream 5.5 the backend chooses the file format, so a transparent background does not guarantee PNG. |
| `--output-format` | MiniMax H3 Image | `png` (default), `jpeg` (`jpg` alias), `webp` |
| | GPT Image 2.6 Flare/Sunburst | `png` (default), `jpeg` (`jpg` alias), `webp`, `gif`, `svg` |
| `--complexity` | GPT Image 2.6 Flare/Sunburst | `low`, `medium`, `high` (default); independent of `--detail-level` |
| `--frame-count`, `--frame-duration-ms` | GPT Image 2.6 with `--output-format gif` | see [GPT Image 2.6](#gpt-image-26) |

`--output-format` is case-insensitive; an invalid value falls back to `png` with a warning. Other models reject these flags. GPT Image 2.5 has no quality-specific ratio rules: `1080p + 9:16` is valid; do not upgrade quality or switch models to obtain a ratio. For `auto`, `5:4`, or `4:5`, choose a Gemini, Seedream, Qwen or H3 Image model.

## Model notes

- **Nano Banana 2.1:** `512p` is unsupported, and `--seed` is silently ignored, so seed-based reproducibility cannot be promised.
- **Kling Image 4.0 (CLI 1.4.22+):** text-only or up to 10 references; `2K` default, `4K`, or `8K`; framing defaults to `auto`. `--seed` is accepted but not sent. `--detail-level` and `--background` are unsupported.
- **Seedream 5.5:** 4K is unsupported. `--detail-level` is unsupported, and prompts are passed through without a local length cap.
- **MiniMax H3 Image (CLI 1.4.20+):**
  - Framing defaults to `16:9` like other models; pass `--aspect-ratio auto` explicitly to get automatic framing.
  - Prompts must be nonblank and at most 20,000 Unicode code points; invalid prompts fail locally without truncation.
  - `--seed` is accepted but not sent. `--background` and `--detail-level` are unsupported.
  - References must be JPEG/PNG/WebP, at most 64 MiB, with edges of 128–8192 px and a longest/shortest edge ratio of at most 4. Originals are checked before upload compression and again after it. Existing asset IDs are checked against available metadata only.

### GPT Image 2.6

GPT Image 2.6 Flare and Sunburst (CLI 1.4.22+) are global only. Prompts are limited to 20,000 characters, and `--seed` is accepted but not sent.

- **References:** up to 16, each JPEG, PNG, or WebP and smaller than 50 MiB. SVG output is text-only and rejects references.
- **JPEG:** `--background transparent` is rejected.
- **GIF:** `--quality` selects the frame size, which also sets the aspect ratio; `--aspect-ratio` is not sent, and `--background` is accepted but not sent. Sizes are `384x384` (default), `512x512`, `720x720`, `960x960`, `512x288`, `768x432`, `1024x576`, `288x512`, `432x768`, and `576x1024`. `--frame-count` is 2–16 (default 9); the service caps it at 9 for `960x960` and at 12 for `1024x576` and `576x1024`. `--frame-duration-ms` is 20–2000 in steps of 10 (default 200). Both frame flags are rejected for other formats.
- **Downloads** keep the returned media type, for example `.gif` or `.svg`. Use the returned file path.

## Examples

```bash
pixverse create image --model gemini-nano-banana-2.1 --prompt "A panoramic botanical illustration" --quality 2160p --aspect-ratio 8:1 --detail-level high --json
pixverse create image --model minimax-h3-image --prompt "$PROMPT" --quality 2K --aspect-ratio auto --output-format webp --json
pixverse create image --model gpt-image-2.6-flare --prompt "$PROMPT" --output-format gif --quality 512x288 --frame-count 12 --json
```
