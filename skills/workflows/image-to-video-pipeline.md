---
name: pixverse:image-to-video-pipeline
description: Animate an existing image into a video and download it
---

Use [create-video](../capabilities/create-video.md) with `--image <local-path|URL|image-id|media-path>` and a prompt describing motion. Local inputs upload for processing. Validate the completed result, then download its `video_id` with `--type video`.

If the image must first be generated, use [text-to-image-to-video](text-to-image-to-video.md). To make a character follow the movement in a reference clip, pass the image and clip to `create reference` (see [video reference](../references/video-reference.md)).
