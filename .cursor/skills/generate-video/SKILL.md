---
name: generate-video
description: >
  Generate a short MP4 via NexLLM MCP generate_video: text-to-video, and
  optional image-to-video where a ratio is still allowed (Seedance 1.0 and
  Dreamina 2.0). Use for "generate a video", "text to video", "Seedance",
  "Dreamina", or "NexLLM video clip". Dreamina Seedance 2.5 first-frame
  image-to-video is skill dreamina-seedance-2.5-image-to-video (omit ratio).
  One tool call creates, polls, and fetches the file.
---

# Generate video

Outcome skill: one short MP4 on NexLLM for text-to-video, and for image-to-video on families that still allow `ratio` (Seedance 1.0 and Dreamina 2.0). Call the live MCP tool `generate_video` at `https://mcp.nexllm.ai/mcp`. That single call creates the task, polls until it finishes, and fetches the file. Do not call the HTTP Videos API yourself.

First-frame image-to-video on official `byteplus/Dreamina-Seedance-2.5` is skill `dreamina-seedance-2.5-image-to-video`. That path passes `image` and omits `ratio`. Do not run it from this skill, and do not apply this skill's text-to-video `16:9` default to it.

Spend is billed to the wallet on the connected key. There is no MCP-specific surcharge. The tool result has no usage or USD fields — do not invent a billed amount.

## Prerequisites

- NexLLM MCP connected (`https://mcp.nexllm.ai/mcp`)
- OAuth completed with an API-key paste on `connect.nexllm.ai`
- Wallet balance for a billed video job
- Scope `inference:execute` (the same scope as `generate_text` and `generate_image`)
- See `nexllm-mcp` and https://docs.nexllm.ai/integrations/mcp-integration

Confirm the tool is available: `list_capabilities` includes `video-generation`, or `tools/list` includes `generate_video`. Audio stays unsupported.

## Tools

- `list_models` — required before choosing a catalog id
- `list_capabilities` — optional; `video-generation` is supported, audio is not
- `model_pricing` — optional; video rows may be empty. Empty is not a price of zero
- `generate_video` — required. The tool validates `seconds`, creates the task, polls, and GETs content

These catalog ids are not chat or image models. Do not send them to `generate_text` or `generate_image`. Do not `POST /v1/chat/completions`. Do not use the legacy path `POST /v1/video/generations`. Do not send a NexLLM key to a BytePlus host.

BytePlus is the NexLLM channel / LLM partner whose published duration policy covers this route.

## Inputs to collect

- Scene / action (subject, motion, setting)
- Duration, if the user named one (see family rules below)
- Aspect if stated (`16:9`, or `adaptive`). See aspect rules below. Do not apply a blanket `16:9` to every call
- Optional first-frame still, only for Seedance 1.0 or Dreamina 2.0 image-to-video: a public https URL or a `data:image/...;base64` data URI. Omit for text-to-video
- Watermark (default: request `watermark: false`)
- Resolution: **default and recommend `480p`**. Use `720p` or `1080p` only when the user clearly asks and accepts the higher reservation
- Family preference if they named one (Seedance 1.0 vs Dreamina)

If the user does not specify duration, omit `seconds` or pass **5**. The tool sends **5** when `seconds` is omitted. Never send `-1` unless the user explicitly wants a Dreamina model to choose the duration. If they ask for the cheapest or shortest clip, use the family minimum below instead of 5.

If the user wants Dreamina Seedance 2.5 to animate a still, stop and use `dreamina-seedance-2.5-image-to-video`.

## Models

1. Call `list_models` and pick a live **video** id for this key.
2. **Do not rely on `category` / `capability` filters** — they may be no-ops. Choose by **id / name heuristics** (`Seedance`, `Dreamina`, `byteplus/`) from the returned list.
3. **Suggested defaults after discovery**, only when that exact id is in the live list (cheapest legal 480p clip first):
   1. `byteplus/ByteDance-Seedance-1.0-pro-fast` (minimum **2** seconds)
   2. `byteplus/ByteDance-Seedance-1.0-pro` (minimum **2** seconds)
   3. `byteplus/Dreamina-Seedance-2.0-mini` (minimum **4** seconds)
   4. `byteplus/Dreamina-Seedance-2.0-fast` (minimum **4** seconds)
   5. `byteplus/Dreamina-Seedance-2.0` (minimum **4** seconds)
   6. `byteplus/Dreamina-Seedance-2.5` (minimum **4** seconds) — text-to-video in this skill. First-frame image-to-video on this id is the other skill
