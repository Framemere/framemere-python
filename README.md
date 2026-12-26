# Framemere Python SDK

[![CI](https://github.com/Framemere/framemere-python/actions/workflows/ci.yml/badge.svg)](https://github.com/Framemere/framemere-python/actions/workflows/ci.yml)

The official Python client for **[Framemere](https://framemere.com/?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python)**, the pay-as-you-go API for image and video generation. Check `GET /v1/models` for the exact IDs available to your key before submitting a generation.

- Sync calls: images come back inline. For videos the client submits the task, polls it and downloads the clip
- A queue with live status (server-sent events, with polling as a fallback), webhooks and cancellation
- Sync `TokPort` and async `AsyncTokPort` clients, fully typed, one dependency (`httpx`)

The Python package name `tokport` and the `TokPort` and `AsyncTokPort` imports are unchanged.

The package is not on PyPI yet, so install it from GitHub. You need Git and Python 3.9 or newer. In your project folder (an empty one works):

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
python -m pip install "tokport @ git+https://github.com/Framemere/framemere-python.git"
```

Get an API key at **[API keys](https://framemere.com/dashboard/keys?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python)**. New accounts can [sign up here](https://framemere.com/register?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python).

## Quickstart

```python
import os
from tokport import TokPort

client = TokPort(api_key=os.environ["FRAMEMERE_API_KEY"])

# Image: answers inline
image = client.run("gpt-image-2", {"prompt": "a neon koi in a rainy alley", "size": "1024x1024"})
print(image["data"][0]["url"])

# Video: submits, polls and downloads the MP4 for you
video = client.run("seedance-2-0-fast", {"prompt": "waves crashing at night", "seconds": "5"})
open("waves.mp4", "wb").write(video["bytes"])
```

## Queue: progress updates, webhooks, cancellation

```python
result = client.subscribe(
    "kling-3-0",
    {"prompt": "a paper boat drifting down a stream", "seconds": "5"},
    on_queue_update=lambda s: print(s["status"], s.get("queue_position")),
)
print(result["video"]["url"])

# Or step by step
req = client.queue.submit("seedream-5-pro", {"prompt": "a travel poster of Kyoto"}, webhook_url="https://example.com/hook")
for status in client.queue.stream("seedream-5-pro", req["request_id"]):
    print(status["status"])
out = client.queue.result("seedream-5-pro", req["request_id"])
client.queue.cancel("seedream-5-pro", req["request_id"])  # if you change your mind
```

## Async

```python
import asyncio
from tokport import AsyncTokPort

async def main() -> None:
    async with AsyncTokPort(api_key="sk-...") as client:
        image = await client.run("nano-banana-3-pro", {"prompt": "studio portrait, soft light"})
        print(image["data"][0]["url"])

asyncio.run(main())
```

## Image inputs (edits, image-to-video)

Pass an image URL, or turn local bytes into a data URL:

```python
from tokport import to_data_url

photo = to_data_url(open("me.jpg", "rb").read(), "image/jpeg")
edited = client.run("seedream-5-pro", {"prompt": "make it a watercolor", "image": photo})
clip = client.run("kling-3-0", {"prompt": "she turns and smiles", "image": photo, "seconds": "5"})
```

## Verify webhooks

```python
from tokport import verify_webhook

payload = verify_webhook(raw_body, request.headers, os.environ["FRAMEMERE_WEBHOOK_SECRET"])
if payload is None:
    return Response(status=400)
```

## Models

`tokport.ModelId` lists the model ids that were live when this release was built, so editors can autocomplete them. Any newer id from the [model catalog](https://framemere.com/models?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) works too. You can also query the catalog at runtime:

```python
for m in client.models.list(modality="video"):
    print(m["id"], m["pricing"])
```

| Image | Video |
| --- | --- |
| [GPT Image 2](https://framemere.com/models/gpt-image-2?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) | [Seedance 2.5](https://framemere.com/models/seedance-2-5?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) |
| [Nano Banana 3 Pro](https://framemere.com/models/nano-banana-3-pro?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) | [Seedance 2.0 Fast](https://framemere.com/models/seedance-2-0-fast?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) |
| [Seedream 5 Pro](https://framemere.com/models/seedream-5-pro?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) | [Kling 3.0](https://framemere.com/models/kling-3-0?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) |
| [Qwen Image 3.0](https://framemere.com/models/qwen-image-v3?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) | [Wan 3.0 Video](https://framemere.com/models/wan3-video?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) |
| [Grok Image 2.0](https://framemere.com/models/grok-image-2-0?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) | [HappyHorse 1.1](https://framemere.com/models/happyhorse-1-1?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python) |

Live per-model rates: [Pricing](https://framemere.com/pricing?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python).

## Errors

API errors raise `tokport.TokPortError` with `.status`, `.code`, `.message` and `.request_id` (include the request id when you contact support).

## Already using the OpenAI SDK?

Framemere is OpenAI-compatible, so you can also just point the OpenAI SDK at it:

```python
from openai import OpenAI

client = OpenAI(base_url="https://api.framemere.com/v1", api_key="sk-...")
client.images.generate(model="seedream-5-pro", prompt="a lighthouse at dusk")
```

## Links

- [Documentation](https://framemere.com/docs?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python)
- [Model catalog](https://framemere.com/models?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python)
- [Pricing](https://framemere.com/pricing?utm_source=pypi&utm_medium=readme&utm_campaign=framemere-python)
- Other SDKs: [TypeScript](https://github.com/Framemere/framemere-js) · [Go](https://github.com/Framemere/framemere-go)

## License

MIT
