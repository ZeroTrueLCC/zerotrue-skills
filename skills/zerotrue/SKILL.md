---
name: zerotrue
description: "Detect AI-generated content using the ZeroTrue public API. USE when: user asks to check if text, image, video, audio, or code is AI-generated; user wants to scan a file or URL for AI content; user asks about deepfake detection or AI probability of content. SKIP when: user asks about creating AI content, not detecting it."
license: MIT
metadata:
  author: ZeroTrue
  version: "1.0.0"
---

# ZeroTrue AI Content Detection

ZeroTrue detects AI-generated content in text, images, video, and audio. The public API is a REST API at `https://api.zerotrue.app`. All requests require an API key.

## API Key Setup

The API key is resolved in this order (stop at the first match):

1. **Environment variable** `ZEROTRUE_API_KEY` — if set, use it directly.
2. **Config file** `~/.zerotrue` — read the `api_key` value from the INI-style file.
3. **Prompt the user** — if neither of the above exists, ask the user for their key, then save it to `~/.zerotrue` so they never need to enter it again.

### Config file format

```ini
[settings]
api_key = zt_your_key_here
```

### How to read the key (shell)

```bash
ZEROTRUE_API_KEY="${ZEROTRUE_API_KEY:-}"

if [ -z "$ZEROTRUE_API_KEY" ] && [ -f "$HOME/.zerotrue" ]; then
  ZEROTRUE_API_KEY=$(grep -E "^api_key\s*=" "$HOME/.zerotrue" | sed 's/.*=\s*//' | tr -d '[:space:]')
fi

if [ -z "$ZEROTRUE_API_KEY" ]; then
  echo "ZeroTrue API key not found."
  echo "Get your free key at https://zerotrue.app"
  printf "Paste your API key (zt_...): "
  read -r ZEROTRUE_API_KEY
  mkdir -p "$(dirname "$HOME/.zerotrue")"
  printf "[settings]\napi_key = %s\n" "$ZEROTRUE_API_KEY" > "$HOME/.zerotrue"
  echo "Key saved to ~/.zerotrue"
fi
```

### How to read the key (Python)

```python
import os
import re
from pathlib import Path

def get_api_key() -> str:
    key = os.environ.get("ZEROTRUE_API_KEY", "")
    if not key:
        cfg = Path.home() / ".zerotrue"
        if cfg.exists():
            for line in cfg.read_text().splitlines():
                m = re.match(r"^\s*api_key\s*=\s*(.+)", line)
                if m:
                    key = m.group(1).strip()
                    break
    if not key:
        print("ZeroTrue API key not found.")
        print("Get your free key at https://zerotrue.app")
        key = input("Paste your API key (zt_...): ").strip()
        cfg = Path.home() / ".zerotrue"
        cfg.write_text(f"[settings]\napi_key = {key}\n")
        print("Key saved to ~/.zerotrue")
    return key
```

### How to read the key (TypeScript / Node.js)

```typescript
import { readFileSync, writeFileSync, existsSync } from "fs";
import { homedir } from "os";
import { join } from "path";
import * as readline from "readline/promises";

async function getApiKey(): Promise<string> {
  let key = process.env.ZEROTRUE_API_KEY ?? "";

  if (!key) {
    const cfgPath = join(homedir(), ".zerotrue");
    if (existsSync(cfgPath)) {
      const match = readFileSync(cfgPath, "utf8").match(/^\s*api_key\s*=\s*(.+)/m);
      if (match) key = match[1].trim();
    }
  }

  if (!key) {
    console.log("ZeroTrue API key not found.");
    console.log("Get your free key at https://zerotrue.app");
    const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
    key = (await rl.question("Paste your API key (zt_...): ")).trim();
    rl.close();
    writeFileSync(join(homedir(), ".zerotrue"), `[settings]\napi_key = ${key}\n`);
    console.log("Key saved to ~/.zerotrue");
  }

  return key;
}
```

**Always resolve the key before making any API call.** Replace every `zt_your_key` placeholder in the examples below with the result of the key-resolution logic above.

---

## Before You Start