4. Never hardcode an id `list_models` did not return. Never use mock IDs (`mock-nexllm-*`). Never use a `Dola-Seedance-*` id.
5. Optionally call `model_pricing`. If `data` is empty, warn that there is no quote and that the video tool result will not include USD, then continue only if the user accepts wallet spend without a price.
6. If no video model is available, say so and stop.
7. If the job is first-frame image-to-video on `byteplus/Dreamina-Seedance-2.5`, stop and follow `dreamina-seedance-2.5-image-to-video`.

## Duration rules (mandatory)

Use **`seconds`**. Omitted `seconds` send **5**, never `-1`.

| Family | Catalog ids | Allowed `seconds` | Cheapest legal duration |
| --- | --- | --- | --- |
| Seedance 1.0 pro / pro-fast | `byteplus/ByteDance-Seedance-1.0-pro-fast`, `byteplus/ByteDance-Seedance-1.0-pro` | 2–12 | **2** |
| Dreamina 2.0 / fast / mini | `byteplus/Dreamina-Seedance-2.0-mini`, `byteplus/Dreamina-Seedance-2.0-fast`, `byteplus/Dreamina-Seedance-2.0` | 4–15, or `-1` | **4** |
| Dreamina 2.5 | `byteplus/Dreamina-Seedance-2.5` | 4–30, or `-1` | **4** |

These ranges follow the published duration policy of BytePlus, the NexLLM channel / LLM partner for this route.

`seconds: 2` is valid for Seedance 1.0 pro and pro-fast. The tool **rejects** `seconds: 2` for every Dreamina id locally, before any gateway call, so that shape is not billed. Do not retry a rejected Dreamina 2-second call at the same duration.

Do not pass `seconds: -1` on Seedance. Do not pass `seconds: -1` on Dreamina unless the user explicitly wants the model to choose a duration — that choice can be longer and more expensive than the minimum.

## Resolution

Default and recommend **`480p`**. Pass `size: "480p"` unless the user explicitly wants `720p` or `1080p`.

If `size` is omitted, the tool still sends `480p` on `size`, `metadata.resolution`, and `metadata.size`, so the gateway does not reserve up to 1080p. Pass `480p` explicitly when the cheap tier should be obvious in the call.

## Aspect and first frame

Pass MCP argument `image` only for image-to-video. A public https URL or a `data:image/...;base64` data URI. When `image` is set, the server sends the still only as `metadata.content` on JSON POST `/v1/videos` (a text part, then `image_url`). It is not a file upload, not `input_reference`, and not top-level content. You pass `image`. You do not build `metadata` yourself. Omit `image` for text-to-video.

`ratio` rules:

- **Text-to-video** (no `image`), every family including Dreamina 2.5: you may set `ratio` (for example `16:9` or `adaptive`). If the user did not name an aspect, pass `16:9` for text-to-video only.
- **Image-to-video on Seedance 1.0** (`byteplus/ByteDance-Seedance-1.0-pro`, `byteplus/ByteDance-Seedance-1.0-pro-fast`) **and Dreamina 2.0** (`byteplus/Dreamina-Seedance-2.0`, `byteplus/Dreamina-Seedance-2.0-fast`, `byteplus/Dreamina-Seedance-2.0-mini`): `ratio` is still allowed. Pass the aspect the user named. If they did not name one, omit `ratio` on these image-to-video calls. Do not invent `16:9` from the text-to-video example.
- **`byteplus/Dreamina-Seedance-2.5` with an image:** do not call `generate_video` from this skill. Use `dreamina-seedance-2.5-image-to-video`, which omits `ratio`. Explicit `16:9` and `1:1` are rejected on that path. The live tool rejects any caller-supplied `ratio` on Dreamina 2.5 image-to-video locally, before the gateway.

## `generate_video` arguments

