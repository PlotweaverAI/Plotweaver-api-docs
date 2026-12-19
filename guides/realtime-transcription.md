# Real-time transcription

Stream a caller's audio and get their words back as they speak, over one WebSocket.

For live calls and voice agents, stream audio to `wss://api.plotweaver.app/v1/transcriptions/stream` as it is captured. STORM ASR 2.0 hears when the speaker starts and stops talking, sends the transcript so far about every 0.4 seconds, and sends the finished sentence as soon as they pause.

```mermaid
sequenceDiagram
    participant App as Your app
    participant PW as PlotWeaver
    App->>PW: Connect with X-API-Key
    loop While the caller talks
        App->>PW: Audio frames (20 to 100 ms each)
        PW-->>App: speech_started
        PW-->>App: partial (about every 0.4 s)
        PW-->>App: final (when they pause)
    end
    App->>PW: {"event": "end"} (optional)
```

## Connect

Send your key in the `X-API-Key` header, or as `api_key=` in the query string for clients that cannot set headers. From a website, open the stream from your own backend and relay the audio, so the key never reaches the browser.

| Query parameter | Default | Meaning |
|---|---|---|
| `sample_rate` | `16000` | Sample rate of the audio you send, 8000 to 48000 |
| `encoding` | `pcm_s16le` | `pcm_s16le` (signed 16-bit little-endian) or `mulaw` (8-bit phone audio) |
| `endpoint_ms` | `700` | How long a pause ends a sentence, 200 to 5000 ms. Lower answers faster; higher lets slow speakers pause mid-sentence |
| `language` | none | Optional, recorded with the request. The model does not need it |
| `domain` | none | `medical` |
| `format` | `smart` | `verbatim` for numbers as words, as said |
| `keyterms` | none | A short comma-separated term list; send a longer list with a `configure` message |

For a phone line, send the call audio exactly as your telephony provider delivers it:

```
wss://api.plotweaver.app/v1/transcriptions/stream?sample_rate=8000&encoding=mulaw
```

## Messages

| Direction | Message | Meaning |
|---|---|---|
| You send | Binary frames | Raw mono audio in the format above. Send small frames (20 to 100 ms) as they are captured |
| You send | `{"event": "end"}` | Optional: finish the current sentence now instead of waiting for the pause |
| We send | `{"event": "speech_started", "utterance_id": 1, "start_s": 3.42}` | The speaker started talking. Use it to stop your agent talking over them |
| We send | `{"event": "partial", "text": "...", "utterance_id": 1}` | The sentence so far, about every 0.4 s while they speak |
| You send | `{"event": "configure", ...}` | Optional: set the word list, domain and format (see below) |
| We send | `{"event": "final", "text": "...", "utterance_id": 1, "start_s": 3.42, "end_s": 6.10, "language": "yo", "languages": ["yo", "en"]}` | The finished sentence, once they pause, with the language heard (`languages` lists every one when the caller switches) |
| We send | `{"event": "heartbeat"}` | The connection is alive |
| We send | `{"event": "error", "status": 401, "detail": "..."}` | The request was refused, or the stream had to stop |
| We send | `{"event": "closed", "reason": "done", "audio_seconds": 12.4}` | Always the last message: `reason` is `done`, or `error` after an `error` event; `audio_seconds` is what you sent and are billed for |

One connection carries a whole conversation. Each sentence gets its own `utterance_id`, and you keep streaming after a `final`.

## Example

**Python**

```python
import asyncio
import json
import os

from websockets.asyncio.client import connect

URL = "wss://api.plotweaver.app/v1/transcriptions/stream"  # 16 kHz PCM16 by default

async def transcribe(pcm: bytes) -> list[str]:
    finals: list[str] = []
    headers = {"X-API-Key": os.environ["PLOTWEAVER_API_KEY"]}
    async with connect(URL, additional_headers=headers) as ws:

        async def listen():
            async for message in ws:
                event = json.loads(message)
                if event["event"] == "partial":
                    print("...", event["text"])
                elif event["event"] == "final":
                    finals.append(event["text"])
                elif event["event"] == "error":
                    raise RuntimeError(event["detail"])

        listener = asyncio.create_task(listen())
        for i in range(0, len(pcm), 3200):  # 100 ms frames, sent in real time
            await ws.send(pcm[i : i + 3200])
            await asyncio.sleep(0.1)
        await ws.send(json.dumps({"event": "end"}))
        await asyncio.sleep(1)
        listener.cancel()
    return finals
```

**Node.js**

```javascript
import WebSocket from "ws";

const ws = new WebSocket("wss://api.plotweaver.app/v1/transcriptions/stream", {
  headers: { "X-API-Key": process.env.PLOTWEAVER_API_KEY },
});

ws.on("message", (data, isBinary) => {
  if (isBinary) return;
  const event = JSON.parse(data.toString());
  if (event.event === "speech_started") stopAgentSpeaking();
  if (event.event === "partial") showLiveCaption(event.text);
  if (event.event === "final") handleTurn(event.text);
  if (event.event === "error") console.error(event.status, event.detail);
});

// Send 16 kHz, 16-bit mono PCM frames as your microphone or call delivers them:
// ws.send(frame);
```

## Word lists, domain and format

The stream takes the same options as file transcription. Pass them in the query string (`domain=medical`, `format=verbatim`, a short comma-separated `keyterms`), or at any time with a `configure` message:

```json
{"event": "configure", "keyterms": ["Coartem", "Lonart|lo nat"], "domain": "medical", "format": "smart"}
```

It is answered with `{"event": "configured", "keyterms": 2, "domain": "medical", "format": "smart"}` and applies to the sentences that follow. Sending none of the three switches them off. With these options each `final` also carries `raw_text`, `keyterms_found` (times from the start of the stream) and `changes`. See [Speech to text](speech-to-text.md#names-and-specialist-words).

## When a stream ends early

A stream never stops without saying why. If it has to end, you get an `error` event, then `closed`, then the close code 4000 plus the status:

| Status | What happened | What to do |
|---|---|---|
| `408` | Nothing arrived from you for 30 seconds, usually your network | Reconnect and carry on |
| `413` | The stream reached 30 minutes of audio | Open a new stream |
| `502` | The connection to speech to text dropped | Reconnect and send the audio after the last `final` again |
| `504` | Speech to text stopped responding | Reconnect and send the audio after the last `final` again |

Every `final` you received before the `error` is complete. If the socket closes with no `closed` message at all, the connection was cut between you and us: reconnect.

## Limits and errors

- One connection carries up to **30 minutes** of audio, and closes after **30 seconds** without any message from you.
- Up to **8 connections per account** at once.
- Refusals use the same status codes as the HTTP endpoints (`401`, `402`, `403`, `429`), sent as an `error` event. The close code is 4000 plus the status, so `4401` for a bad key.
- When the service is at capacity, the connection is refused at once with `{"event": "error", "status": 429, "retry_after_s": 5}` and close code `4429`. Retry after that many seconds.

## Billing

Billed per second of audio you send, however the connection ends.
