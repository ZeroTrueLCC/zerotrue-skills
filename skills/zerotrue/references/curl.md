# ZeroTrue API — curl / Shell Examples

Base URL: `https://api.zerotrue.app`

## Resolve API key (run once at the top of every script)

```bash
ZEROTRUE_API_KEY="${ZEROTRUE_API_KEY:-}"

if [ -z "$ZEROTRUE_API_KEY" ] && [ -f "$HOME/.zerotrue" ]; then
  ZEROTRUE_API_KEY=$(grep -E "^api_key\s*=" "$HOME/.zerotrue" | sed 's/.*=\s*//' | tr -d '[:space:]')
fi

if [ -z "$ZEROTRUE_API_KEY" ]; then
  echo "Get your free key at https://zerotrue.app"
  printf "Paste your API key (zt_...): "
  read -r ZEROTRUE_API_KEY
  printf "[settings]\napi_key = %s\n" "$ZEROTRUE_API_KEY" > "$HOME/.zerotrue"
  echo "Saved to ~/.zerotrue"
fi
```

---

## Analyze text

```bash
curl -X POST https://api.zerotrue.app/api/v1/analyze/text \
  -F "text=The quick brown fox jumps over the lazy dog." \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false"
```

## Analyze a local image

```bash
curl -X POST https://api.zerotrue.app/api/v1/analyze/file \
  -F "file=@/path/to/image.jpg" \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false"
```

## Analyze a local video

```bash
curl -X POST https://api.zerotrue.app/api/v1/analyze/file \
  -F "file=@/path/to/video.mp4" \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false"
```

## Analyze a local audio file

```bash
curl -X POST https://api.zerotrue.app/api/v1/analyze/file \
  -F "file=@/path/to/audio.mp3" \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false"
```

## Analyze content at a URL

```bash
curl -X POST https://api.zerotrue.app/api/v1/analyze/url \
  -F "url=https://example.com/photo.png" \
  -F "api_key=zt_your_key" \
  -F "is_private_scan=false"
```

## Deep scan (higher accuracy, uses paid credits)

```bash
curl -X POST https://api.zerotrue.app/api/v1/analyze/file \
  -F "file=@image.jpg" \
  -F "api_key=zt_your_key" \
  -F "is_deep_scan=true" \
  -F "is_private_scan=true"
```

## Get a result by ID

```bash
curl "https://api.zerotrue.app/api/v1/result/246c6522-195d-45d3-af96-0f2360d2e0bc?api_key=zt_your_key"
```

## Get API info (no auth needed)

```bash
curl https://api.zerotrue.app/api/v1/info
```

---

## Shell script: analyze and print verdict

```bash
#!/usr/bin/env bash
set -euo pipefail

API_KEY="${ZEROTRUE_API_KEY:?Set ZEROTRUE_API_KEY}"
FILE="${1:?Usage: $0 <file_path>}"

RESPONSE=$(curl -s -X POST https://api.zerotrue.app/api/v1/analyze/file \
  -F "file=@${FILE}" \
  -F "api_key=${API_KEY}" \
  -F "is_private_scan=false")

RESULT_TYPE=$(echo "$RESPONSE" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('result', {}).get('result_type', 'unknown'))")
AI_PROB=$(echo "$RESPONSE" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('result', {}).get('ai_probability', 'n/a'))")

echo "File: $FILE"
echo "Result: $RESULT_TYPE"
echo "AI probability: $AI_PROB"
```
