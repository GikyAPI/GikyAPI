# Giky API — Unified AI Image, Video, Music & 3D Generation API

[![Website](https://img.shields.io/badge/Website-gikyapi.com-2563eb?style=flat-square)](https://gikyapi.com/)
[![MCP Endpoint](https://img.shields.io/badge/Hosted_MCP-gikyapi.com%2Fmcp-10b981?style=flat-square)](https://gikyapi.com/mcp-server/)
[![Live Models](https://img.shields.io/badge/Live_Models-103_Models-7c3aed?style=flat-square)](https://gikyapi.com/models/)
[![License: MIT](https://img.shields.io/badge/SDKs_%26_Skills-MIT-f59e0b?style=flat-square)](https://github.com/GikyAPI/gikyapi-mcp)

**[Giky API](https://gikyapi.com/)** gives developers and AI coding agents (**Claude Code, Codex, Cursor, Claude Desktop, VS Code, Gemini CLI**) one clean async REST API (`POST /v1/tasks`), a zero-dependency CLI & local Stdio MCP server (`giky`), and a hosted Streamable HTTP MCP endpoint (`https://gikyapi.com/mcp`) across **103 live multimodal models** (38 video, 35 image, 8 music, 8 3D, 6 voice, plus vision, workflows & code).

- **Pay-as-you-go prepaid credits**: `$1 = 100 credits`, starting from `$5` via Stripe, credits never expire, **20 free signup credits (`$0.20`)** with no card required.
- **Zero-surprise engineering**: Strict OpenAPI 3.1 JSON schemas (`additionalProperties: false`), UUID `Idempotency-Key` retries, `--max-usd` budget fuses before spending, HMAC-SHA256 webhooks, and automatic balance restoration on failed tasks (`$0.00` charged on failures).
- **Transparent live pricing**: From **$0.003429/image** (`remini`), **$0.003215/audio** (`udio`), **$0.023143/image** (`midjourney`, `seedream-5-flash`), **$0.028572/image** (`nano-banana-3`), and **$0.042858/sec** (`google-flow`, `sora-2`).

## Official Open-Source Ecosystem

| Repository | Purpose | Install / Quickstart |
| --- | --- | --- |
| [**gikyapi-mcp**](https://github.com/GikyAPI/gikyapi-mcp) | Official Hosted & Local Stdio MCP Server + Zero-Dependency CLI | `curl -fsSLO https://gikyapi.com/cli/giky-cli.mjs && node giky-cli.mjs setup mcp --client all` |
| [**gikyapi-skills**](https://github.com/GikyAPI/gikyapi-skills) | 26 Multimodal Agent Skills (`SKILL.md`) for Claude Code, Cursor, Codex, TypingMind, ClawHub | `npx skills add https://gikyapi.com` |
| [**gikyapi-python**](https://github.com/GikyAPI/gikyapi-python) | Zero-Dependency Python 3.9+ SDK, CLI & Webhook Verifier | `pip install git+https://github.com/GikyAPI/gikyapi-python.git` |
| [**comfyui-gikyapi**](https://github.com/GikyAPI/comfyui-gikyapi) | Official ComfyUI Custom Nodes for Image & Video Generation | Clone into `ComfyUI/custom_nodes/comfyui-gikyapi` |
| [**gikyapi-workflows**](https://github.com/GikyAPI/gikyapi-workflows) | Ready-to-Import n8n, Dify, Make & Postman Workflows | Import JSON/YAML directly |
| [**seedance-2.5-api**](https://github.com/GikyAPI/seedance-2.5-api) | Seedance 2.5 / 2.0 / Fast / Mini Video API Examples & Prompt Recipes | Python, Node.js, cURL & MCP |
| [**nano-banana-3-api**](https://github.com/GikyAPI/nano-banana-3-api) | Nano Banana 3 & Seedream 5 Image API Examples & Pricing Calculator | Python, Node.js, cURL & MCP |

## 1-Command MCP Setup

```bash
# Hosted Streamable HTTP MCP (Claude Code, Codex, Cursor, Antigravity)
curl -fsSLO https://gikyapi.com/cli/giky-cli.mjs
node giky-cli.mjs setup mcp --client all --mode hosted

# Inspect live catalog & exact pricing with ZERO API key
node giky-cli.mjs models
node giky-cli.mjs schema seedance-2-5
```

## Featured Live Video Models (38 live)

| Model Slug | Name | Capabilities | Starting Price | Docs |
| --- | --- | --- | --- | --- |
| `ai-lip-sync` | AI Lip Sync Video | video-to-video | $0.042858/second | [Specs](https://gikyapi.com/models/ai-lip-sync/) |
| `ai-motion-control` | AI Motion Control | image-to-video | $0.18/second | [Specs](https://gikyapi.com/models/ai-motion-control/) |
| `ai-talking-avatar` | AI Talking Avatar | image-to-video | $0.1/second | [Specs](https://gikyapi.com/models/ai-talking-avatar/) |
| `ai-video-bg-remover` | AI Video Background Remover | video-to-video | $0.014286/second | [Specs](https://gikyapi.com/models/ai-video-bg-remover/) |
| `ai-video-dubbing` | AI Video Dubbing & Translation | video-to-video | $0.034286/second | [Specs](https://gikyapi.com/models/ai-video-dubbing/) |
| `ai-video-subtitles` | AI Video Subtitles & Captions | video-to-video | $0.157143/video | [Specs](https://gikyapi.com/models/ai-video-subtitles/) |
| `dreamina` | Dreamina | text-to-video, image-to-video | $0.135715/second | [Specs](https://gikyapi.com/models/dreamina/) |
| `google-flow` | Google Flow | text-to-video, image-to-video | $0.042858/second | [Specs](https://gikyapi.com/models/google-flow/) |
| `happy-wan` | Happy Wan | text-to-video, image-to-video | $0.071429/second | [Specs](https://gikyapi.com/models/happy-wan/) |
| `higgsfield` | Higgsfield | text-to-video, image-to-video | $0.1/second | [Specs](https://gikyapi.com/models/higgsfield/) |
| `kling-4-0` | Kling 4.0 | image-to-video, text-to-video | $0.179429/second | [Specs](https://gikyapi.com/models/kling-4-0/) |
| `minimax-h3` | MiniMax H3 | text-to-video, image-to-video | $0.062/second | [Specs](https://gikyapi.com/models/minimax-h3/) |

## Featured Live Image & 3D Models (35 image · 8 3D live)

| Model Slug | Name | Capabilities | Starting Price | Docs |
| --- | --- | --- | --- | --- |
| `adobe-firefly` | Adobe Firefly | text-to-image, image-to-image | $0.05/image | [Specs](https://gikyapi.com/models/adobe-firefly/) |
| `ai-bg-remover` | AI Cutout & Layer Split | image-to-image | $0.007143/image | [Specs](https://gikyapi.com/models/ai-bg-remover/) |
| `ai-image-outpainter` | AI Image Outpainter & Extender | image-to-image | $0.057143/image | [Specs](https://gikyapi.com/models/ai-image-outpainter/) |
| `ai-photo-eraser` | AI Photo Watermark & Object Eraser | image-to-image | $0.021429/image | [Specs](https://gikyapi.com/models/ai-photo-eraser/) |
| `ai-photo-relight` | AI Photo Relight & Restore | image-to-image | $0.057143/image | [Specs](https://gikyapi.com/models/ai-photo-relight/) |
| `ai-product-backdrop` | AI Product Studio Backdrop | image-to-image | $0.057143/image | [Specs](https://gikyapi.com/models/ai-product-backdrop/) |
| `ai-text-to-3d` | Text to 3D Model | text-to-image | $0.685715/image | [Specs](https://gikyapi.com/models/ai-text-to-3d/) |
| `ai-vector-svg` | AI Vector SVG Generator | text-to-image | $0.142858/image | [Specs](https://gikyapi.com/models/ai-vector-svg/) |
| `ai-virtual-try-on` | AI Virtual Try-On | image-to-image | $0.057143/image | [Specs](https://gikyapi.com/models/ai-virtual-try-on/) |
| `canva-ai` | Canva AI | text-to-image, image-to-image | $0.023143/image | [Specs](https://gikyapi.com/models/canva-ai/) |
| `google-whisk` | Google Whisk | text-to-image, image-to-image | $0.028572/image | [Specs](https://gikyapi.com/models/google-whisk/) |
| `gpt-image-2` | GPT Image 2 | text-to-image, image-to-image | $0.013572/image | [Specs](https://gikyapi.com/models/gpt-image-2/) |

## Featured Live Music & Audio Models (5 live)

| Model Slug | Name | Capabilities | Starting Price | Docs |
| --- | --- | --- | --- | --- |
| `ai-sound-effects` | AI Sound Effects & Video Foley | text-to-audio, video-to-video | $0.001429/second | [Specs](https://gikyapi.com/models/ai-sound-effects/) |
| `ai-vocal-isolator` | AI Vocal Remover & Audio Isolation | audio-to-music | $0.001429/second | [Specs](https://gikyapi.com/models/ai-vocal-isolator/) |
| `ai-voiceover-tts` | AI Voiceover & Multilingual TTS | text-to-audio | $0.017143/audio | [Specs](https://gikyapi.com/models/ai-voiceover-tts/) |
| `suno` | Suno | text-to-music, audio-to-music | $0.085715/audio | [Specs](https://gikyapi.com/models/suno/) |
| `udio` | Udio | text-to-music, audio-to-music | $0.003215/audio | [Specs](https://gikyapi.com/models/udio/) |

## Links

- Website & Playground: https://gikyapi.com/
- Full Model Catalog: https://gikyapi.com/models/
- Pricing & Cost Calculator: https://gikyapi.com/tools/api-cost-calculator/
- Developer Docs & OpenAPI 3.1: https://gikyapi.com/docs/ · https://gikyapi.com/openapi.json
- Hosted MCP Server: https://gikyapi.com/mcp
- Support: support@gikyapi.com

## Official Channels

- Website: https://gikyapi.com/
- Live Benchmarks & Pricing: https://gikyapi.com/benchmarks/
- X (Twitter): https://x.com/gikyapi_ai
- YouTube: https://www.youtube.com/@gikyapi_ai
