# ZeroTrue API — Python Examples

```bash
pip install requests
```

---

## Analyze text

```python
import requests

API_KEY = "zt_your_key"

response = requests.post(
    "https://api.zerotrue.app/api/v1/analyze/text",
    data={
        "text": "The quick brown fox jumps over the lazy dog.",
        "api_key": API_KEY,
        "is_private_scan": "false",
    },
)
response.raise_for_status()
result = response.json()

print("Result type:", result["result"]["result_type"])
print("AI probability:", result["result"]["ai_probability"])
```

## Analyze a local file

```python
import requests

API_KEY = "zt_your_key"

with open("/path/to/image.jpg", "rb") as f:
    response = requests.post(
        "https://api.zerotrue.app/api/v1/analyze/file",
        files={"file": ("image.jpg", f, "image/jpeg")},
        data={
            "api_key": API_KEY,
            "is_private_scan": "false",
        },
    )

response.raise_for_status()
result = response.json()

print("ID:", result["id"])
print("Result type:", result["result"]["result_type"])
print("AI probability:", result["result"]["ai_probability"])
```

## Analyze a URL

```python
import requests

API_KEY = "zt_your_key"

response = requests.post(
    "https://api.zerotrue.app/api/v1/analyze/url",
    data={
        "url": "https://example.com/photo.jpg",
        "api_key": API_KEY,
        "is_private_scan": "false",
    },
)
response.raise_for_status()
result = response.json()

print("Result type:", result["result"]["result_type"])
```

## Get result by ID

```python
import requests

API_KEY = "zt_your_key"
RESULT_ID = "246c6522-195d-45d3-af96-0f2360d2e0bc"

response = requests.get(
    f"https://api.zerotrue.app/api/v1/result/{RESULT_ID}",
    params={"api_key": API_KEY},
)
response.raise_for_status()
print(response.json())
```

## Error handling

```python
import requests

API_KEY = "zt_your_key"

try:
    response = requests.post(
        "https://api.zerotrue.app/api/v1/analyze/text",
        data={"text": "Check this...", "api_key": API_KEY},
    )
    response.raise_for_status()
    result = response.json()
    print(result["result"]["result_type"])
except requests.HTTPError as exc:
    error = exc.response.json().get("error", {})
    print(f"API error {error.get('status_code')}: {error.get('message')}")
```