1. **Resolve your API key** using the logic above (one-time setup, saved to `~/.zerotrue`).
2. **Choose the right endpoint** based on what you want to analyze:
   - Have raw text? → `POST /api/v1/analyze/text`
   - Have a local file? → `POST /api/v1/analyze/file`
   - Have a URL to a media file? → `POST /api/v1/analyze/url`
3. **All analyze endpoints are synchronous** — they wait for the result and return it in one call (up to 5 minutes timeout).

## API Base URL

```
https://api.zerotrue.app
```

Interactive docs: `https://api.zerotrue.app/api/v1/docs`

---

## Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v1/analyze/text` | Analyze plain text |
| `POST` | `/api/v1/analyze/file` | Analyze an uploaded file |
| `POST` | `/api/v1/analyze/url` | Analyze content at a URL |
| `GET` | `/api/v1/result/{id}` | Retrieve a past result by ID |
| `GET` | `/api/v1/info` | API metadata and supported formats |

---

## Authentication

Resolve the key with the setup logic above, then pass it as:

```bash
# POST — form field
-F "api_key=$ZEROTRUE_API_KEY"

# GET — query param
?api_key=$ZEROTRUE_API_KEY
```

The `Authorization: Bearer $ZEROTRUE_API_KEY` header is also accepted as an alternative.

---

## Analyze Text

**`POST /api/v1/analyze/text`** — submit plain text for AI detection.

### Parameters

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `text` | string | yes | — | Text to analyze (plain or Base64-encoded) |
| `api_key` | string | yes | — | Your ZeroTrue API key |
| `is_deep_scan` | bool | no | `false` | Deeper analysis; consumes paid credits |
| `is_private_scan` | bool | no | `true` | Keep result private; consumes paid credits |

### curl example

```bash
curl -X POST https://api.zerotrue.app/api/v1/analyze/text \
  -F "text=The mitochondria is the powerhouse of the cell." \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false"
```

---

## Analyze File

**`POST /api/v1/analyze/file`** — upload a local file for AI detection.

Supported formats:
- **Images**: `jpg`, `jpeg`, `png`, `gif`, `bmp`, `tiff`, `webp`
- **Video**: `mp4`, `mov`, `avi`, `mkv`, `webm`
- **Audio**: `mp3`, `wav`, `ogg`, `flac`
- **Code**: `py`, `js`, `ts`, `html`, `css`, `java`, `cpp`, `go`, `json`
- **Text**: `txt`

### Parameters

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `file` | file | yes | — | File to upload (multipart) |
| `api_key` | string | yes | — | Your ZeroTrue API key |
| `is_deep_scan` | bool | no | `false` | Deeper analysis; consumes paid credits |
| `is_private_scan` | bool | no | `true` | Keep result private; consumes paid credits |

### curl example

```bash
curl -X POST https://api.zerotrue.app/api/v1/analyze/file \
  -F "file=@/path/to/image.jpg" \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false"
```

---

## Analyze URL

**`POST /api/v1/analyze/url`** — provide a direct URL to a media file; ZeroTrue downloads and analyzes it.

### Parameters

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `url` | string | yes | — | Direct URL to the file (must include a valid extension) |
| `api_key` | string | yes | — | Your ZeroTrue API key |
| `is_deep_scan` | bool | no | `false` | Deeper analysis; consumes paid credits |
| `is_private_scan` | bool | no | `true` | Keep result private; consumes paid credits |

### curl example

```bash
curl -X POST https://api.zerotrue.app/api/v1/analyze/url \
  -F "url=https://example.com/photo.jpg" \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false"
```

---

## Get Result by ID

**`GET /api/v1/result/{id}`** — retrieve a previously created analysis result.

Use the `id` field returned by any `/analyze/*` response.

### curl example

```bash
curl "https://api.zerotrue.app/api/v1/result/246c6522-195d-45d3-af96-0f2360d2e0bc?api_key=zt_your_key"
```

---

## Get API Info

**`GET /api/v1/info`** — returns API metadata, version, and supported formats. No authentication required.

```bash
curl https://api.zerotrue.app/api/v1/info
```

---

## Response Format

Every successful analyze response has this shape:

