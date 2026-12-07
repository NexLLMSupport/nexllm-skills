---
name: dreamina-seedance-2.5-image-to-video
description: >
  First-frame image-to-video for official byteplus/Dreamina-Seedance-2.5
  only, via NexLLM MCP generate_video. Use for "Dreamina Seedance 2.5 image
  to video", "Dreamina 2.5 I2V", "animate this still on Dreamina 2.5", or
  "first frame to video" on that model. Pass image (https URL or data URI).
  Omit ratio. Minimum 4 seconds; cheapest check is 4s 480p. Text-to-video
  and other models stay on generate-video.
---

# Dreamina Seedance 2.5 image-to-video

Outcome skill: one first-frame image-to-video MP4 on official `byteplus/Dreamina-Seedance-2.5` only. Call the live MCP tool `generate_video` at `https://mcp.nexllm.ai/mcp`. That single call creates the task, polls until it finishes, and fetches the file. Do not call the HTTP Videos API yourself.

This skill is not text-to-video and not image-to-video for Seedance 1.0 or Dreamina 2.0. Those stay on `generate-video`, where a `ratio` is still allowed.

Spend is billed to the wallet on the connected key. There is no MCP-specific surcharge. The tool result has no usage or USD fields — do not invent a billed amount.

## Prerequisites

- NexLLM MCP connected (`https://mcp.nexllm.ai/mcp`)
- OAuth completed with an API-key paste on `connect.nexllm.ai`
- Wallet balance for a billed video job
- Scope `inference:execute`
- A first-frame still: a public https URL or a `data:image/...;base64` data URI
- See `nexllm-mcp` and https://docs.nexllm.ai/integrations/mcp-integration

Confirm the tool is available: `list_capabilities` includes `video-generation`, or `tools/list` includes `generate_video`. Audio stays unsupported.

## Tools

- `list_models` — required before using the catalog id
- `list_capabilities` — optional; `video-generation` is supported, audio is not
- `model_pricing` — optional; video rows may be empty. Empty is not a price of zero
- `generate_video` — required. Pass `image`. Omit `ratio`. The tool validates `seconds`, creates the task, polls, and GETs content

Do not send this catalog id to `generate_text` or `generate_image`. Do not `POST /v1/videos` yourself. Do not use `POST /v1/video/generations`. Do not send a NexLLM key to a BytePlus host.

BytePlus is the NexLLM channel / LLM partner for this route. The vendor's adaptive ratio follows the first frame when `ratio` is absent.

## Inputs to collect

- The first-frame still (public https URL or `data:image/...;base64` data URI)
- Motion / prompt (what the frame should do)
- Duration, if the user named one inside 4–30 seconds
- Watermark (default: request `watermark: false`)
- Resolution: **default and recommend `480p`**. Use `720p` or `1080p` only when the user clearly asks and accepts the higher reservation

Do not collect an aspect ratio. This call omits `ratio`.

## Model

1. Call `list_models`.
2. Use `byteplus/Dreamina-Seedance-2.5` only when that exact id is in the live list.
3. Never hardcode the id when `list_models` did not return it. Never use mock IDs (`mock-nexllm-*`).
4. **Official catalog id only.** Never use `Dola-Seedance-*` or any other stand-in (including a Dola-prefixed Dreamina id).
5. If this id is missing, say so and stop. Do not fall back to Dreamina 2.0, Seedance 1.0, or a `Dola-Seedance-*` id inside this skill. Text-to-video and those other families are `generate-video`.
6. Optionally call `model_pricing`. If `data` is empty, warn that there is no quote and that the video tool result will not include USD, then continue only if the user accepts wallet spend without a price.

## Duration and resolution

Allowed `seconds` for `byteplus/Dreamina-Seedance-2.5`: **4–30**, or `-1` only when the user explicitly wants the model to choose the duration.

