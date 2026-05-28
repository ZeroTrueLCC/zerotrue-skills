<div align="center">

<img src="https://avatars.githubusercontent.com/u/202646372?s=96&v=4" width="96" height="96" alt="ZeroTrue" />

# ZeroTrue Skills

**AI content detection for every agent and IDE**

[![skills.sh](https://skills.sh/b/ZeroTrueLCC/zerotrue-skills)](https://skills.sh/ZeroTrueLCC/zerotrue-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

</div>

---

Give any AI agent the knowledge to detect AI-generated content by calling the [ZeroTrue public API](https://zerotrue.app) directly via HTTP. No SDK, no MCP server required. Works in Claude Code, GitHub Copilot, Cursor, Codex, and [50+ more agents](https://github.com/vercel-labs/skills#supported-agents).

## Install

```bash
npx skills add ZeroTrueLCC/zerotrue-skills
```

For a specific agent:

```bash
npx skills add ZeroTrueLCC/zerotrue-skills -a github-copilot -y
```

Globally across all projects:

```bash
npx skills add ZeroTrueLCC/zerotrue-skills -g -y
```

## What this skill teaches your agent

Once installed, your agent can:

- Detect AI-generated **text**, **images**, **video**, and **audio**
- Analyze content by **file upload**, **URL**, or **raw text**
- Resolve and persist your API key automatically via `~/.zerotrue` (you enter it once, it is saved forever)
- Handle errors, credits, and scan options correctly
- Use code examples in **curl**, **Python**, and **TypeScript**

## Skills

| Skill | Description |
|---|---|
| `zerotrue` | Detect AI-generated content via the ZeroTrue public REST API |

## Quick example

After installing the skill, just ask your agent:

> "Check if this image is AI-generated: photo.jpg"

The agent will call the ZeroTrue API, prompt you for an API key on first use (saved to `~/.zerotrue`), and return the result with AI probability and verdict.

Or call the API directly:

```bash
# Analyze a local file
curl -X POST https://api.zerotrue.app/api/v1/analyze/file \
  -F "file=@photo.jpg" \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false"

# Analyze text
curl -X POST https://api.zerotrue.app/api/v1/analyze/text \
  -F "text=The quick brown fox jumps over the lazy dog." \
  -F "api_key=zt_your_key"

# Analyze a URL
curl -X POST https://api.zerotrue.app/api/v1/analyze/url \
  -F "url=https://example.com/video.mp4" \
  -F "api_key=zt_your_key"
```

## API key setup

The skill resolves your key automatically in this order:

1. `ZEROTRUE_API_KEY` environment variable
2. `~/.zerotrue` config file
3. Interactive prompt (key is saved to `~/.zerotrue` for future use)

Config file format (`~/.zerotrue`):

```ini
[settings]
api_key = zt_your_key_here
```

Get a free API key at [zerotrue.app](https://zerotrue.app).

## Supported content types

| Type | Formats |
|---|---|
| Images | `jpg`, `jpeg`, `png`, `gif`, `bmp`, `tiff`, `webp` |
| Video | `mp4`, `mov`, `avi`, `mkv`, `webm` |
| Audio | `mp3`, `wav`, `ogg`, `flac` |
| Code | `py`, `js`, `ts`, `html`, `css`, `java`, `cpp`, `go`, `json` |
| Text | `txt`, plain text strings |

## Related

| Project | Description |
|---|---|
| [ZeroTrue MCP Server](https://github.com/ZeroTrueLCC/mcp) | MCP server for Claude Desktop, Cursor, VS Code and other MCP-enabled harnesses |
| [ZeroTrue Node.js SDK](https://github.com/ZeroTrueLCC/sdk-node) | Official TypeScript/JavaScript SDK with auto-retry and polling |
| [ZeroTrue API Docs](https://api.zerotrue.app/api/v1/docs) | Interactive OpenAPI documentation |

## License

MIT