```json
{
  "id": "246c6522-195d-45d3-af96-0f2360d2e0bc",
  "status": "completed",
  "error": null,
  "result": {
    "ai_probability": 0.998,
    "human_probability": 0.002,
    "combined_probability": 0.997,
    "result_type": "ai_generated",
    "ml_model": "ImageAIDetector",
    "ml_model_version": "v2.3.1",
    "feedback": "High probability of AI generation detected",
    "created_at": "2026-05-01T19:01:21.072613+00:00",
    "status": "completed",
    "file_url": "https://cdn.zerotrue.app/...",
    "original_filename": "photo.jpg",
    "size_bytes": 1444072,
    "size_mb": 1.38,
    "is_private_scan": false,
    "is_deep_scan": false,
    "price": 3,
    "inference_time_ms": 1458,
    "meta_content_type": "image",
    "suspected_models": [
      { "model_name": "midjourney", "confidence_pct": 29.8 },
      { "model_name": "dalle", "confidence_pct": 16.2 }
    ],
    "details_summary": {
      "confidence_pct": 99.9,
      "ai_probability_pct": 99.8,
      "overall_assessment": "ai_generated",
      "human_probability_pct": 0.2
    }
  }
}
```

### Key result fields

| Field | Type | Description |
|---|---|---|
| `id` | string (UUID) | Analysis identifier — save this to retrieve the result later |
| `status` | string | Always `"completed"` for synchronous calls |
| `result.ai_probability` | float (0–1) | Probability the content is AI-generated |
| `result.human_probability` | float (0–1) | Probability the content is human-created |
| `result.result_type` | string | `"ai_generated"` or `"human_created"` |
| `result.feedback` | string | Short human-readable verdict |
| `result.suspected_models` | array | Per-generator confidence scores (images only) |
| `result.segments` | array | AI segments with timestamps (text/video) |
| `result.price` | int | Credits charged for this scan |

### Interpreting results

- `result_type: "ai_generated"` — content is likely AI-generated
- `result_type: "human_created"` — content is likely human-created
- `ai_probability > 0.8` — strong AI signal
- `ai_probability < 0.2` — strong human signal
- Values in between indicate uncertainty

---

## Error Format

All errors use the same shape:

```json
{
  "error": {
    "status_code": 400,
    "message": "Unsupported file type"
  }
}
```

### Common errors

| HTTP code | Meaning | Fix |
|---|---|---|
| `400` | Bad request — unsupported file type, empty text, or insufficient credits | Check file format or top up credits |
| `401` | Missing or invalid API key | Check the `api_key` value |
| `404` | Result not found | Check the `id` value |
| `408` | Analysis timed out (> 5 min) | Retry; large video files may take longer |
| `422` | Validation error — e.g. multiple files sent | Send only one file per request |
| `500` | Internal server error | Retry; if persistent, contact support |
| `502` | Backend/upstream error | Retry |

---

## Credits and Scan Types

| Scan type | Credits used | Description |
|---|---|---|
| Standard public scan | Free credits | `is_private_scan=false`, `is_deep_scan=false` |
| Private scan | Paid credits | `is_private_scan=true` — result not shared |
| Deep scan | Paid credits | `is_deep_scan=true` — more thorough analysis |

Free credits reset monthly. Buy paid credits at [zerotrue.app](https://zerotrue.app).

---

## Complete Workflow Example

```bash
# Step 1: analyze a file
RESULT=$(curl -s -X POST https://api.zerotrue.app/api/v1/analyze/file \
  -F "file=@photo.jpg" \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false")

echo "$RESULT"

# Step 2: extract the id and result_type
ID=$(echo "$RESULT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['id'])")
TYPE=$(echo "$RESULT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['result']['result_type'])")

echo "ID: $ID"
echo "Result: $TYPE"

# Step 3: retrieve again later if needed
curl "https://api.zerotrue.app/api/v1/result/$ID?api_key=zt_your_key"
```

---

## Usage in Code

See language-specific examples in the `references/` directory:

- [curl / shell](references/curl.md)
- [Python](references/python.md)
- [TypeScript / JavaScript](references/typescript.md)

For MCP-enabled agent harnesses (Claude Desktop, Cursor, VS Code), use the [`@zerotrue/mcp`](https://github.com/ZeroTrueLCC/mcp) server instead.

For Node.js / TypeScript projects, use the [`@zerotrue/sdk-node`](https://github.com/ZeroTrueLCC/sdk-node) SDK.