- **Minimum is 4 seconds.** The tool rejects `seconds: 2` (and any value below 4) locally, before any gateway call, so that shape is not billed.
- **Cheapest check is 4 seconds at `480p`.** Pass `seconds: 4` and `size: "480p"` for that check.
- Omitted `seconds` send **5**, never `-1`. Pass **4** when the user wants the shortest or cheapest clip. Do not treat omitted `seconds` as the minimum.
- Do not pass `seconds: -1` unless the user explicitly wants the model to choose. That choice can be longer and more expensive than 4 seconds.
- Default and recommend **`480p`**. If `size` is omitted, the tool still sends `480p`. Pass `480p` explicitly on a cheap check. Use `720p` or `1080p` only when the user clearly accepts the higher reservation.

## First frame and ratio (mandatory)

Pass MCP argument `image`:

- A public **https** URL, or
- A **`data:image/...;base64`** data URI

When `image` is set, the server sends the still **only** as `metadata.content` on JSON POST `/v1/videos` (a text part, then `image_url`). It is not a file upload, not `input_reference`, and not top-level content. You pass `image`. You do not build the `metadata` object yourself, and you do not call POST `/v1/videos` yourself.

**Omit `ratio`.** BytePlus uses an adaptive ratio that follows the first frame. Explicit `16:9` and `1:1` are rejected. Any caller-supplied `ratio` is rejected locally by the live tool (`INVALID_TOOL_INPUT`) and is not sent as `metadata.ratio`. Do not pass `16:9`, `1:1`, `adaptive`, or any other ratio string. Do not copy a `ratio` from `generate-video` text-to-video examples.

## `generate_video` arguments

| Argument | Required | Notes |
| --- | --- | --- |
| `model` | Yes | `byteplus/Dreamina-Seedance-2.5` after `list_models` returned it |
| `prompt` | Yes | Motion and scene for the clip |
| `image` | Yes | Public https URL or `data:image/...;base64` data URI. Server sends it only as `metadata.content` |
| `seconds` | Recommended | **4** for the cheapest check. Allowed 4–30. Omitted → the tool sends **5** |
| `size` | Recommended | `480p` for the cheapest check. `720p` or `1080p` only with the user's OK |
| `watermark` | Optional | Defaults to `false` |
| `poll_timeout_sec` | Optional | Default **180**, maximum **600** |
| `ratio` | Omit | Do not send this argument |

Cheapest check, only after `list_models` returned `byteplus/Dreamina-Seedance-2.5`. No `ratio` field.

```json
{
  "model": "byteplus/Dreamina-Seedance-2.5",
  "prompt": "The subject turns slightly toward the camera.",
  "image": "https://example.com/first-frame.png",
  "seconds": 4,
  "size": "480p",
  "watermark": false
}
```

Replace `image` with the user's public https URL or a data URI such as `data:image/png;base64,...`. Keep `ratio` out of the object.

## Result shape

The tool returns MCP **text** content whose body is JSON. The MP4 is not inlined as base64. There is no upstream video URL. Retrieve JSON has no usage or USD — do not invent a billed amount.

```json
{
  "model": "byteplus/Dreamina-Seedance-2.5",
  "id": "task_...",
  "object": "video",
  "status": "completed",
  "progress": 100,
  "seconds_requested": 4,
  "size": "480p",
  "content_type": "video/mp4",
  "filename": "task_....mp4",
  "byte_length": 612000,
  "download_ref": {
    "method": "GET",
    "path": "/generated-videos/...",
    "expires_at": "2026-12-07T06:00:00.000Z",
    "content_type": "video/mp4"
  }
}
```

`id` is the gateway task id. `download_ref` is a short-lived file on `mcp.nexllm.ai`. `byte_length` is whatever the tool returns.

## Download the MP4

When status is `completed`, fetch the clip with **GET** and the **same Bearer token** the MCP session already uses (the OAuth access token, not a NexLLM API key on this host). The reference is valid for **15 minutes**.

