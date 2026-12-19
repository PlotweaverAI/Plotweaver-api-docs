# Translation

Translate between English, Yoruba, Hausa, Igbo and Nigerian Pidgin with STORM MT 2.0.

`POST /v1/translations` translates text between any two of `en`, `yo`, `ha`, `ig` and `pcm` with STORM MT 2.0, one model for all 20 directions. It is built for Nigerian names, places and phrasing, writes full Yoruba tone marks, Hausa hooked letters and Igbo dotted letters, and keeps numbers, money and dates right.

> [!NOTE]
> STORM MT 2.0 can make mistakes. Check important translations.

**curl**

```bash
curl -X POST https://api.plotweaver.app/v1/translations \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "How are you doing today?", "source_language": "en", "target_language": "ha"}'
```

**Python**

```python
import os
import requests

r = requests.post(
    "https://api.plotweaver.app/v1/translations",
    headers={"X-API-Key": os.environ["PLOTWEAVER_API_KEY"]},
    json={
        "text": "How are you doing today?",
        "source_language": "en",
        "target_language": "ha",
    },
    timeout=60,
)
print(r.json()["translated_text"])
```

```json
{
  "request_id": "4e7d...",
  "source_language": "en",
  "target_language": "ha",
  "translated_text": "Yaya kake yau?",
  "pivoted": false,
  "pivot_intermediate_text": null,
  "model": "storm-mt-2.0"
}
```

| Field | Notes |
|---|---|
| `text` | Up to 2,000 characters per request. Send whole sentences; line breaks are kept. Split longer text at sentence or paragraph ends |
| `source_language` | `en`, `yo`, `ha`, `ig` or `pcm` |
| `target_language` | `en`, `yo`, `ha`, `ig` or `pcm` |

## Pairs without English

A pair that does not include English, such as `yo` to `ig` or `ha` to `pcm`, is translated directly, with no English in between, so nothing is lost on the way. `pivoted` is always `false` and `pivot_intermediate_text` is `null`; both fields stay for compatibility.

## Busy times

If many requests arrive at once, a request waits a few seconds for room. Past that the API answers `429` with a `Retry-After` header: wait that many seconds and send it again.

## Translate, then speak

Translation pairs naturally with text to speech: translate a message, then voice the result in the same language.

```python
text = translate("We are open on Saturday from nine.", "en", "yo")
audio = speak(text, "yo", voice_id="aderonke")
```

[Multilingual announcements](build/multilingual-announcements.md) shows the full flow for five languages at once.

## Billing

Billed per character of source text. See [Billing](billing.md).
