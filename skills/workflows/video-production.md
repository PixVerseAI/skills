---
name: pixverse:video-production
description: Upscale a video and optionally add voiceover or music
---

Reuse an existing video file or completed video ID when provided; do not regenerate it. Only when the task needs a new source video, generate using [create-video](../capabilities/create-video.md) or [edit-video](../capabilities/edit-video.md).

1. If requested, upscale via [post-process-video](../capabilities/post-process-video.md). Validate success and replace the working video ID. Default create calls already wait.
2. Reuse a supplied local video file. For a generated or remote asset ID, download once with `pixverse asset download <id> --type video --dest <directory> --json`; retain the returned `file` path.
3. Reuse supplied voiceover/music files directly. Generate new audio only when requested and no suitable supplied audio is available, using [create-voice](../capabilities/create-voice.md) or [create-music](../capabilities/create-music.md). A preset voice needs `--voice-id <preset-id>` (or `--provider-voice-id`). For sound effects or ambience synchronized to the video, use [video sound](../capabilities/miniapps.md#add-sound-to-a-video), which returns a finished video and needs no muxing.

For example, after choosing a compatible voice:

```bash
pixverse create voice --text "Welcome to the forest" --voice-id "$VOICE_ID" --output "$AUDIO_FILE" --json
```

After confirming both files exist and the preceding commands succeeded, replace the original audio explicitly:

```bash
ffmpeg -n -i "$VIDEO_FILE" -i "$AUDIO_FILE" -map 0:v:0 -map 1:a:0 -c:v copy -af apad -c:a aac -shortest "$FINAL_FILE"
```

Here audio is padded with silence or trimmed to the video duration, preserving the whole video. If the user wants original audio retained under music/voice, mix the tracks with an explicit `amix` filter instead of replacing them; inspect whether the video has an audio stream first. Choose distinct input/output paths in a task-specific directory. Check ffmpeg availability before local post-processing; follow existing user authorization for dependency installation.
