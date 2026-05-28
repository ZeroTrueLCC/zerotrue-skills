# ZeroTrue Skills

[![skills.sh](https://skills.sh/b/ZeroTrueLCC/zerotrue-skills)](https://skills.sh/ZeroTrueLCC/zerotrue-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Official [skills.sh](https://skills.sh) package for the [ZeroTrue AI Detection API](https://zerotrue.app). Gives any AI agent the procedural knowledge to detect AI-generated content — text, images, video, and audio — by calling the ZeroTrue public API directly via HTTP.

## Install

```bash
npx skills add ZeroTrueLCC/zerotrue-skills
```

## What's included

| Skill | Description |
|---|---|
| `zerotrue` | Detect AI-generated content via the ZeroTrue public REST API |

## Quick example

```bash
# Analyze a text snippet
curl -X POST https://api.zerotrue.app/api/v1/analyze/text \
  -F "text=Paste your content here..." \
  -F "api_key=zt_your_key"
```

## Requirements

- A ZeroTrue API key — get one free at [zerotrue.app](https://zerotrue.app)
- Any HTTP client: `curl`, `fetch`, `requests`, `axios`, etc.

## Links

- [ZeroTrue API docs](https://api.zerotrue.app/api/v1/docs)
- [ZeroTrue website](https://zerotrue.app)
- [MCP server](https://github.com/ZeroTrueLCC/mcp) — for MCP-enabled agent harnesses
- [Node.js SDK](https://github.com/ZeroTrueLCC/sdk-node) — for TypeScript/JavaScript projects