| Argument | Required | Notes |
| --- | --- | --- |
| `model` | Yes | Exact catalog id from `list_models` |
| `prompt` | Yes | Text description of the clip |
| `image` | Optional | First-frame still for Seedance 1.0 or Dreamina 2.0 image-to-video: public https URL or `data:image/...;base64` data URI. Server sends it only as `metadata.content`. Omit for text-to-video. Dreamina 2.5 first-frame image-to-video is the other skill |
| `seconds` | Recommended | Family rules above. Omitted → the tool sends **5** |
| `size` | Recommended | `480p` (default), `720p`, or `1080p`. Omitted → the tool sends **480p** |
| `ratio` | Optional | Text-to-video may set this (default `16:9` when the user names no aspect). Image-to-video may set it for Seedance 1.0 and Dreamina 2.0 when the user named an aspect. Never send it on Dreamina 2.5 with an image |
| `watermark` | Optional | Defaults to `false` |
| `poll_timeout_sec` | Optional | How long the tool polls. Default **180**, maximum **600**. Short 480p clips often finish in under two minutes; Dreamina can be slower |

Text-to-video example for Seedance 1.0 pro-fast at the 2-second minimum, and only after `list_models` returned that id. `ratio` `16:9` here is the text-to-video default when the user did not name an aspect. Do not copy that `ratio` onto a Dreamina 2.5 call that includes `image`.

```json
{
  "model": "byteplus/ByteDance-Seedance-1.0-pro-fast",
  "prompt": "A red ball rolls across a table.",
  "seconds": 2,
  "size": "480p",
  "ratio": "16:9",
  "watermark": false
}
```

