# Image model fallback reference

Read when installed capability discovery is unavailable or to compare model-specific limits. Prefer `pixverse capabilities create image --model <id> --json`. This static reference describes CLI 1.5.6.

| Model | `--model` value | Resolution | Aspect ratio | Max I2I refs |
|:---|:---|:---|:---|---:|
| Seedream 5.5 | `seedream-5.5` (CLI 1.5.0+) | `1080p` `1.5k` `1440p` | `auto` `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 10 |
| GPT Image 2.5 Flare | `gpt-image-2.5-flare` | `1080p` `1440p` `2160p` | `1:1` `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `2:1` `1:2` `21:9` | 16 |
| GPT Image 2.5 Sunburst | `gpt-image-2.5-sunburst` | `1080p` `1440p` `2160p` | same as Flare | 16 |
| GPT Image 2.6 Flare / Sunburst | `gpt-image-2.6-flare`, `gpt-image-2.6-sunburst` (CLI 1.4.22+) | `1080p` `1440p` `2160p`; GIF frame sizes, see [GPT Image 2.6](#gpt-image-26) | same as Flare | 16 (0 for SVG) |
| GPT Image 2 | `gpt-image-2.0` | `1080p` `1440p` `2160p` | same as Flare | 9 |
| Muse Image 2 | `muse-image-2` | `1440p` | `1:1` `5:4` `4:3` `3:2` `16:9` `2:1` `21:9` `4:5` `3:4` `2:3` `9:16` `1:2`, plus `auto` with references | 10 |
| Nano Banana 3 | `gemini-nano-banana-3` (default in CLI 1.5.6) | `1080p` `1440p` `2160p` `4320p` | Seedream 5.5 ratios plus `1:4` `4:1` `1:8` `8:1` | 14 |
| Qwen Image | `qwen-image` | `720p` `1080p` | `1:1` `16:9` `9:16` `4:3` `3:4` `5:4` `4:5` `3:2` `2:3` `21:9` | 3 |
| MiniMax H3 Image | `minimax-h3-image` (CLI 1.4.20+) | `1080p` `1440p` `2160p` | same as Seedream 5.5 | 16 |
| Seedream 5.0 Pro | `seedream-5.0-pro` | `1080p` `1440p` | same as Seedream 5.5 | 10 |
| Seedream 4.0 | `seedream-4.0` | `1080p` `1440p` `2160p` | same as Seedream 5.5 | 6 |
| Gemini 2.5 Flash (aka Nanobanana) | `gemini-2.5-flash` | `1080p` | same as Seedream 5.5 | 3 |
| Gemini 3.0 (aka Nano Banana Pro) | `gemini-3.0` | `1080p` `1440p` `2160p` | same as Seedream 5.5 | 9 |
| Nano Banana 2.1 | `gemini-nano-banana-2.1` | `1080p` `1440p` `2160p` | Seedream 5.5 ratios plus `1:4` `4:1` `1:8` `8:1` | 14 |
| Gemini 3.1 Flash (aka Nano Banana 2) | `gemini-3.1-flash` | `512p` `1080p` `1440p` `2160p` | same as Seedream 5.5 | 9 |
| Gemini 3.1 Flash Lite (aka Nano Banana 2 Lite) | `gemini-3.1-flash-lite` | `1080p` | same as Seedream 5.5 | 14 |
| Krea 3 | `krea-3` (CLI 1.4.28+) | `1080p` `1440p` `2160p` | `1:1` (default) `4:5` `3:4` `2:3` `9:16` `5:4` `4:3` `3:2` `16:9` `21:9`; `auto` only with a reference image | 8 |
| Krea 2 | `krea-2` (CLI 1.4.28+) | `1080p` | `1:1` (default) `4:3` `3:2` `16:9` `2.35:1` `4:5` `3:4` `2:3` `9:16` | 1 |
| Kling Image 4.0 | `kling-image-4.0` (CLI 1.4.22+) | `1440p` (default) `2160p` `4320p`; long layouts `1080p` (default) `1440p` | `auto` (default) `16:9` `9:16` `1:1` `4:3` `3:4` `3:2` `2:3` `21:9`; long layouts automatic only | 10; webpage 2; e-commerce 3 |
| Kling Image O3 | `kling-image-o3` | `1080p` `1440p` `2160p` | `16:9` `9:16` `1:1` `4:3` `3:4` `3:2` `2:3` `21:9` | 10 |
| Kling Image V3 | `kling-image-v3` | `1080p` `1440p` | same as Kling Image O3 | 1 |
| Midjourney V8.2 / Niji V7 | `midjourney-v8.2`, `midjourney-niji-v7` (CLI 1.5.2+) | `1080p` | `1:1` (default) `16:9` `9:16` `4:3` `3:4` `3:2` `2:3` `4:5` `5:4` `21:9` | 4 |

**Region:** models and defaults differ by region. Outside `global`, query the selected region (for example `pixverse --region cn capabilities create image --json`) instead of assuming this table.

## Shared defaults and validation

- The global default model is `gemini-nano-banana-3` in CLI 1.5.6. Built-in quality is `1080p` and framing is `16:9`, except Kling Image 4.0 (`1440p` and `auto`; long layouts `1080p`), Krea 2 / Krea 3 (`1:1`), and the Midjourney models (`1:1`). Explicit flags and saved creation defaults take precedence. Muse Image 2 defaults to `1440p` and uses `auto` with references or `1:1` without them. It omits the seed and does not support Relax.
- Quality aliases are case-insensitive: `1K`=`1080p`, `1.5K`=`1.5k`, `2K`=`1440p`, `4K`=`2160p`, `8K`=`4320p`. They still require model support.
- An unsupported quality or ratio is adjusted with a warning on stderr. Unsupported models, detail levels, or backgrounds are validation errors (exit 6) raised before upload; do not retry them as transient failures.
- Reference caps (above) are validated before upload and are independent of the 1–4 output `--count`.

## Model-specific flags

| Flag | Models | Values |
|:---|:---|:---|
| `--detail-level` | GPT Image 2.5 and 2.6 Flare/Sunburst | `low` (default), `medium`, `high`, `xhigh`, `max` |
| | GPT Image 2.0 | `low`, `medium`, `high` |
| | Nano Banana 2.1 and 3 | `minimal`, `medium` (default), `high` |
| | Krea 3 | `fast` (default), `high` |
| | Krea 2 | `low`, `medium` (default), `high` |
| `--background` | GPT Image 2.5 and 2.6 Flare/Sunburst, Seedream 5.5, Nano Banana 3 | `auto` (default), `transparent`, `opaque`. On GPT Image 2.5 and Seedream 5.5 the backend chooses the file format, so a transparent background does not guarantee PNG. |
| `--output-format` | MiniMax H3 Image | `png` (default), `jpeg` (`jpg` alias), `webp` |
| | GPT Image 2.6 Flare/Sunburst | `png` (default), `jpeg` (`jpg` alias), `webp`, `gif`, `svg` |
| `--complexity` | GPT Image 2.6 Flare/Sunburst | `low`, `medium`, `high` (default); independent of `--detail-level` |
| `--frame-count`, `--frame-duration-ms` | GPT Image 2.6 with `--output-format gif` | see [GPT Image 2.6](#gpt-image-26) |
| `--image-layout` | Kling Image 4.0 | `normal` (default), `webpage`, `ecommerce_short`, `ecommerce_medium`, `ecommerce_long` |
| `--raw`, `--stylize`, `--variety`, `--mj-operation`, `--source-image-id` | Midjourney V8.2, Niji V7 | see [Midjourney](#midjourney) |

`--output-format` is case-insensitive; an invalid value falls back to `png` with a warning. Other models reject these flags. GPT Image 2.5 has no quality-specific ratio rules: `1080p + 9:16` is valid; do not upgrade quality or switch models to obtain a ratio. For `auto`, `5:4`, or `4:5`, choose a Gemini, Seedream, Qwen or H3 Image model.

## Model notes

- **Nano Banana 2.1:** `512p` is unsupported, and `--seed` is silently ignored, so seed-based reproducibility cannot be promised.
- **Nano Banana 3 (CLI 1.4.28+):** global region only. `--seed` is accepted but not sent.
- **Krea 3 and Krea 2 (CLI 1.4.28+):** framing defaults to `1:1`. Krea 3 accepts `--aspect-ratio auto` only with a reference image. `--seed` is accepted but not sent, and `--background` is unsupported.
- **Kling Image 4.0 (CLI 1.4.22+):** text-only or up to 10 references; `2K` default, `4K`, or `8K`; framing defaults to `auto`. `--seed` is accepted but not sent. `--detail-level` and `--background` are unsupported.
  - `--image-layout webpage` takes 0–2 reference images; the `ecommerce_*` layouts take 1–3 product images. Long layouts use automatic framing, so an explicit `--aspect-ratio` fails with exit 6, and support `1080p` (default) or `1440p`.
- **Seedream 5.5:** up to `1440p`; 4K is unsupported. `--detail-level` is unsupported.
- **MiniMax H3 Image (CLI 1.4.20+):**
  - Framing defaults to `16:9` like other models; pass `--aspect-ratio auto` explicitly to get automatic framing.
  - `--seed` is accepted but not sent. `--background` and `--detail-level` are unsupported.
  - References must be JPEG/PNG/WebP, at most 64 MiB, with edges of 128–8192 px and a longest/shortest edge ratio of at most 4. Originals are checked before upload compression and again after it. Existing asset IDs are checked against available metadata only.

### GPT Image 2.6

GPT Image 2.6 Flare and Sunburst (CLI 1.4.22+) are global only. `--seed` is accepted but not sent.

- **References:** up to 16, each JPEG, PNG, or WebP and smaller than 50 MiB. SVG output is text-only and rejects references.
- **JPEG:** `--background transparent` is rejected.
- **GIF:** `--quality` selects the frame size, which also sets the aspect ratio; `--aspect-ratio` is not sent, and `--background` is accepted but not sent. Sizes are `384x384` (default), `512x512`, `720x720`, `960x960`, `512x288`, `768x432`, `1024x576`, `288x512`, `432x768`, and `576x1024`. `--frame-count` is 2–16 (default 9); the service caps it at 9 for `960x960` and at 12 for `1024x576` and `576x1024`. `--frame-duration-ms` is 20–2000 in steps of 10 (default 200). Both frame flags are rejected for other formats.
- **Downloads** keep the returned media type, for example `.gif` or `.svg`. Use the returned file path.

### Midjourney

Midjourney V8.2 and Niji V7 (CLI 1.5.2+) are global only. `--seed` is accepted but not sent. `--detail-level` and `--background` are unsupported.

- **Prompt:** at most 1,024 characters. Inline Midjourney parameters such as `--ar`, `--v`, or `--stylize` in the prompt fail with exit 6; use the CLI flags.
- **Style:** `--raw` (default off), `--stylize` `0`–`1000` (default `100`), and `--variety` `0`–`100` (default `0`).
- **References:** up to 4, each PNG, JPEG, WebP, or GIF and at most 10 MB.
- **Upscale or vary a result:** pass its image ID as `--source-image-id` with `--mj-operation upscale-subtle|upscale-creative|vary-subtle|vary-strong`. This submits a new generation and returns a new `image_id`. The vary operations accept an optional `--prompt`; the upscale operations reject it. Reference images, `--aspect-ratio`, the style flags, and `--count` above 1 are rejected.

## Examples

```bash
pixverse create image --model gemini-nano-banana-2.1 --prompt "A panoramic botanical illustration" --quality 2160p --aspect-ratio 8:1 --detail-level high --json
pixverse create image --model minimax-h3-image --prompt "$PROMPT" --quality 2K --aspect-ratio auto --output-format webp --json
pixverse create image --model kling-image-4.0 --image-layout ecommerce_medium --image ./watch.png --prompt "A product page for this watch" --json
pixverse create image --model gpt-image-2.6-flare --prompt "$PROMPT" --output-format gif --quality 512x288 --frame-count 12 --json
pixverse create image --model midjourney-v8.2 --prompt "A lighthouse in heavy fog" --aspect-ratio 3:2 --stylize 250 --json
pixverse create image --source-image-id "$IMAGE_ID" --mj-operation upscale-subtle --json
```
