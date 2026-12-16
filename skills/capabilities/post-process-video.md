---
name: pixverse:post-process-video
description: Upscale an existing video to 4K
---

# Post-Process Video

Upscale an existing video supplied as a local file, HTTPS URL, PixVerse video ID, or media path. To change its content, use [edit-video](edit-video.md). CLI 1.5.0 removed `create extend`; to make a longer video, generate a new one with a longer duration. For a voiceover or soundtrack, generate audio with [create-voice](create-voice.md) or [create-music](create-music.md) and mux it yourself (for example with ffmpeg).

## create upscale

Upscales to `2160p`, the default and only accepted `--quality`, so the flag can be omitted.

| Flag | Description | Values |
|:---|:---|:---|
| `--video <input>` | Video file path, HTTPS URL, video ID, or media path (required) | -- |
| `-q, --quality <q>` | Target quality | `2160p` |
| `--idempotency-key <key>` | Stable safe-retry key; see execution contract | optional |
| `--no-wait` / `--timeout <sec>` / `--json` | Standard flags | -- |

## Results

Follow the [execution contract](../references/execution-contract.md) for result shapes, waiting, and recovery.

## Example

```bash
pixverse create upscale --video ./source.mp4 --json
```

For upscaling or audio composition in a deliverable, follow [video production](../workflows/video-production.md).

## Related Skills

- `pixverse:create-video` -- create videos from text or images
- `pixverse:edit-video` -- edit video content with a prompt
- `pixverse:create-voice` -- generate speech audio (TTS) to add as a voiceover
- `pixverse:create-music` -- generate a music track
- `pixverse:task-management` -- check status and wait for tasks
- `pixverse:asset-management` -- browse, download, and delete assets
