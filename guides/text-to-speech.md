# Text to speech

Turn text into natural speech in 86 languages with one request.

`POST /v1/speech` takes text and returns a WAV file.

**curl**

```bash
curl -X POST https://api.plotweaver.app/v1/speech \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Sannu da zuwa. Za a fara taron da ƙarfe goma.", "language": "ha", "voice_id": "maryam"}' \
  --output welcome-ha.wav
```

**Python**

```python
import os
import requests

r = requests.post(
    "https://api.plotweaver.app/v1/speech",
    headers={"X-API-Key": os.environ["PLOTWEAVER_API_KEY"]},
    json={
        "text": "Sannu da zuwa. Za a fara taron da ƙarfe goma.",
        "language": "ha",
        "voice_id": "maryam",
    },
    timeout=120,
)
r.raise_for_status()
open("welcome-ha.wav", "wb").write(r.content)
```

**Node.js**

```javascript
const res = await fetch("https://api.plotweaver.app/v1/speech", {
  method: "POST",
  headers: { "X-API-Key": process.env.PLOTWEAVER_API_KEY, "Content-Type": "application/json" },
  body: JSON.stringify({
    text: "Sannu da zuwa. Za a fara taron da ƙarfe goma.",
    language: "ha",
    voice_id: "maryam",
  }),
});
const audio = Buffer.from(await res.arrayBuffer());
```

## Request

| Field | Type | Required | Description |
|---|---|---|---|
| `text` | string | yes | Up to 5,000 characters after normalisation. Long text is split at sentence ends, rendered piece by piece and joined into one file with natural pauses. |
| `language` | string | yes | A language code (`yo`) or name (`Yoruba`). See [Languages](languages.md). |
| `voice_id` | string | no | A built-in voice id or name, or one of your cloned voice ids. Leave it out for the language's default voice. See [Voices](voices.md). |
| `mode` | string | no | `quality` or `speed`, for the Nigerian languages. `speed` serves the same built-in voice on STORM Gust for the lowest latency, with a little less expression. Cloned voices always use STORM Gust. Default: `quality`. |
| `model` | string | no | Pin an engine: `storm-v1`, `storm-gust` or `storm-v3`. You rarely need this; see [how a request finds its model](languages.md#how-a-request-finds-its-model). |
| `normalize` | boolean | no | Rewrite currencies, numbers, units, times and symbols into words before speaking. See below. Default: `true`. |
| `fast` | boolean | no | Skip the engine's quality retries for lower latency. Default: `false`. |

## Response

`200` with `audio/wav` bytes. The headers tell you what happened:

| Header | Meaning |
|---|---|
| `X-Request-ID` | Quote this when you contact support |
| `X-Model` | The engine that answered |
| `X-Voice` | The voice used |
| `X-Language` | The language code |
| `X-Characters` | Billable characters, after normalisation |
| `X-Cross-Lingual` | `true` when the voice spoke a language other than its native one |

Generation takes from a few seconds to about 20 seconds depending on length. Give your HTTP client a timeout of at least 120 seconds. For audio that starts playing at once, use [streaming speech](streaming-speech.md).

## Text normalisation

Speech models stumble on symbols and digits, so PlotWeaver rewrites them into words first. This is on by default for `yo`, `ha`, `ig`, `pcm` and `en`.

| You send | Spoken as |
|---|---|
| `₦5.75 million` | five point seven five million naira |
| `09:30` | nine thirty |
| `25kg` | twenty-five kilograms |
| `3:15pm` | three fifteen p.m. |
| `10%` | ten percent |

| `0803 123 4567` | zero eight zero three, one two three, four five six seven |
| `GS-1051` | G, S, one, zero, five, one |
| `POS` | P, O, S |
| `AI` | A.I. |

Phone numbers, account numbers and long references are read digit by digit, in groups. Order and reference codes with letters and digits, and short abbreviations in capitals, are read one character at a time, so none is skipped. In languages other than these five, write numbers, amounts and dates as words yourself.

Whatever `normalize` is set to, a word of four or more capital letters is read as an ordinary word (`STORM` is said as "Storm") so every voice says it cleanly, and tone marks are tidied: a mark typed twice, or two tone marks stacked on one letter, keep one.

## Writing good input text

### Write Yoruba with full tone marks

Yoruba is a tonal language: the marks change the word. `Ọkọ` can mean husband, hoe, vehicle or spear depending on its tones. Send `Ẹ kú àárọ̀`, not `E ku aaro`, and the voice will say what you mean. Use one tone mark per letter, never two.

### Write Igbo and Hausa with their own letters

Igbo needs its dotted letters `ị`, `ọ`, `ụ` and `ṅ` (`Nnọọ`, not `Nnoo`); add tone marks only where a word would be confused with another. Hausa needs its hooked letters `ɓ`, `ɗ`, `ƙ` and `ʼy` (`ɗaya`, `ƙasa`); everyday Hausa is written without tone marks.

### Punctuate for rhythm

Commas and full stops become pauses. Break long sentences where a speaker would breathe.

### Mixing languages

Text that switches languages mid-sentence is read in one voice. Set `language` to the main language of the text.

### Long content

Up to 5,000 characters per request. For a book chapter or a long article, split at paragraph ends, send the parts in order, and join the files. [Voiceover from a document](build/voiceover-from-a-document.md) shows the full flow.

## One-off cloning

`POST /v1/speech/clone` speaks text in the voice of an uploaded clip for a single request, without saving the voice. See [Voice cloning](voice-cloning.md#one-off-cloning).
