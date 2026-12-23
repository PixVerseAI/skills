---
name: pixverse:create-voice
description: Generate standalone speech, sound effects, or ambience with Seed Audio, or text-to-speech with a preset MiniMax or ElevenLabs voice. Use when the user wants a voiceover, narration, spoken line, or sound effect. The output is a standalone audio asset; to add synchronized sound to a video, use miniapps.
---

# Create Voice

Generate speech or sound with `pixverse create voice`. The result is a **standalone audio asset**; to put a voiceover on a clip, mux it yourself (for example with ffmpeg). To generate sound that matches a video, use [the sound MiniApp](miniapps.md#add-sound-to-a-video) instead. Available models differ by region; check `pixverse voice models --json`.

Choose the path by what the user needs:

- **Sound effects, ambience, or speech described in a prompt:** [Seed Audio](#seed-audio) (CLI 1.5.2+, global only). It takes no voice ID.
- **A specific preset voice:** a text-to-speech (TTS) model with `--voice-id`.

For TTS, browse models, languages, and preset voices first (no auth required):

```bash
pixverse voice models --json
pixverse voice presets --provider minimax --language en --json
```

## create voice -- Flags

| Flag | Description | Values / Default |
|:---|:---|:---|
| `--text <str>` | Text to synthesize, or the Seed Audio prompt: literal, file path, or `-` for stdin | required, except Seed Audio with `--reference-image` |
| `-m, --model <id>` | Voice model | `seed-audio-1-5` by default (CLI 1.5.2+); `speech-2.8-hd` when a voice ID is given; see table below |
| `--voice-id <id>` | PixVerse preset voice ID | from `pixverse voice presets`; TTS models need this or `--provider-voice-id` |
| `--provider-voice-id <id>` | Provider's raw voice ID (when not using a preset) | -- |
| `--language <code>` | Language code | `auto` (default); TTS only |
| `--speed <n>` | Speech speed | Seed Audio: integer `-50`–`100` (default `0`); MiniMax `0.5`–`2.0`; other ElevenLabs `0.7`–`1.2` (default `1.0`); rejected by Eleven v4 and v4 Turbo |
| `--output <path>` | Download the finished audio to this file or directory | optional |
| `--client-request-id <id>` | Caller-side request id (tracing only, not deduplication) | optional |
| `--no-wait` / `--timeout <sec>` / `--json` | Standard flags | timeout `300` |

Seed Audio only:

| Flag | Description | Values / Default |
|:---|:---|:---|
| `--reference-audio <inputs...>` | Ordered audio references | up to 6 WAV/MP3 clips, each `2`–`30s` and at most 15 MB |
| `--reference-image <input>` | One reference image, at most 10 MB | cannot be combined with `--reference-audio` |
| `--quote-only` | Return the price without generating | -- |

ElevenLabs-only:

| Flag | Description | Values / Default |
|:---|:---|:---|
| `--stability <0..1>` | Voice stability | default `0.5` |
| `--similarity-boost <0..1>` | Similarity boost | default `0.75` |
| `--style <0..1>` | Style exaggeration (**`eleven-multilingual-v2` only**) | default `0` |
| `--use-speaker-boost` / `--no-use-speaker-boost` | Speaker boost (**`eleven-multilingual-v2` only**) | default on |

MiniMax-only, except that Seed Audio also accepts `--volume` (integer `-50`–`100`, default `0`) and `--pitch` (integer `-12`–`12`):

| Flag | Description | Values / Default |
|:---|:---|:---|
| `--volume <0..10>` | Output volume | default `1.0` |
| `--pitch <-12..12>` | Pitch shift | default `0` |
| `--emotion <enum>` | Emotion preset | `happy`, `sad`, `angry`, `fearful`, `disgusted`, `surprised`, `calm`, `fluent`, `whisper`; `auto` or omission sends no emotion |

Passing a flag for the other provider fails with exit 6 before submission.

| Model | `--model` value | Provider |
|:---|:---|:---|
| Seed Audio 1.5 *(default)* | `seed-audio-1-5` (CLI 1.5.2+) | Volcengine |
| MiniMax Speech 2.8 HD | `speech-2.8-hd` | MiniMax |
| MiniMax Speech 2.8 Turbo | `speech-2.8-turbo` | MiniMax |
| Eleven v4 | `eleven-v4` (CLI 1.4.26+) | ElevenLabs |
| Eleven v4 Turbo | `eleven-v4-turbo` (CLI 1.4.26+) | ElevenLabs |
| Eleven Multilingual v2 | `eleven-multilingual-v2` | ElevenLabs |
| Eleven v3 | `eleven-v3` | ElevenLabs |
| Eleven Turbo v2.5 | `eleven-turbo-v2.5` | ElevenLabs |

Underscore forms such as `eleven_v3` are rejected. Seed Audio accepts up to 10,000 characters. For TTS models the CLI imposes no local text length cap. Do not truncate or split the user's text, and report backend validation errors.

## Seed Audio

Describe the sound in `--text` and put spoken lines in quotation marks. Seed Audio rejects voice IDs, `--language`, and the ElevenLabs and MiniMax settings other than speed, volume, and pitch.

Price depends on prompt length. `--quote-only` returns `cost_credits` and `has_enough_credits` without generating. It uploads local references, so pass existing asset IDs or media paths to avoid a second upload. With `--reference-image` and no `--text`, the CLI supplies a 44-character prompt, which is billed.

If Seed Audio is temporarily unavailable and no model was given, the CLI falls back to the default TTS model, which needs a voice ID. Pass `--model seed-audio-1-5` to avoid the fallback.

## Results

A completed result contains `audio_id` and `audio_url`; with `--output` it also includes `local_path`. Pass `--type audio` to task and asset commands. Do not resubmit after an ambiguous failure; follow the [execution contract](../references/execution-contract.md) for waiting, recovery, and [local downloads](../references/execution-contract.md#local-downloads).

## Examples

```bash
pixverse create voice --model seed-audio-1-5 --text 'A calm voice says "Hello world" over gentle rain.' --quote-only --json
pixverse create voice --model seed-audio-1-5 --text 'A calm voice says "Hello world" over gentle rain.' --output ./rain.mp3 --json
pixverse create voice --text "Welcome to the future of creative tooling." --voice-id 12345 --output ./voiceover.mp3 --json
pixverse create voice --text "Once upon a time…" --model eleven-multilingual-v2 --voice-id 67890 --stability 0.4 --style 0.6 --json
pixverse create voice --text "We did it!" --voice-id 12345 --emotion happy --speed 1.1 --json
cat script.txt | pixverse create voice --text - --voice-id 12345 --output ./narration.mp3 --json
```

To combine voice audio with a video, follow [video production](../workflows/video-production.md).

## Related Skills

- `pixverse:miniapps` -- add synchronized sound to an existing video
- `pixverse:create-music` -- generate a music track from a prompt
- `pixverse:asset-management` -- list, download, and delete audio assets (`--type audio`)
- `pixverse:task-management` -- poll audio tasks after `--no-wait` (`--type audio`)
- `pixverse:post-process-video` -- upscale video (mux voice on externally)
