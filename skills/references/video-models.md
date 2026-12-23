# Video model fallback reference

Read only when installed capability discovery is unavailable or mode-specific behavior needs clarification. Prefer `pixverse capabilities create video --model <id> --json` (or `create reference` / `create transition` / `create edit`) for flags, enums and defaults. This catalog describes CLI 1.5.3; reference-input limits are in [video reference](video-reference.md), and edit limits in [edit video](../capabilities/edit-video.md).

| Model | `--model` value | Modes | Quality | Duration | Aspect ratio (Video mode) |
|:---|:---|:---|:---|:---|:---|
| PixVerse V7 | `pixverse-v7` (default, CLI 1.5.0+) | Video, Reference, Transition, Edit | `480p` (default) `720p` `1080p` `1440p` | `3`–`60` | `16:9` `21:9` `4:3` `1:1` `3:4` `9:16` `3:2` `2:3` |
| PixVerse V6 | `v6` | Video, Reference, Transition | `360p` `540p` `720p` (default) `1080p` | `1`–`15` | `16:9` `21:9` `4:3` `1:1` `3:4` `9:16` `3:2` `2:3` |
| PixVerse C1 | `pixverse-c1` | Video, Reference, Transition | `360p` `540p` `720p` (default) `1080p` | `1`–`15` | V6 ratios except `21:9` |
| Seedance 2.6 | `seedance-2.6` (CLI 1.5.2+) | Video, Reference, Transition | `720p` (default) `1080p` `2160p` | `4`–`30` | `16:9` `4:3` `1:1` `3:4` `9:16` `21:9` |
| Seedance 2.6 Flash | `seedance-2.6-flash` (CLI 1.5.3+) | Video, Reference, Transition | `720p` (default) `1080p` | `4`–`30` | same as Seedance 2.6 |
| Veo 3.1 Standard / Fast | `veo-3.1-standard`, `veo-3.1-fast` | Video, Transition | `720p` (default) `1080p` `2160p` | `4` `6` `8` | `16:9` `9:16` |
| Veo 3.1 Lite | `veo-3.1-lite` | Video, Transition | `720p` (default) `1080p` | `4` `6` `8` | `16:9` `9:16` |
| Grok Imagine | `grok-imagine` | Video, Reference | `480p` `720p` (default) | `1`–`15` | `16:9` `4:3` `1:1` `9:16` `3:4` `3:2` `2:3` |
| Grok Imagine 1.5 | `grok-imagine-1.5` | Video (I2V only) | `480p` `720p` (default) `1080p` | `1`–`15` | derived from input image |
| Seedance 2.5 | `seedance-2.5` | Video, Reference, Transition, Edit | `480p` `720p` (default) `1080p` `2160p` | `4`–`30` | `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` |
| Seedance 2.5 Flash | `seedance-2.5-flash` | Video, Reference, Transition, Edit | `480p` `720p` (default) | `4`–`30` | same as Seedance 2.5 |
| Seedance 2.5 Draft | `seedance-2.5-480draft` | Video, Reference, Transition | `480p` | `4`–`30` | see [Draft and Final](seedance-draft-final.md) |
| Seedance 2.0 Standard | `seedance-2.0-standard` | Video, Reference, Transition, Edit | `480p` `720p` (default) `1080p` `2160p` | `4`–`15` | `16:9` `4:3` `1:1` `3:4` `9:16` `21:9` |
| Seedance 2.0 Fast / Mini | `seedance-2.0-fast`, `seedance-2.0-mini` | Video, Reference, Transition, Edit | `480p` `720p` (default) | `4`–`15` | `16:9` `4:3` `1:1` `3:4` `9:16` `21:9` |
| Muse Video 2 | `muse-video-2` (CLI 1.5.2+) | Video, Reference, Edit | `720p` | `4`–`30` | `16:9` `9:16` `1:1` `4:3` `3:4` `21:9` |
| MiniMax H3 | `minimax-h3` | Video, Reference, Transition | `768p` `1440p` (default) | `5`–`15` | `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` |
| MiniMax H3 Max | `minimax-h3-max` | Video, Reference, Transition | `480p` `768p` (default) `1080p` | `5`–`15` | `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` |
| FLUX 3 | `flux-3.0` | Video | `720p` (default) `1080p` | `5`–`20` | `auto` `21:9` `2:1` `16:9` `4:3` `1:1` `3:4` `9:16` |
| Wan 3.0 | `wan-3.0` | Video, Reference, Transition | `480p` `720p` (default) `1080p` | `2`–`30` | `auto` (default) `16:9` `4:3` `1:1` `3:4` `9:16` |
| HappyWan | `happywan` (CLI 1.4.27+) | Video, Reference, Transition | `480p` (default) `720p` `1080p` | `2`–`45` | `auto` (default) `21:9` `16:9` `4:3` `1:1` `3:4` `9:16` |
| Kling 4.5 Preview | `kling-4.5-preview` (CLI 1.5.1+) | Video, Transition | `480p` (default) `1080p` | `3`–`45` | `16:9` `21:9` `4:3` `1:1` `3:4` `9:16` |
| Kling 4.0 | `kling-4.0` | Video, Reference, Transition | `720p` `1080p` (default) `2160p` (CLI 1.4.25+) | `3`–`30` | `16:9` `9:16` `3:4` `4:3` `1:1` `21:9` |
| Kling O3 Pro / Standard | `kling-o3-pro`, `kling-o3-standard` | Video, Reference, Transition | set by model ID (omit `--quality`) | `3`–`15` | `16:9` `9:16` `1:1` |
| Kling 3.0 Pro / Standard | `kling-3.0-pro`, `kling-3.0-standard` | Video, Transition | set by model ID (omit `--quality`) | `3`–`15` | `16:9` `9:16` `1:1` |
| Kling O3 4K / 3.0 4K | `kling-o3-4k`, `kling-3.0-4k` | Video | set by model ID (omit `--quality`) | `3`–`15` | `16:9` `9:16` `1:1` |
| Google Gemini Omni | `gemini-omni-flash` | Video, Reference | `720p` | `3`–`10` | `16:9` `9:16` |

