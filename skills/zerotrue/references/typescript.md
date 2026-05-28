# ZeroTrue API — TypeScript / JavaScript Examples

No SDK needed — the examples below use the built-in `fetch` API (Node 18+, browsers, Deno, Bun).

For a full-featured SDK with auto-retry and polling, see [`@zerotrue/sdk-node`](https://github.com/ZeroTrueLCC/sdk-node).

---

## Analyze text

```typescript
const API_KEY = "zt_your_key";

const form = new FormData();
form.set("text", "The quick brown fox jumps over the lazy dog.");
form.set("api_key", API_KEY);
form.set("is_private_scan", "false");

const response = await fetch("https://api.zerotrue.app/api/v1/analyze/text", {
  method: "POST",
  body: form,
});

if (!response.ok) {
  const err = await response.json();
  throw new Error(err.error?.message ?? `HTTP ${response.status}`);
}

const data = await response.json();
console.log("Result type:", data.result.result_type);
console.log("AI probability:", data.result.ai_probability);
```

## Analyze a local file (Node.js)

```typescript
import { readFileSync } from "fs";

const API_KEY = "zt_your_key";
const fileBytes = readFileSync("/path/to/image.jpg");

const form = new FormData();
form.set("file", new Blob([fileBytes], { type: "image/jpeg" }), "image.jpg");
form.set("api_key", API_KEY);
form.set("is_private_scan", "false");

const response = await fetch("https://api.zerotrue.app/api/v1/analyze/file", {
  method: "POST",
  body: form,
});

if (!response.ok) {
  const err = await response.json();
  throw new Error(err.error?.message ?? `HTTP ${response.status}`);
}

const data = await response.json();
console.log("ID:", data.id);
console.log("Result type:", data.result.result_type);
```

## Analyze a URL

```typescript
const API_KEY = "zt_your_key";

const form = new FormData();
form.set("url", "https://example.com/photo.jpg");
form.set("api_key", API_KEY);
form.set("is_private_scan", "false");

const response = await fetch("https://api.zerotrue.app/api/v1/analyze/url", {
  method: "POST",
  body: form,
});

const data = await response.json();
console.log("Result type:", data.result.result_type);
```

## Get result by ID

```typescript
const API_KEY = "zt_your_key";
const id = "246c6522-195d-45d3-af96-0f2360d2e0bc";

const response = await fetch(
  `https://api.zerotrue.app/api/v1/result/${id}?api_key=${API_KEY}`
);
const data = await response.json();
console.log(data);
```

## Reusable helper

```typescript
const BASE_URL = "https://api.zerotrue.app";

async function analyzeText(
  text: string,
  apiKey: string,
  options?: { isDeepScan?: boolean; isPrivateScan?: boolean }
) {
  const form = new FormData();
  form.set("text", text);
  form.set("api_key", apiKey);
  form.set("is_deep_scan", String(options?.isDeepScan ?? false));
  form.set("is_private_scan", String(options?.isPrivateScan ?? true));

  const res = await fetch(`${BASE_URL}/api/v1/analyze/text`, {
    method: "POST",
    body: form,
  });

  if (!res.ok) {
    const body = await res.json().catch(() => ({}));
    throw new Error(body?.error?.message ?? `HTTP ${res.status}`);
  }

  return res.json();
}

// Usage
const result = await analyzeText(
  "Check this content...",
  "zt_your_key",
  { isPrivateScan: false }
);
console.log(result.result.result_type);
```
