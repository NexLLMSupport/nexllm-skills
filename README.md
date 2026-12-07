# nexllm-skills

Thin **Agent Skills** pack for [NexLLM](https://www.nexllm.ai) — outcome recipes that call the hosted MCP server for **text, image, and short video**.

Skills are Markdown folders (`SKILL.md`). They do not replace the API. Connect MCP first, then drop these folders where your agent loads skills.

**Discovery paths:** Cloud Agents / project checkouts load skills from `.cursor/skills/` (and `.agents/skills/`). The Cursor plugin pack continues to use `skills/` plus `.cursor-plugin/plugin.json`. Keep both trees in sync for this pack.

| | |
| --- | --- |
| MCP URL | `https://mcp.nexllm.ai/mcp` |
| MCP docs | https://docs.nexllm.ai/integrations/mcp-integration |
| Scope | `list_models`, `model_pricing`, `list_capabilities`, `model_metadata`, `generate_text`, `generate_image`, `generate_video` |
| Version | **v0.1.7** (released tag). Thirteen-skill pack: `generate-video` and `dreamina-seedance-2.5-image-to-video` |
| Not included | Audio, 3D, upscale/edit APIs, LoRA training, ComfyUI, marketplace plugins |

## Skills in this pack

Thirteen skill folders. Tag **`v0.1.7`** is the released pack and includes both `generate-video` and `dreamina-seedance-2.5-image-to-video`. Older tag `v0.1.6` is the previous twelve-skill pack and does not include the dedicated Dreamina Seedance 2.5 image-to-video skill.

| Folder | Name | Outcome |
| --- | --- | --- |
| `skills/nexllm-mcp/` | `nexllm-mcp` | Foundation: tools, discover → price → generate; video via `generate_video`; refuse 3D/audio |
| `skills/nexllm-models/` | `nexllm-models` | Discover / compare models and pricing |
| `skills/draft-with-nexllm/` | `draft-with-nexllm` | Draft or rewrite text via `generate_text` |
| `skills/product-hero-image/` | `product-hero-image` | Product / hero still via `generate_image` |
| `skills/product-photography/` | `product-photography` | Studio, lifestyle, and hero product stills |
| `skills/photoreal-stills/` | `photoreal-stills` | Realistic, camera-like still imagery |
| `skills/text-in-image/` | `text-in-image` | Posters / packaging / UI with exact on-image copy |
| `skills/logo-concepts/` | `logo-concepts` | Logo / icon **concept rasters** (not true SVG) |
| `skills/game-assets-2d/` | `game-assets-2d` | Sprites, stickers, and 2D asset stills |
| `skills/composite-scene/` | `composite-scene` | Prompt-only product + subject + backdrop (no mask API) |
| `skills/seedream-pro-layouts/` | `seedream-pro-layouts` | Layout / multi-element / poster-like stills; prefer Seedream 5.0 pro, then lite, then flash |
| `skills/generate-video/` | `generate-video` | Text-to-video, and image-to-video where a ratio is still allowed (Seedance 1.0 and Dreamina 2.0), via `generate_video` (default 480p) |
| `skills/dreamina-seedance-2.5-image-to-video/` | `dreamina-seedance-2.5-image-to-video` | Official `byteplus/Dreamina-Seedance-2.5` first-frame image-to-video. Pass MCP `image`. Omit `ratio`. Cheapest check is 4s at 480p |

Every generate skill **requires `list_models` before hardcoding an ID**. A suggested default is used only when that exact id is in the live list for the connected key. Image skills other than `seedream-pro-layouts` still suggest `byteplus/Dola-Seedream-5.0-flash` when present. `seedream-pro-layouts` prefers `byteplus/Dola-Seedream-5.0-pro`, then a Seedream 5.0 lite id from the same list, then flash. `generate-video` prefers `byteplus/ByteDance-Seedance-1.0-pro-fast` when that id is in the live list, at **480p**. `dreamina-seedance-2.5-image-to-video` uses official `byteplus/Dreamina-Seedance-2.5` only when that id is in the live list, passes `image`, omits `ratio`, and uses **4 seconds at 480p** for the cheapest check. It does not use `Dola-Seedance-*`.

## Quick install

1. Connect NexLLM MCP in your agent (OAuth key-paste on `connect.nexllm.ai`). See [MCP integration](https://docs.nexllm.ai/integrations/mcp-integration).
2. Clone this pack at tag **`v0.1.7`**, then copy skill folders into your agent’s skills directory (keep each folder’s `SKILL.md`). Tag **`v0.1.7`** is the released thirteen-skill pack (`generate-video` and `dreamina-seedance-2.5-image-to-video`). Older tag `v0.1.6` is the previous twelve-skill pack and does not include the dedicated Dreamina Seedance 2.5 image-to-video skill.

```bash
git clone https://github.com/NexLLMSupport/nexllm-skills.git
cd nexllm-skills
git checkout v0.1.7
# optional: git checkout v0.1.6   # previous twelve-skill pack, without the Dreamina 2.5 image-to-video skill
```

### Claude Code

```bash
# from the clone above
mkdir -p .claude/skills
cp -R skills/nexllm-mcp skills/nexllm-models skills/draft-with-nexllm \
  skills/product-hero-image skills/product-photography skills/photoreal-stills \
  skills/text-in-image skills/logo-concepts skills/game-assets-2d \
  skills/composite-scene skills/seedream-pro-layouts skills/generate-video \
  skills/dreamina-seedance-2.5-image-to-video \
  .claude/skills/
```

User-scoped (every project):

```bash
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
```

## Install in Cursor

Still requires NexLLM MCP connected at `https://mcp.nexllm.ai/mcp` (see [MCP integration](https://docs.nexllm.ai/integrations/mcp-integration)).

**Preferred (Agents / web):** Cursor **Customize** → import plugin/skills **From GitHub**:

`https://github.com/NexLLMSupport/nexllm-skills`

**Desktop optional:** copy each folder under `skills/` into `~/.cursor/skills/<name>/`, then **Settings → Agents → Sync Skills for Cloud Agents**. For Cloud Agents that clone this repo, skills under `.cursor/skills/` are discovered from the project tree.

```bash
mkdir -p ~/.cursor/skills
cp -R skills/nexllm-mcp skills/nexllm-models skills/draft-with-nexllm \
  skills/product-hero-image skills/product-photography skills/photoreal-stills \
  skills/text-in-image skills/logo-concepts skills/game-assets-2d \
  skills/composite-scene skills/seedream-pro-layouts skills/generate-video \
  skills/dreamina-seedance-2.5-image-to-video \
  ~/.cursor/skills/
```

### Claude (Desktop / claude.ai)

Connect the [NexLLM MCP](https://docs.nexllm.ai/integrations/mcp-integration) custom connector, then upload or attach these skill folders under **Customize → Skills** (wording may vary). There is no marketplace listing for this pack yet — use the files from this repo.

More detail: [docs/install.md](docs/install.md).

## Try it

With MCP connected and skills installed:

- “What chat models do I have on NexLLM right now?”
- “Draft a short changelog from these bullets with NexLLM.”
- “Make a clean white-background hero image for this product.”
- “Studio packshot and a lifestyle shot of this bottle.”
- “Poster with the exact headline: Launch Week.”
- “Logo concept marks for a coffee brand (raster is fine).”
- “Poster-like layout: headline band, three products, quiet footer.”
- “A two-second clip of a red ball rolling across a table.”
- “Animate this still with Dreamina Seedance 2.5.”

If you ask for voiceover, audio, 3D, upscale pipelines, or LoRA training, the foundation skill tells the agent to refuse — those tools are not on the MCP server. A short silent clip is `generate-video`. Official Dreamina Seedance 2.5 first-frame image-to-video is `dreamina-seedance-2.5-image-to-video`.

## Layout

```text
nexllm-skills/
  README.md
  LICENSE
  .cursor-plugin/plugin.json
  docs/install.md
  skills/                    # plugin pack (marketplace / From GitHub plugin)
    nexllm-mcp/SKILL.md
    nexllm-models/SKILL.md
    draft-with-nexllm/SKILL.md
    product-hero-image/SKILL.md
    product-photography/SKILL.md
    photoreal-stills/SKILL.md
    text-in-image/SKILL.md
    logo-concepts/SKILL.md
    game-assets-2d/SKILL.md
    composite-scene/SKILL.md
    seedream-pro-layouts/SKILL.md
    generate-video/SKILL.md
    dreamina-seedance-2.5-image-to-video/SKILL.md
  .cursor/skills/            # Cloud Agents / project discovery
    (same folders as skills/)
```

## Naming note

Folder names stay aligned with the Mintlify skills docs (`nexllm-mcp`, `nexllm-models`, `draft-with-nexllm`, `product-hero-image`, plus the v0.1.4 image outcomes and v0.1.5 `seedream-pro-layouts`). v0.1.6 adds `generate-video` in this pack. v0.1.7 adds `dreamina-seedance-2.5-image-to-video` for official Dreamina Seedance 2.5 first-frame image-to-video. Both video skills belong on the existing Skills page when that page is updated. Tag `v0.1.6` does not include that folder.

MCP Server’s discovery sketch used shorter aliases (`nexllm-pick-model`, `nexllm-write`, `nexllm-draw`) — same outcomes, different names. **Do not rename** this pack to those aliases for v0.1; if you need mental mapping:

| This pack | Server sketch alias |
| --- | --- |
| `nexllm-models` | ~ `nexllm-pick-model` |
| `draft-with-nexllm` | ~ `nexllm-write` |
| `product-hero-image` | ~ `nexllm-draw` |
| `nexllm-mcp` | foundation (shared) |

## License

MIT — see [LICENSE](LICENSE).