`GET https://mcp.nexllm.ai` + `download_ref.path` (for example `https://mcp.nexllm.ai/generated-videos/{id}`).

A successful download is HTTP 200 and `Content-Type: video/mp4`. After expiry, or if the id is unknown, the server returns HTTP 404. Do not use `HEAD`. Save the file before `download_ref.expires_at`.

## Workflow

1. Confirm the job is first-frame image-to-video on Dreamina Seedance 2.5. Text-to-video, Seedance 1.0 image-to-video, and Dreamina 2.0 image-to-video go to `generate-video`.
2. Collect the still and the motion prompt. For a check or the cheapest clip, plan `seconds: 4` and `size: "480p"`.
3. Call `list_models`. Continue only when `byteplus/Dreamina-Seedance-2.5` is in the list. Refuse `Dola-Seedance-*`.
4. Optionally call `model_pricing`. If empty, warn and continue only with the user's OK. Do not invent a USD figure.
5. Call `generate_video` with `model`, `prompt`, `image`, `seconds`, and `size`. Omit `ratio`.
6. Parse the JSON text. If status is not `completed`, or the tool returns an error or a poll timeout, report that and stop. Do not GET `download_ref` and do not invent a finished file.
7. On `completed`, GET `download_ref` with the same MCP Bearer before the 15-minute expiry. Return the model id, task id, and the saved MP4. Do not claim an upstream video URL or a billed USD amount.

## Errors

See `nexllm-mcp` for auth vs tool codes (`INSUFFICIENT_CREDITS`, `GATEWAY_KEY_INVALID`, `GATEWAY_UNAVAILABLE`, `GATEWAY_LIVE_MISCONFIGURED`, `INVALID_TOOL_INPUT`, `TOOL_EXECUTION_FAILED`). Scopes: `models:read`, `pricing:read`, `inference:execute`.

- A supplied `ratio` on this model with `image` is rejected locally (`INVALID_TOOL_INPUT`) before the gateway and is not billed as a video job. Retry only by omitting `ratio`, and only with user OK if you are about to place a new billed call.
- `seconds` below 4, including `seconds: 2`, is rejected locally and is not billed. Retry only at 4 or higher, with user OK.
- Poll timeout means the tool waited up to `poll_timeout_sec` (default 180, max 600). Report the timeout; do not claim the clip completed.

## Related skills

- `nexllm-mcp` — foundation tools, including `generate_video`
- `generate-video` — text-to-video, and image-to-video on Seedance 1.0 and Dreamina 2.0 where `ratio` is still allowed
- `nexllm-models` — discover / compare models and pricing

## Refuse

- Any model other than `byteplus/Dreamina-Seedance-2.5` for this skill, including `Dola-Seedance-*`, Dreamina 2.0, and Seedance 1.0.
- Text-to-video on Dreamina 2.5 from this skill. That is `generate-video` (no `image`; `ratio` may be set).
- Sending `ratio`, including a default `16:9`, `1:1`, or `adaptive`.
- A file upload, `input_reference`, or top-level content for the still. Pass MCP `image` only.
- Calling `POST /v1/videos` yourself, or assembling `metadata.content` in place of the MCP `image` argument. The server writes `metadata.content` from `image`.
- `seconds` below 4, or `seconds: -1` unless the user explicitly wants the model to choose the duration.
- A higher resolution than `480p` unless the user clearly accepts that reservation.
- Inventing a billed USD amount, an upstream video URL, or base64 video.
- Audio, music, voiceover, 3D, and TTS. Those tools are not on this server.

## Quality bar

- The call is `generate_video` with `image` set and `ratio` absent.
- The model id is `byteplus/Dreamina-Seedance-2.5` from `list_models` for this key.
- A cheap check is 4 seconds at `480p`.
- The still is an https URL or a `data:image/...;base64` data URI, sent by the server only as `metadata.content`.
- The result is an MP4 or a clear failure, with no invented price and no invented video URL.
