# Python library

```bash
pip install plotweaver
```

Python 3.9 or newer. Sync and async clients, fully typed.

```python
from plotweaver import PlotWeaver

client = PlotWeaver()  # reads PLOTWEAVER_API_KEY

speech = client.speech.create(text="Ẹ kú àárọ̀, ẹ káàbọ̀ sí PlotWeaver.", language="yo")
speech.save("welcome.wav")

result = client.transcriptions.create(file="welcome.wav")
print(result.text, result.languages_detected)
```

| Area | Methods |
|---|---|
| Text to speech | `speech.create`, `speech.stream`, `speech.clone` |
| Speech to text | `transcriptions.create`, `transcriptions.subtitles`, `transcriptions.realtime` |
| Translation | `translations.create` |
| Voices | `voices.list`, `voices.get`, `voices.clone`, `voices.update`, `voices.delete`, `voices.consent_prompt`, `voices.reference_audio` |
| Languages | `languages.list`, `languages.get` |
| Documents | `documents.text` |
| Dubbing | `dubbing.create`, `dubbing.wait`, `dubbing.download`, `dubbing.correct_line`, `dubbing.regenerate_line`, `dubbing.use_take` |
| Voice isolation | `voice_isolation.create`, `voice_isolation.wait`, `voice_isolation.download` |
| Usage | `usage.summary` |

`AsyncPlotWeaver` has the same methods for asyncio.

Busy engines (429, 502, 503, 504) and network errors are retried twice with backoff, honouring `Retry-After`. Errors are typed by status: `RateLimitError`, `PaymentRequiredError`, `AuthenticationError` and so on, each with `status_code`, `code`, `message` and `request_id`.

Full guide and examples: [github.com/PlotweaverAI/plotweaver-python](https://github.com/PlotweaverAI/plotweaver-python)
