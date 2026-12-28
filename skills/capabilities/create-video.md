---
name: pixverse:create-video
description: Create AI videos from text prompts (T2V), images (I2V), or reference media
---

# Create Video

For text-to-video use `create video --prompt`; add `--image` for image-to-video. For `create reference` with image/video/audio references, read [reference generation](../references/video-reference.md) only; do not load it for a normal text/image-to-video request. For Seedance 480p Drafts and paid 1080p or 4K Final creation, read [Draft and Final](../references/seedance-draft-final.md).

V7, V7 Flash and V7 Draft do not support Relax. For paid Finals, see [V7 Draft and Final](../references/video-models.md#v7-draft-and-final). For other models, check Relax availability in the [execution contract](../references/execution-contract.md#relax-mode).

## Parameter discovery

Query only the selected mode and model:

```bash
pixverse capabilities create video --model pixverse-v7 --json
```

Use the installed result for supported flags, defaults, enums, and limits. Without it (CLI before 1.4.0), use `pixverse create video --help` and the [static video model reference](../references/video-models.md), which also covers mode- and region-specific behavior. Preserve the user's chosen model and parameters.

## create video -- Flags

| Flag | Description | Values / Default |
|:---|:---|:---|
| `--prompt <text>` | Prompt text | required, except image-to-video with standard V7, V7 Draft or Kling 4.5 Preview |
| `--image <input>` | Image input (enables I2V): local file, HTTPS URL, image ID, or media path | pass an existing image ID or media path to skip upload |
| `-m, --model <model>` | Video model | `pixverse-v7` by default (CLI 1.5.0+); see discovery above |
| `-d, --duration <sec>` | Duration in seconds | model-specific (default `5`) |
| `-q, --quality <q>` | Video quality | model-specific |
| `--aspect-ratio <ratio>` | Aspect ratio | model-specific; some models accept `auto` or force it for I2V |
| `--seed <number>` | Random seed | any integer |
| `--count <number>` | Number of generations | `1`–`4` |
| `--audio` / `--no-audio` | Enable or disable audio generation | default on for supported models |
| `--multi-shot` / `--no-multi-shot` | Enable or disable multi-shot mode | model-dependent |
| `--off-peak` | Use off-peak pricing | model-dependent flag |
| `--idempotency-key <key>` | Stable safe-retry key; see execution contract | optional |
| `--no-wait` / `--timeout <sec>` / `--json` | Standard flags | timeout `300` |

## Create one video

Submit once and preserve the result; the [execution contract](../references/execution-contract.md) covers batch or partial results, waiting, retries, and media inputs.

```bash
if RESULT=$(pixverse create video --prompt "$PROMPT" --model pixverse-v7 --count 1 --json); then
  VIDEO_ID=$(printf '%s\n' "$RESULT" | jq -er 'select(.status == "completed") | .video_id // empty') || exit 1
else
  RC=$?
  printf '%s\n' "$RESULT" >&2
  exit "$RC"
fi
```

To animate an image, add `--image "$IMAGE_INPUT"`. Upload limits and prompt length checks are in [media inputs](../references/execution-contract.md#media-inputs-and-reuse).

## Continue only when needed

- Download the result: [text-to-video workflow](../workflows/text-to-video-pipeline.md).
- Multiple outputs or parallel requests: [batch creation](../workflows/batch-creation.md).
- Upscale or add audio: [video production](../workflows/video-production.md).
- Edit an existing video with a prompt: [edit video](edit-video.md).
