---
name: pixverse:edit-video
description: Edit an existing video with a text prompt — replace subjects, change outfits or backgrounds, restyle, or relight while the source keeps its length and framing. Use when the user wants to modify, change, or edit what appears in a video (not trim, cut, or splice). Examples — "replace the cat with a dog", "change her dress to red", "turn the afternoon into a sunset".
---

# Edit Video

`create edit` (CLI 1.5.0+) regenerates a source video from a prompt, optionally guided by reference images, videos, or audio. The source video sets the duration and framing. CLI 1.5.0 removed `create modify`, `create extend`, and `create motion-control`; use `create edit` for content changes. For trimming, cutting, or splicing, use external tools such as ffmpeg. To upscale the result, use [post-process-video](post-process-video.md).

Query the installed limits for the selected model:

```bash
pixverse capabilities create edit --model pixverse-v7 --json
```

## create edit -- Flags

| Flag | Description | Values / Default |
|:---|:---|:---|
| `--video <input>` | Source video (required), labeled `@video1`: file path, HTTPS URL, video ID, or media path | -- |
| `--prompt <text>` | Describe the edit (required) | -- |
| `--images <inputs...>` | Reference images, labeled `@image1`, `@image2`, ... | see limits below |
| `--videos <inputs...>` | Additional reference videos, Seedance only, labeled from `@video2`; must not repeat the source | see limits below |
| `--audios <inputs...>` | Reference audio clips, labeled `@audio1`, ... | see limits below |
| `-m, --model <model>` | Edit model | `pixverse-v7` (default), `seedance-2.5`, `seedance-2.5-flash`, `seedance-2.0-standard`, `seedance-2.0-fast`, `seedance-2.0-mini`, `muse-video-2` (CLI 1.5.2+) |
| `-q, --quality <q>` | Output quality | V7: `480p` (default) `720p` `1080p` `1440p`; Seedance: `720p` by default, other values per model; Muse Video 2: `720p` only |
| `--audio` / `--no-audio` | Generated audio | Seedance 2.0 only; on by default |
| `--reasoning-level <level>` | Reasoning level | V7 only; the service validates the value |
| `--idempotency-key <key>` | Stable safe-retry key; see execution contract | optional |
| `--no-wait` / `--timeout <sec>` / `--json` | Standard flags | timeout `300` |

There is no `--duration`, `--aspect-ratio`, `--count`, `--seed`, `--off-peak`, or Relax flag. Each request creates one video.

| Model | Source video | Images | Extra videos | Audios | Video total |
|:---|:---|:---|:---|:---|:---|
| PixVerse V7 | `3`–`30s` | max 10 | none | max 5 | `30s` |
| Seedance 2.5 | at least `4s` | max 30 | max 9 | max 10 | `30s`, source included |
| Seedance 2.5 Flash | at least `4s` | max 10 | max 4 | max 5 | `30s`, source included |
| Seedance 2.0 Standard / Fast / Mini | at least `4s` | max 9 | max 2 | max 3 | `15s`, source included |
| Muse Video 2 | `4`–`30s` | max 20 | none | max 5 | `30s` |

For Muse Video 2, use [`create reference`](../references/video-reference.md#framing-and-duration) instead to add reference videos or choose the output duration.

The CLI needs the exact source duration. For a media path without known metadata it asks the service; if the duration stays unknown, the command fails with exit 6 before submission. Seedance 2.0 also checks known video dimensions locally.

## Examples

```bash
pixverse create edit --video ./clip.mp4 --prompt "Turn the afternoon light into a sunset" --json

# @video1 is the source; additional Seedance video references start at @video2
pixverse create edit -m seedance-2.5 --video ./clip.mp4 --videos ./style.mp4 \
  --prompt "Match the colors of @video1 to @video2" --json
```

For Seedance edit prompts, see [seedance-prompt-optimize](seedance-prompt-optimize.md). Results, waiting, and recovery follow the [execution contract](../references/execution-contract.md); every accepted submission is a new paid task, so retry only with the same `--idempotency-key`.

## Related Skills

- `pixverse:create-video` -- create videos from text, images, or reference media
- `pixverse:post-process-video` -- upscale existing videos
- `pixverse:task-management` -- poll and manage tasks after using `--no-wait`
- `pixverse:asset-management` -- download, list, and delete completed videos