Dreamina **text-to-video** uses the same shape with `"seconds": 4` (or higher, within that family's range) and may include `ratio`. That includes `byteplus/Dreamina-Seedance-2.5` when there is no `image`.

Image-to-video on Dreamina 2.0, only after `list_models` returned that id, and only with a ratio the user named (here, `16:9`). Seedance 1.0 image-to-video uses the same `image` field; Seedance 1.0 may use `seconds` from 2. Omit `ratio` when the user did not name an aspect.

```json
{
  "model": "byteplus/Dreamina-Seedance-2.0",
  "prompt": "The bottle turns slowly on the table.",
  "image": "https://example.com/first-frame.png",
  "seconds": 4,
  "size": "480p",
  "ratio": "16:9",
  "watermark": false
}
```

Replace `image` with the user's public https URL or a `data:image/...;base64` data URI. Dreamina 2.5 with an image is not this example. Use `dreamina-seedance-2.5-image-to-video` and omit `ratio`.

## Result shape

The tool returns MCP **text** content whose body is JSON. The MP4 is not inlined as base64. There is no upstream video URL. Retrieve JSON has no usage or USD — do not invent a billed amount.

```json
{
  "model": "byteplus/ByteDance-Seedance-1.0-pro-fast",
  "id": "task_...",
  "object": "video",
  "status": "completed",
  "progress": 100,
  "seconds_requested": 2,
  "size": "480p",
  "content_type": "video/mp4",
  "filename": "task_....mp4",
  "byte_length": 612000,
  "download_ref": {
    "method": "GET",
    "path": "/generated-videos/...",
    "expires_at": "2026-11-13T12:00:00.000Z",
    "content_type": "video/mp4"
  }
}
```

`id` is the gateway task id. `download_ref` is a short-lived file on `mcp.nexllm.ai`. It is not a field on the poll JSON and not an upstream provider URL. `byte_length` is whatever the tool returns; do not assume a fixed size.

## Download the MP4

When status is `completed`, fetch the clip with **GET** and the **same Bearer token** the MCP session already uses (the OAuth access token, not a NexLLM API key on this host). The reference is valid for **15 minutes**.

`GET https://mcp.nexllm.ai` + `download_ref.path` (for example `https://mcp.nexllm.ai/generated-videos/{id}`).

A successful download is HTTP 200 and `Content-Type: video/mp4`. After expiry, or if the id is unknown, the server returns HTTP 404. Unauthenticated requests are rejected. Do not use `HEAD`. Save the file before `download_ref.expires_at`.

## Workflow

1. If the user wants first-frame image-to-video on Dreamina Seedance 2.5, switch to `dreamina-seedance-2.5-image-to-video` and stop this skill.
2. Collect the scene. Pick a legal `seconds` value: the user's duration if it is inside the family range; the family minimum if they want the cheapest or shortest clip; otherwise omit `seconds` or pass 5. Never substitute `-1` for "unspecified".
3. Discover a video model with `list_models` (local heuristics, not category filters). Prefer the cheapest suitable id that is actually listed.
4. Optionally call `model_pricing`. If empty, warn and continue only with the user's OK. Do not invent a USD figure.
5. Call `generate_video` with the exact model id, the prompt, the legal `seconds`, and `size: "480p"` unless the user asked for a higher tier. For text-to-video, pass `16:9` when the user did not name an aspect. For Seedance 1.0 or Dreamina 2.0 image-to-video, pass `image` (https URL or data URI) and pass `ratio` only when the user named an aspect.
6. Parse the JSON text. If status is not `completed`, or the tool returns an error or a poll timeout, report that and stop. Do not GET `download_ref` and do not invent a finished file.
7. On `completed`, GET `download_ref` with the same MCP Bearer before the 15-minute expiry. Return the model id, task id, and the saved MP4. Do not claim an upstream video URL or a billed USD amount.

## Errors

See `nexllm-mcp` for auth vs tool codes (`INSUFFICIENT_CREDITS`, `GATEWAY_KEY_INVALID`, `GATEWAY_UNAVAILABLE`, `GATEWAY_LIVE_MISCONFIGURED`, `INVALID_TOOL_INPUT`, `TOOL_EXECUTION_FAILED`). Scopes: `models:read`, `pricing:read`, `inference:execute`.

- Dreamina `seconds: 2` is rejected locally, before the gateway, and is not billed. Retry only at 4 or higher, and only with user OK, because the new shape is a billed job.
- A `ratio` on Dreamina 2.5 image-to-video is rejected locally (`INVALID_TOOL_INPUT`) and is not sent. Use `dreamina-seedance-2.5-image-to-video` and omit `ratio`.
- Poll timeout means the tool waited up to `poll_timeout_sec` (default 180, max 600). Report the timeout; do not claim the clip completed.

## Related skills

- `nexllm-mcp` — foundation tools, including `generate_video` and `list_capabilities`
- `dreamina-seedance-2.5-image-to-video` — official `byteplus/Dreamina-Seedance-2.5` first-frame image-to-video only; pass `image`, omit `ratio`
- `nexllm-models` — discover / compare models and pricing
- Image outcome skills (`product-hero-image`, `photoreal-stills`, and others) — stills via `generate_image`, not video

## Refuse

- Inventing MCP tools beyond the live set. Audio, music, voiceover, 3D, and TTS are not on this server.
- Calling `generate_text` or `generate_image` with these video catalog ids.
- Calling `POST /v1/videos`, polling, or `GET /v1/videos/{id}/content` yourself, or calling `POST /v1/video/generations`. `generate_video` already creates, polls, and fetches content.
- Sending the still as a file upload, as `input_reference`, or as top-level content. Pass MCP `image` only. The server places it in `metadata.content`.
- Sending a NexLLM API key to a BytePlus host.
- Dreamina Seedance 2.5 first-frame image-to-video from this skill, or a default `ratio` of `16:9` on that call.
- `seconds: 2` on any Dreamina id.
- `seconds: -1` unless the user explicitly wants a Dreamina model to choose the duration.
- A higher resolution than `480p` unless the user clearly accepts that reservation.
- Hardcoding a model id `list_models` did not return. Using `Dola-Seedance-*`.
- Inventing a billed USD amount. The tool JSON has no price.
- Treating `download_ref` as an upstream video URL, inlining base64, downloading without the same MCP Bearer, using `HEAD`, or fetching after the 15-minute expiry.

## Quality bar

- The path is one `generate_video` call, then a same-auth GET of `download_ref` when the user needs the file.
- Dreamina 2.5 first-frame image-to-video was handed to `dreamina-seedance-2.5-image-to-video` and was not sent with `ratio`.
- Text-to-video may use `ratio` `16:9` when the user named no aspect. Image-to-video on Seedance 1.0 or Dreamina 2.0 sets `ratio` only when the user named an aspect, and passes `image` as an https URL or data URI.
- `seconds` respects the family range. Omitted duration stays at the tool's 5, not `-1`.
- `size` is `480p` unless the user asked for a higher tier.
- The model id came from `list_models` for this key.
- The result is an MP4 or a clear failure, with no invented price and no invented video URL.
