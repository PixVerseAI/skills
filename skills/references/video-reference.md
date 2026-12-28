# Video reference generation

Read for `create reference` image/video/audio inputs. Query `pixverse capabilities create reference --model <id> --json` first; the constraints below are a fallback. Keep supplied model and media choices. V7, V7 Flash and V7 Draft do not support Relax. For paid Finals, see [V7 Draft and Final](video-models.md#v7-draft-and-final). For other models, check Relax availability ([execution contract](execution-contract.md#relax-mode)); for `seedance-2.5-480draft`, read [Draft and Final](seedance-draft-final.md). To change the content of one source video, use [edit video](../capabilities/edit-video.md).

## create reference -- Flags

| Flag | Description | Values / Default |
|:---|:---|:---|
| `--images <inputs...>` | Image references | file path, HTTPS URL, image ID, or media path |
| `--videos <inputs...>` | Video references (models with a video column in the matrix) | file path, HTTPS URL, video ID, or media path |
| `--audios <inputs...>` | Audio references (models with an audio column in the matrix) | file path, HTTPS URL, audio ID, or media path |
| `--prompt <text>` | Prompt text | required, except V7 with audio-only references |
| `-m, --model <model>` | Video model | `pixverse-v7` by default (CLI 1.5.0+); see matrix |
| `-q, --quality <q>` | Video quality | model-specific; see [video model reference](video-models.md) |
| `--aspect-ratio <ratio>` | Aspect ratio | model-specific; see [framing and duration](#framing-and-duration) |
| `-d, --duration <seconds-or-auto>` | Duration | `auto` only with a video reference, on the models noted below |
| `--task-type <type>` | Seedance 2.5 / 2.5 Flash / 2.5 Draft task intent | `auto` (default), `reference`, `edit`, `extend`; rejected for other models |
| `--audio` / `--no-audio` | Enable or disable audio generation | model-dependent |
| `--count <number>` | Number of generations | `1`–`4`; Seedance 2.5 Flash always creates one |
| `--seed <number>` | Random seed | any integer |
| `--off-peak` | Use off-peak pricing | V6 and C1 only |
| `--idempotency-key <key>` | Stable safe-retry key; see execution contract | optional |
| `--no-wait` / `--timeout <sec>` / `--json` | Standard flags | timeout `300` |

Assets keep flag order and are labeled per type in the prompt: `@image1`, `@video1`, `@audio1`, and so on.

## Reference media matrix

| Model | Images | Videos | Audios | Limits |
|:---|:---|:---|:---|:---|
| PixVerse V7, Flash and Draft (`pixverse-v7`, `pixverse-v7-flash`, `pixverse-v7-480draft`) | max 30, under 400 MP total | max 5 | max 5 | video and audio clips each `3`–`30s`; separate `30s` totals for video and audio |
| V6 (`v6`) | max 10 | max 2 | no | MP4/MOV, each `1`–`15s`; the total is rounded up once and must be ≤ `15s` |
| PixVerse C1 (`pixverse-c1`) | max 7 | no | no | image-only |
| Seedance 2.6 (`seedance-2.6`, CLI 1.5.2+) | max 30 | max 10 | max 10 | max 50 inputs; MP4/MOV videos and audio clips each `2`–`30s`; separate `30s` totals |
| Seedance 2.6 Flash (`seedance-2.6-flash`, CLI 1.5.3+) | max 10 | max 5 | max 5 | max 20 inputs; durations as Seedance 2.6 |
| Seedance 2.5 and Draft (`seedance-2.5`, `seedance-2.5-480draft`) | max 30 | max 10 | max 10 | max 50 inputs; videos each `4`–`30s`, total ≤ `30s`; audio total ≤ `30s` |
| Seedance 2.5 Flash (`seedance-2.5-flash`) | max 10 | max 5 | max 5 | max 20 inputs; videos as Seedance 2.5; audio clips each `2`–`30s`, total ≤ `30s` |
| Seedance 2.0 variants (`seedance-2.0-standard`, `seedance-2.0-fast`, `seedance-2.0-mini`) | max 9 | max 3 | max 3 | MP4/MOV videos and audio clips each `2`–`15s`; separate `15s` totals |
| Muse Video 2 (`muse-video-2`, CLI 1.5.2+) | max 20 | max 5 | max 5 | videos each at least `4s`, total ≤ `30s`; only the first `30s` of each audio clip is used |
| MiniMax H3 (`minimax-h3`) | max 9 | max 3 | max 3 | videos and audio clips each `2`–`15s`; separate `15s` totals; each audio clip is rounded up to a whole second before totaling |
| MiniMax H3 Max (`minimax-h3-max`) | max 9 | max 3 | max 3 | as H3, with max **12 total** inputs |
| Wan 3.0 (`wan-3.0`) | max 10 | max 5 | max 5 | max 20 inputs; videos and audio clips each `1`–`15s`; separate `15s` totals |
| HappyWan (`happywan`, CLI 1.4.27+) | max 50 | max 10 | max 10 | max 70 inputs; videos each `2`–`45s`, total ≤ `45s` |
| Gemini Omni (`gemini-omni-flash`) | max 5 | max 1 | no | MP4/MOV `1`–`10s` |
| Kling 4.0 (`kling-4.0`) | max 10 | max 5 | no | MP4/MOV each `3`–`30s`, total ≤ `30s` |
| Grok Imagine (`grok-imagine`) | `1`–`7` in image mode | exactly 1 in video mode | no | images and video are mutually exclusive; MP4 `1`–`8.7s` |

At least one image, video, or audio clip is required. Audio-only input works on V7, the Seedance 2.6 models, Muse Video 2, Wan 3.0, and HappyWan; the other audio-capable models need an image or video with audio. Count and combination checks run before upload. Format, size, and duration checks run locally when metadata is known; the service validates video dimensions and opaque media paths. Video uploads are limited to 200 MiB per file.

## Framing and duration

- **V7:** exactly one reference video sets duration and aspect ratio to `auto` by default, even with images or audio; each can be set independently. One image and no other media defaults only the aspect ratio to `auto`. Otherwise the defaults are 5 seconds and `16:9`.
- **V6:** with image or video references, `auto` (default) or a fixed ratio. A video locks `--duration auto`.
- **Seedance 2.5 and 2.6 models:** without video, fixed ratios (default `16:9`). With video, duration defaults to `auto` and locks framing to `auto`. A fixed `4`–`30s` duration allows fixed ratios on all of them, and `auto` on all except Seedance 2.5 Flash.
- **Muse Video 2:** the first video (`@video1`) is edited and any other videos are references. With video, framing defaults to `auto` and accepts a fixed ratio; without video, fixed ratios (default `16:9`). Duration is always a fixed `4`–`30s` (default 5), and `--duration auto` is rejected. Billed seconds are the output duration plus the combined input video duration, rounded up once.
- **MiniMax H3:** with an image, `auto` or a fixed ratio, default `16:9`. Without images, `auto` is rejected.
- **MiniMax H3 Max:** `auto` (default, ignoring a saved ratio) or a fixed ratio; fixed `5`–`15s` duration even with video.
- **Wan 3.0:** default `auto`. A video defaults the duration to `auto`; a fixed duration is capped at `floor(30 - known reference-video duration)`.
- **Gemini Omni:** a video sets the duration to `auto`.
- **Kling 4.0:** also accepts `auto`; default `16:9`. A video does not change the output duration (`3`–`30s`).
- **Grok Imagine:** image mode uses a `1`–`10s` output. A video sets duration and framing automatically, and no ratio is sent.

Where `--duration auto` is locked, a fixed duration is an error; without a video reference, `auto` is invalid.

## Examples

```bash
# V7 with image, video and audio references
pixverse create reference --images ./character.png --videos ./motion.mp4 --audios ./dialogue.mp3 \
  --prompt "@image1 follows the movement in @video1 and speaks with @audio1" --quality 1080p --json

# Seedance 2.5 mixed references
pixverse create reference --model seedance-2.5 \
  --images ./character.png --videos ./motion.mp4 --audios ./dialogue.mp3 \
  --prompt "@image1 follows @video1 and speaks with @audio1" \
  --quality 1080p --duration auto --aspect-ratio auto --task-type edit --json

# Muse Video 2: edit the first video, using the second as a reference
pixverse create reference --model muse-video-2 --videos ./scene.mp4 ./style.mp4 \
  --prompt "Restyle @video1 to match @video2" --duration 8 --json

# V6 video references; duration locked to auto
pixverse create reference --model v6 --videos ./shot1.mp4 ./shot2.mov \
  --duration auto --prompt "Turn the scene into a rainy night" --json

# MiniMax H3 Max video + audio
pixverse create reference --model minimax-h3-max \
  --videos ./motion.mp4 --audios ./dialogue.mp3 \
  --prompt "Follow @video1 with the delivery reference in @audio1" \
  --quality 768p --duration 10 --json
```

Follow the [execution contract](execution-contract.md) for results, waiting, and partial failure. Return to [create video](../capabilities/create-video.md).
