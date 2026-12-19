# Speech to text

Turn recordings and videos into text with STORM ASR.

**STORM ASR 2.0** is one model for Yoruba, Hausa, Igbo, Nigerian Pidgin, Nigerian English and speech that mixes them, such as Yoruba and English in the same sentence.

- You don't need to send the language. The model hears it and tells you.
- Text comes back with capitals, punctuation and full Yoruba tone marks.
- Numbers, amounts, dates, times and phone numbers come back as digits (`₦20,000`, `250 mg`, `7:30 pm`). Send `format=verbatim` for every word as said.
- Long recordings are split at natural pauses, so they come back complete.

## Transcribe a file

`POST /v1/transcriptions` with `multipart/form-data`.

**curl**

```bash
curl -X POST https://api.plotweaver.app/v1/transcriptions \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F file=@voice-note.m4a
```

**Python**

```python
from plotweaver import PlotWeaver

client = PlotWeaver()
result = client.transcriptions.create(file="voice-note.m4a")
print(result.text, result.languages_detected)
```

**Node.js**

```javascript
import { PlotWeaver } from "plotweaver";

const client = new PlotWeaver();
const result = await client.transcriptions.create({ file: "voice-note.m4a" });
console.log(result.text, result.languages_detected);
```

Response:

```json
{
  "request_id": "b0c7...",
  "language": null,
  "detected_language": "yo",
  "languages_detected": ["yo", "en"],
  "text": "Ẹ kú àárọ̀. Mo fẹ́ mọ̀ bóyá order mi ti dé.",
  "audio_duration_s": 3.2,
  "model": "storm-asr-2.0"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `file` | file | yes | Audio or video: wav, mp3, m4a, ogg, flac, mp4, mov, webm and more. Up to 25 MB. |
| `language` | string | no | Not needed for the five Nigerian languages (it is only recorded with the request). Required for the beta languages below. |
| `timestamps` | string | no | `segment` for timed pieces. |
| `response_format` | string | no | `json` (default), `srt` or `vtt`. |
| `keyterms` | list | no | Words the audio may contain. See [Names and specialist words](#names-and-specialist-words). |
| `domain` | string | no | `medical` adds a built-in pack of drug names and prescription short forms. |
| `format` | string | no | `smart` (default: numbers as digits) or `verbatim` (every word as said). |

## Language detection

Every transcript says which language was heard:

- `detected_language` is the main language, the one most of the speech is in.
- `languages_detected` lists every language heard, in the order first heard. More than one means code-switched speech.
- `language` is only the language you sent, if any.

A single word from another language inside a sentence, such as "Biko" in Pidgin, is part of how people speak and is not counted as a switch. A switch is a run of words in the other language.

## Timestamps

Add `timestamps=segment` to get the transcript in timed pieces. The audio is split at pauses, and each piece runs up to 15 seconds: the right size for subtitles and for cutting silence in an edit. Each piece also carries the language heard in it.

```bash
curl -X POST https://api.plotweaver.app/v1/transcriptions \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F file=@interview.mp4 -F timestamps=segment
```

```json
{
  "text": "Ẹ kú àárọ̀. Ẹ káàbọ̀ sí ètò wa.",
  "segments": [
    { "start": 0.0, "end": 1.9, "text": "Ẹ kú àárọ̀.", "language": "yo", "languages": ["yo"] },
    { "start": 3.1, "end": 9.4, "text": "Ẹ káàbọ̀ sí ètò wa.", "language": "yo", "languages": ["yo"] }
  ]
}
```

## Subtitles

For a subtitle file instead of JSON, send `response_format=srt` or `response_format=vtt`:

```bash
curl -X POST https://api.plotweaver.app/v1/transcriptions \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F file=@episode-3.mp4 -F response_format=srt \
  -o episode-3.srt
```

Timed transcripts take up to 2 hours of audio. [Video subtitles](build/video-subtitles.md) adds translation for subtitles in another language.

For long videos, send only the sound. It uploads much faster and stays well under 25 MB:

```bash
ffmpeg -i episode-3.mp4 -vn -ac 1 -ar 16000 -c:a libopus -b:a 32k episode-3.ogg
```

## Names and specialist words

`keyterms` lists words and phrases the audio may contain: drug names, products, people, places, codes. Up to 1,000 terms, each up to 50 characters and 5 words. Add how a term is said after a `|`, or send an object:

```bash
curl -X POST https://api.plotweaver.app/v1/transcriptions \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F file=@prescription.wav \
  -F 'keyterms=["Coartem", "Lonart|lo nat", "Emzor paracetamol"]' \
  -F domain=medical
```

`domain=medical` adds about 300 drug names, 140 Nigerian brands, lab tests, organisms and prescription short forms (BD, TDS, QDS, OD, PRN, nocte, mane, stat, IV, IM).

```json
{
  "text": "Tab Coartem 4 tablets BD for 3 days.",
  "raw_text": "Tab Coartem four tablets bidi for three days.",
  "keyterms_found": [
    { "term": "Coartem", "start_s": 0.42, "end_s": 1.18, "confidence": 0.81, "source": "client" }
  ],
  "changes": [
    { "from": "Coatem", "to": "Coartem", "step": "spotter", "term": "Coartem", "confidence": 0.81 },
    { "from": "four", "to": "4", "step": "format" },
    { "from": "bidi", "to": "BD", "step": "format" }
  ]
}
```

- `raw_text` is the transcript before formatting, with numbers as words.
- `keyterms_found` lists the terms heard, with their times and how closely the sound matched.
- `changes` lists every word that was changed and why, so a person can check each one.

For clinical or financial records, keep a person reviewing the transcript: a term on your list that sounds like the word spoken can still be chosen.

## More African languages (beta)

Twenty more languages run on **STORM ASR 3.0**: Afrikaans (`af`), Amharic (`am`), Basaa (`bas`), Bemba (`bem`), Dyula (`dyu`), Fon (`fon`), isiXhosa (`xh`), Kabyle (`kab`), Kinyarwanda (`rw`), Luganda (`lg`), Luo (`luo`), Northern Sotho (`nso`), Pulaar (`fuc`), Southern Sotho (`st`), Swahili (`sw`), Swati (`ss`), Tigre (`tig`), Tswana (`tn`), Wolof (`wo`) and Zulu (`zu`).

For these:

- `language` is required, since the model does not detect the language.
- Recordings only, with no real-time stream.
- `keyterms`, `domain` and `format` are not available yet.
- The reply's `model` is `storm-asr-3.0`. The price is the same.

## Billing

Billed by the minute of audio, measured to the second, at 0.05x: one minute from your plan transcribes 20 minutes of audio. See [Billing](billing.md).

## Live audio

For phone calls and voice agents, stream audio as it is spoken with [real-time transcription](realtime-transcription.md).
