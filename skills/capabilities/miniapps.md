---
name: pixverse:miniapps
description: Discover PixVerse MiniApps, inspect their live parameter schemas, quote and create projects, add synchronized sound to a video, and manage the generated project assets
---

# PixVerse MiniApps

PixVerse MiniApps are preset, single-purpose generators. The CLI discovers available apps and their parameter schemas from the backend; there is no bundled catalog. Always call `miniapps info <id> --json` before constructing `--params`, because apps and schemas change independently of the CLI. Exit codes follow the [execution contract](../references/execution-contract.md#waiting-and-recovery).

## Discover

`pixverse miniapps list --json` returns `{"items": [{"app_id", "name", "description", "can_create"}]}`. Apps the user cannot create are omitted.

`pixverse miniapps info <id> --json` preserves the backend payload and adds a flat `params_schema`:

| Field | Meaning |
|:---|:---|
| `name` | Key to place in the `--params` JSON object |
| `component` | Renderer component, when different from `name` |
| `required` | Whether the field must be supplied |
| `type` | `enum`, `upload`, `text`, or `unknown` |
| `options` | Allowed values for an enum |
| `max_count` / `max_video_size_mb` / `max_length` | Declared limits |
| `note` | Explanation when the type cannot be inferred |

The normalizer reports fields it cannot infer as `unknown`; it does not invent types, defaults, or enum values. Ask the user rather than guessing an `unknown` field.

## Create a project

| Flag | Notes |
|:---|:---|
| `--id <app_id>` | Required |
| `--params <input>` | Required JSON object: literal JSON, a file path, or `-` for stdin. The CLI checks JSON syntax; the backend validates fields |
| `--output <dir>` | Download the completed project's primary asset (the first video, otherwise the first image); directory only, never overwrites |
| `--quoted-credits <credits>` / `--quoted-pricing-version <version>` | Create only if the current price still matches the quote (CLI 1.5.2+) |
| `--audio-only` | With `--output`, download only the generated sound track; Seed Audio video sound only (CLI 1.5.2+) |
| `--no-wait` / `--timeout 300` | Submit only / polling limit |

Upload fields need PixVerse media paths, not local paths or URLs, except in [video sound](#add-sound-to-a-video). Upload first and use the returned `path`:

```bash
if UPLOAD=$(pixverse asset upload ./source.png --json); then
  MEDIA_PATH=$(printf '%s\n' "$UPLOAD" | jq -er '.path') || exit 1
else
  exit $?
fi

PARAMS=$(jq -nc --arg image "$MEDIA_PATH" '{image: $image, ratio: "16:9"}')
if RESULT=$(pixverse miniapps create --id magic_extend --params "$PARAMS" --no-wait --json); then
  PROJECT_ID=$(printf '%s\n' "$RESULT" | jq -er '.project_id') || exit 1
else
  RC=$?; printf '%s\n' "$RESULT" >&2; exit "$RC"
fi
pixverse task wait "$PROJECT_ID" --type miniapps --json
pixverse asset download "$PROJECT_ID" --type miniapps --dest ./output --json
```

Submitted (`--no-wait`): `{"id", "project_id", "app_id", "trace_id", "status": "submitted"}`.

Completed (waiting): `{"id", "project_id", "app_id", "status": "Completed", "status_code": 1, "url", "first_frame", "assets": [{"type", "id", "url"}], "created_at"}`, plus `trace_id` when available and `local_path` with `--output`. Here `status` is a display label; branch on `status_code`.

A download collision requires a fresh destination for the existing project's asset, not a new project submission. From CLI 1.5.2, an error after the project was accepted includes `project_id` and `next_action`: recover that project and do not resubmit.

## Quote a project

`pixverse miniapps quote --id <app_id> --params <input> --json` (CLI 1.5.2+) validates the inputs and returns `cost_credits`, `has_enough_credits`, `pricing_version` when available, and the resolved `args`. It creates no project and spends no credits.

To create at the quoted price, pass the returned `args` as `--params` with `--quoted-credits` and `--quoted-pricing-version`. If the price changed, creation fails with exit 6 before submission: request a new quote and show the new price to the user. Insufficient credits exit 4.

## Add sound to a video

`sound_effect_generator` with `"model": "seed-audio-1-5"` (CLI 1.5.2+, global only) generates sound synchronized to a video. Price depends on the video duration.

| `--params` key | Value |
|:---|:---|
| `model` | `seed-audio-1-5` |
| `video` | Required. One MP4 or MOV, `4`–`360s`, at most 200 MiB |
| `sound_effect_content` | Optional description of the sound, up to 10,000 characters |
| `original_sound` | `true` keeps the original audio; default `false` |
| `reference_audio_paths` | Optional list of up to 6 clips, each `2`–`30s` and at most 15 MB. Mention every clip in `sound_effect_content` as `@Audio 1`, `@Audio 2`, and so on |

`video` and `reference_audio_paths` accept local files, HTTPS URLs, asset IDs, or media paths; the CLI uploads local files and URLs. Other keys are rejected.

```bash
QUOTE=$(pixverse miniapps quote --id sound_effect_generator \
  --params '{"model":"seed-audio-1-5","video":"./scene.mp4","sound_effect_content":"Footsteps on gravel and distant thunder"}' --json) || exit $?
ARGS=$(printf '%s\n' "$QUOTE" | jq -ec '.args') || exit 1
CREDITS=$(printf '%s\n' "$QUOTE" | jq -er '.cost_credits') || exit 1
PRICING=$(printf '%s\n' "$QUOTE" | jq -er '.pricing_version') || exit 1

pixverse miniapps create --id sound_effect_generator --params "$ARGS" \
  --quoted-credits "$CREDITS" --quoted-pricing-version "$PRICING" --output ./output --json
```

`--output` downloads the finished video. Add `--audio-only` to download the sound track instead; it needs `--output` and cannot be combined with `--no-wait`. The completed result lists both the video and the track in `assets`; the track has a `url` but no asset ID.

## Manage a project

MiniApp projects use `project_id` and always need an explicit `--type miniapps` (they are excluded from type auto-detection):

```bash
pixverse task status 987654 --type miniapps --json
pixverse asset info 987654 --type miniapps --json
pixverse asset delete 987654 --type miniapps --json
```

See [task-management](task-management.md) and [asset-management](asset-management.md) for those commands.