Default duration is `5`, except Veo (`4`), Gemini Omni (`8` without a reference video), and Kling 4.5 Preview (`10`). An explicit duration outside the model's list fails with exit 6. Veo 3.1 Standard and Fast need `8` seconds at `1080p`.

**Region:** models and defaults differ by region. Outside `global`, query the selected region (for example `pixverse --region cn capabilities create video --json`) instead of assuming this table.

## Behavior the registry does not express

- **Context-dependent framing:**
  - V7, the Seedance 2.5 models, and the Seedance 2.6 models use fixed ratios for text-to-video and match the source image for image-to-video.
  - V6 Reference with image or video input also accepts `auto` and defaults to it; an explicit fixed ratio is kept.
  - MiniMax H3 and H3 Max image-to-video always send `auto`, ignoring `--aspect-ratio`.
  - H3 Reference with an image accepts `auto` but defaults to `16:9` (or a saved default); without images, `auto` is rejected.
  - H3 Max Reference defaults to `auto` and ignores a saved ratio.
  - FLUX 3 image-to-video defaults to `auto`.
  - Muse Video 2 image-to-video defaults to `auto` and accepts a fixed ratio; text-to-video uses fixed ratios.
  - Kling 4.5 Preview image-to-video uses the source framing and does not accept `--aspect-ratio`.
  - Kling 4.0 Reference also accepts `auto` but defaults to `16:9`; Kling 4.0 I2V and Transition derive framing from images.
  - Grok Imagine Reference with a video derives framing from the source.
- **Reference duration and framing** with video, audio, or a single image: see [video reference](video-reference.md#framing-and-duration).
- **Prompt required:** `create video` requires a prompt, except image-to-video with Kling 4.5 Preview. Transition and Reference rules are on their pages.
- **CLI controls in Video mode:** only V6 accepts `--multi-shot`, and only V6 and C1 accept `--off-peak`. V7 always generates audio. The Seedance 2.5 and 2.6 models, Muse Video 2, H3, H3 Max, Gemini Omni, Kling 4.5 Preview, Kling 4.0, both Grok models, and Veo 3.1 Lite ignore `--audio` / `--no-audio`. Seedance 2.5 Flash always creates one video; `--count` has no effect.
- **Quality selection:** Kling O3 and 3.0 select resolution by tier (Standard `720p`, Pro `1080p`, 4K `2160p`), and an explicit `--quality` is ignored with a warning. Kling 4.0 sends quality, uses `1080p` ahead of a saved generic quality, and honors an explicit `720p` or `2160p`. The Seedance 2.6 models and Muse Video 2 reject an unsupported quality with exit 6.
- **Grok Imagine 1.5** requires `--image`; there is no text-only generation.

## Examples

```bash
pixverse create video --model pixverse-v7 --prompt "A slow aerial orbit around an alpine lake" --quality 1080p --duration 12 --aspect-ratio 21:9 --json
pixverse create video --model kling-4.5-preview --image ./portrait.png --quality 1080p --duration 15 --json
pixverse create video --model minimax-h3-max --prompt "A sweeping aerial shot across a crystalline desert" --quality 768p --duration 10 --aspect-ratio 21:9 --json
pixverse create video --model flux-3.0 --prompt "A paper lantern drifting over a moonlit canal" --quality 1080p --duration 8 --aspect-ratio 21:9 --json
```
