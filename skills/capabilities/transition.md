---
name: pixverse:transition
description: Create smooth transition animations between a first and a last keyframe image
---

# Transition

Animate from a first keyframe to a last keyframe: face/object morphs, scene transitions, or before/after reveals. Pass the first and last frames, in order, with `--images` (exactly two). For a longer storyboard, create one transition per consecutive pair of frames.

Relax flags are accepted; see the [execution contract](../references/execution-contract.md#relax-mode). For Seedance 480p Drafts and paid 1080p or 4K Final creation, read [Draft and Final](../references/seedance-draft-final.md).

## create transition

| Flag | Description | Values |
|:---|:---|:---|
| `--images <inputs...>` | Keyframes: local files, HTTPS URLs, image IDs, or media paths (exactly 2) | -- |
| `--prompt <text>` | Prompt to guide transition | required for the Seedance models, `minimax-h3`, `minimax-h3-max`, `wan-3.0`, `happywan`, and `kling-4.0`; optional for the others |
| `-m, --model <model>` | Video model | See the table below |
| `-q, --quality <q>` | Video quality | model-specific (see table) |
| `-d, --duration <sec>` | Duration | model-specific (default `5`; Veo `4`; Kling 4.5 Preview `10`) |
| `--count <n>` | Generations | `1`–`4`; Seedance 2.5 Flash always creates one |
| `--seed <n>` | Random seed | -- |
| `--audio` / `--no-audio` | Enable or disable audio generation | model-dependent |
| `--off-peak` | Off-peak pricing | flag |
| `--idempotency-key <key>` | Stable safe-retry key; see execution contract | optional |
| `--no-wait` / `--timeout <sec>` / `--json` | Standard flags | -- |

Framing is derived from the input images; there is no `--aspect-ratio` flag. Query `pixverse capabilities create transition --model <id> --json` for the installed CLI; the table below is a fallback.

## Transition-capable models

| Model | `--model` value | Quality | Duration | Notes |
|:---|:---|:---|:---|:---|
| PixVerse V7 | `pixverse-v7` (default, CLI 1.5.1+) | `480p` (default) `720p` `1080p` `1440p` | `3`–`60` | No off-peak |
| PixVerse V6 | `v6` | `360p` `540p` `720p` (default) `1080p` | `1`–`15` | |
| PixVerse C1 | `pixverse-c1` | `360p` `540p` `720p` (default) `1080p` | `1`–`15` | |
| Seedance 2.6 | `seedance-2.6` (CLI 1.5.2+) | `720p` (default) `1080p` `2160p` | `4`–`30` | No audio or off-peak control |
| Seedance 2.6 Flash | `seedance-2.6-flash` (CLI 1.5.3+) | `720p` (default) `1080p` | `4`–`30` | No audio or off-peak control |
| Seedance 2.5 | `seedance-2.5` | `480p` `720p` (default) `1080p` `2160p` | `4`–`30` | No audio or off-peak control |
| Seedance 2.5 Flash | `seedance-2.5-flash` | `480p` `720p` (default) | `4`–`30` | No audio or off-peak control |
| Seedance 2.5 Draft | `seedance-2.5-480draft` | `480p` | `4`–`30` | See [Draft and Final](../references/seedance-draft-final.md) |
| Seedance 2.0 Standard | `seedance-2.0-standard` | `480p` `720p` (default) `1080p` `2160p` | `4`–`15` | No off-peak |
| Seedance 2.0 Fast / Mini | `seedance-2.0-fast`, `seedance-2.0-mini` | `480p` `720p` (default) | `4`–`15` | No off-peak |
| MiniMax H3 | `minimax-h3` | `768p` `1440p` (default) | `5`–`15` | No audio or off-peak control |
| MiniMax H3 Max | `minimax-h3-max` | `480p` `768p` (default) `1080p` | `5`–`15` | No audio or off-peak control |
| Wan 3.0 | `wan-3.0` | `480p` `720p` (default) `1080p` | `2`–`30` | No off-peak |
| HappyWan | `happywan` (CLI 1.4.27+) | `480p` (default) `720p` `1080p` | `2`–`45` | No off-peak |
| Kling 4.5 Preview | `kling-4.5-preview` (CLI 1.5.1+) | `480p` (default) `1080p` | `3`–`45` (default `10`) | No audio or off-peak control |
| Kling 4.0 | `kling-4.0` | `720p` `1080p` (default) `2160p` (CLI 1.4.25+) | `3`–`30` | No audio or off-peak control |
| Kling O3 / 3.0 | `kling-o3-pro`, `kling-o3-standard`, `kling-3.0-pro`, `kling-3.0-standard` | set by model ID (omit `--quality`) | `3`–`15` | No off-peak |
| Veo 3.1 Standard / Fast | `veo-3.1-standard`, `veo-3.1-fast` | `720p` (default) `1080p` `2160p` | `4` (default) `6` `8` | `1080p` requires `8`; no off-peak |
| Veo 3.1 Lite | `veo-3.1-lite` | `720p` (default) `1080p` | `4` (default) `6` `8` | No audio or off-peak control |

Kling O3/3.0 resolution is selected entirely by the model ID; an explicit `--quality` is ignored with a warning. The `-4k` IDs support `create video` only.

## Results

Follow the [execution contract](../references/execution-contract.md) for result shapes, waiting, and recovery.

## Examples

```bash
pixverse create transition --images ./first.png ./last.png --prompt "smooth morph" --quality 1080p --duration 8 --json
pixverse create transition --model minimax-h3-max --images ./start.jpg ./end.jpg --prompt "A smooth orbiting camera move connects the scenes" --quality 768p --duration 10 --json
pixverse create transition --model seedance-2.5 --images ./start.jpg ./end.jpg --prompt "A seamless transformation" --quality 1080p --duration 20 --no-wait --json
```

## Related Skills

- `pixverse:create-video` -- create videos from text or images
- `pixverse:post-process-video` -- upscale videos
- `pixverse:task-management` -- check status and wait for tasks
- `pixverse:asset-management` -- browse, download, and delete assets
