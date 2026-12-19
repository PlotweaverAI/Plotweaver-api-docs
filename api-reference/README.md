# API reference

Text to speech, speech to text, translation and voice cloning for African languages.

- **Base URL:** `https://api.plotweaver.app/v1`
- **Interactive reference:** `https://api.plotweaver.app/docs`
- **This reference as Markdown, for AI coding assistants:** `GET https://api.plotweaver.app/v1/docs.md`

---

## Authentication

Create an API key in the dashboard (**API Keys → Create key**) and send it on every request:

```
X-API-Key: pw_prod_xxxxxxxxxxxxxxxxxxxxxxxx
```

Keep keys on your server. Do not ship them in a mobile app or browser bundle; call Plotweaver from your backend instead.

| Status | Meaning |
|---|---|
| `401` | Missing, invalid, revoked or expired key |
| `403` | `detail.code` says why: `password_change_required` (set a new password in the dashboard), `service_not_enabled` (this product isn't enabled for your account), `access_expired` (your access period has ended) or `account_suspended` |

---

## Services at a glance

| Service | Endpoint | Languages |
|---|---|---|
| Text to speech | `POST /v1/speech` | 86 (see `GET /v1/languages`) |
| Streaming text to speech | `POST /v1/speech/stream` | `yo`, `ha`, `ig`, `pcm`, `en` |
| Voice cloning | `POST /v1/voices`, `POST /v1/speech/clone` | 70 |
| Speech to text | `POST /v1/transcriptions` | `yo`, `ha`, `ig`, `pcm`, `en`, plus 20 more African languages in beta (see `GET /v1/languages?service=asr`) |
| Real-time speech to text | `WSS /v1/transcriptions/stream` | `yo`, `ha`, `ig`, `pcm`, `en` |
| Translation | `POST /v1/translations` | any pair of `yo`, `ha`, `ig`, `pcm`, `en` |
| Dubbing (video and audio translation) | `POST /v1/dubbing` | any pair of `yo`, `ha`, `ig`, `pcm`, `en` |

Languages are addressed by code (`yo`) or name (`Yoruba`), case-insensitively.
### TTS models

You normally do not choose a model; the API picks the right one. You can pin one with `"model"`.

| Model | Used for | Default when |
|---|---|---|
| `storm-v1` | Nigerian languages with Plotweaver's built-in voices. Highest quality, supports streaming. | Language is `yo`, `ha`, `ig`, `pcm` or `en` and no cloned voice is given |
| `storm-gust` | Voice cloning in Nigerian languages (STORM Gust 1.0). Fast, supports streaming. | You use a cloned voice created in a Nigerian language |
| `storm-ensemble` | STORM Ensemble 3.0: built-in voices for 57 African languages outside Nigeria (Swahili, Amharic, Zulu, Kikuyu, Malagasy, Akan, and Ghanaian languages such as Buli, Kusaal, Konkomba and Sehwi that only it speaks; see `GET /v1/voices?language=xx`). Whole files only. | A language it has voices for |
| `storm-v3` | 70 African languages, preset voice or cloning. Also available for Nigerian languages if you prefer its sound. | Any other language, and cloning outside Nigeria |

---

## Languages

### `GET /v1/languages`

No authentication required. Optional `?service=tts|tts_clone|asr|translation`.

```json
[
  {
    "code": "yo",
    "name": "Yoruba",
    "services": ["tts", "tts_clone", "asr", "translation"],
    "tts_models": ["storm-v1", "storm-gust", "storm-v3"],
    "default_tts_model": "storm-v1",
    "default_voice_id": "aderonke"
  },
  {
    "code": "sw",
    "name": "Swahili",
    "services": ["tts", "tts_clone", "asr"],
    "tts_models": ["storm-v3"],
    "default_tts_model": "storm-v3",
    "default_voice_id": null
  }
]
```

`GET /v1/languages/{code}` returns one entry.

---
## Voices

### `GET /v1/voices`

Built-in voices plus the voices you have cloned. Built-in voices are the 69 named voices of STORM v1.5. Each one is a native speaker of one of the five Nigerian languages, and every one can speak all five. Each has a `samples` list with a playable clip (and `sample_url`), so you can listen before generating. Sample links are signed and expire after an hour; fetch the list again for fresh links.

Query: `language` (every voice that can speak it: the language's default voice and other native speakers first, then cross-lingual voices), `type=builtin|cloned`.

**Choosing a voice.** Pass a voice id (`tola`) or the voice's name (`Adérónkẹ́`, with or without tone marks) as `voice_id`.

**Cross-lingual voices.** Every built-in STORM v1.5 voice can speak all five Nigerian languages (`yo`, `ha`, `ig`, `pcm`, `en`), so a Yoruba voice can read English, Hausa, Igbo or Pidgin. A voice speaking a language other than its native one is *cross-lingual*: the list marks it `cross_lingual: true`, and `POST /v1/speech` returns `X-Cross-Lingual: true`. A voice sounds most natural in its native language, so for each language its native speakers are listed first. Voices cloned with `storm-gust` also speak all five languages. **Other African languages.** Every language STORM v3 speaks outside Nigeria lists STORM v3's own voice first, with the id `storm`; it is the default when you send no `voice_id`. STORM Ensemble 3.0 voices follow, each speaking its own language only: `GET /v1/voices?language=sw` lists `storm` and then the Swahili voices. Languages only Ensemble speaks use their first Ensemble voice by default.

**Earlier voice ids.** The ids of the first catalogue (`morenike`, `adewale`, `amina`, `adaeze`, `yemi`, `john`) keep working: each now speaks with a STORM v1.5 voice of the same gender, a native speaker of the requested language where the old voice had one (`X-Voice` names the voice used). In other languages they keep that voice, cross-lingually. They are no longer listed; move to the new ids when convenient.

**Code-switching.** Text that mixes languages ("Ẹ kú àárọ̀ everyone, the meeting starts at ten") is read in one voice. Set `language` to the main language of the text. The same applies to speech to text: set `language` to the language mostly spoken in the audio.

```bash
curl https://api.plotweaver.app/v1/voices?language=ig \
  -H "X-API-Key: $PLOTWEAVER_API_KEY"
```

```json
[
  {
    "voice_id": "chinwe",
    "name": "Chinwe",
    "type": "builtin",
    "model": "storm-v1",
    "gender": "female",
    "native_languages": ["ig"],
    "languages": ["ig"],
    "is_native": true,
    "cross_lingual": false,
    "sample_url": "https://…/samples/chinwe/ig.wav?X-Amz-Signature=…",
    "samples": [
      { "language": "ig", "url": "https://…/samples/chinwe/ig.wav?…" }
    ]
  }
]
```

**Built-in voices by native language** (69: 41 female, 28 male; each can speak all five languages)

| Language | Female | Male |
|---|---|---|
| Nigerian English | `bisola` (Bisola) *default*, `daisy` (Daisy), `gloria` (Gloria), `ifeyinwa` (Ifeyinwa), `kemi` (Kemi), `linda` (Linda), `patience` (Patience), `sandra` (Sandra), `tola` (Tola) | `anthony` (Anthony), `emmanuel` (Emmanuel), `henry` (Henry), `joseph` (Joseph), `peter` (Peter), `stephen` (Stephen) |
| Nigerian Pidgin | `ufuoma` (Ufuoma) *default*, `ese` (Ese), `ebiere` (Ebiere), `tamara` (Tamara), `efe` (Efe), `mercy` (Mercy), `ivie` (Ivie), `doris` (Doris), `precious` (Precious), `vivian` (Vivian), `peace` (Peace) | `ovie` (Ovie), `tega` (Tega), `monday` (Monday), `oghenero` (Oghenero) |
| Yoruba | `abiola` (Abíọ́lá), `aderonke` (Adérónkẹ́) *default*, `ayomide` (Ayọ̀mídé), `folake` (Fọlákẹ́), `ibukun` (Ìbùkún), `mojisola` (Mọ́jísọ́lá), `olaitan` (Oláìtán), `yetunde` (Yétúndé) | `ayodeji` (Ayọ̀dèjì), `damilola` (Dàmilọ́lá), `gbenga` (Gbénga), `kola` (Kọ́lá), `olusegun` (Olúṣẹ́gun), `tobiloba` (Tóbilọ́ba) |
| Hausa | `asabe` (Asabe), `bilkisu` (Bilkisu), `khadija` (Khadija), `ladi` (Ladi), `maryam` (Maryam) *default*, `rahama` (Rahama), `safiya` (Safiya) | `aliyu` (Aliyu), `ibrahim` (Ibrahim), `idris` (Idris), `kabiru` (Kabiru), `lawal` (Lawal), `shehu` (Shehu), `yusuf` (Yusuf) |
| Igbo | `adanna` (Adanna), `amarachi` (Amarachi), `chinwe` (Chinwe) *default*, `ebele` (Ebele), `nkechi` (Nkechi), `uju` (Uju) | `chidi` (Chidi), `chukwuemeka` (Chukwuemeka), `kelechi` (Kelechi), `somto` (Somto), `tochukwu` (Tochukwu) |
### `POST /v1/voices`: create a cloned voice

`multipart/form-data`

| Field | Required | Notes |
|---|---|---|
| `name` | yes | Your label |
| `language` | yes | Language spoken in the clip |
| `file` | yes | 5 to 10 s of one person speaking clearly in a quiet room, no music or other voices (wav, mp3, flac, ogg, m4a; max 10 MB). Silence at the start and end is ignored; the first 10 s of speech are used. |
| `reference_text` | for non-Nigerian languages | Exact transcript of the clip. For Nigerian languages it is optional: the clip is transcribed automatically by STORM ASR 2.0, which detects the language itself, so code-mixed speech is fine. |
| `description` | no | |
| `consent_prompt_id` | no | From `GET /v1/voices/consent`. If the clip is the speaker reading that sentence, the voice is marked `consent_verified`. Reading it is optional. |

```bash
curl -X POST https://api.plotweaver.app/v1/voices \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F name="Narrator" -F language=yo -F file=@my_voice.wav
```

Returns `201` with `id`: use it as `voice_id` in `POST /v1/speech` and `POST /v1/speech/stream`. Voices in Nigerian languages are cloned with `storm-gust` and can speak any of `yo`, `ha`, `ig`, `pcm`, `en`; others use `storm-v3`.

Every clip for a Nigerian-language voice is checked before the voice is created. It is refused with `400` when it holds under 3 seconds of speech, or when STORM ASR 2.0 cannot hear clear words in it (noise, music, silence). Record again in a quiet room and retry.

Only clone a voice with the speaker's permission.

#### Recording consent (optional, Nigerian languages)

`GET /v1/voices/consent?language=yo` returns a short consent sentence in that language and a `prompt_id` (valid 30 minutes):

```json
{"prompt_id": "eyJsIjoieW8i...", "language": "yo", "text": "Mo gbà kí PlotWeaver ṣe àdàkọ ohùn mi. ...", "expires_in": 1800}
```

Reading the sentence is optional. If the speaker reads `text` aloud as the voice clip and you send it to `POST /v1/voices` with `consent_prompt_id`, STORM ASR 2.0 checks that the recording says the sentence and the voice is created with `consent_verified: true`. Any other clip (the speaker said something else, the prompt expired, or no prompt was sent) is still cloned, with `consent_verified: false`.

`GET /v1/voices/{voice_id}`, `PATCH /v1/voices/{voice_id}` (`name`, `description`), `DELETE /v1/voices/{voice_id}`.

`GET /v1/voices/{voice_id}/audio` returns `{"url": "...", "expires_in": 3600}`, a signed link to the clip you uploaded for a cloned voice.

Speech generated with a cloned voice is counted like any other speech (see Usage and billing).

---

## Text to speech

### `POST /v1/speech`

```json
{
  "text": "Ẹ kú àárọ̀, ẹ káàbọ̀ sí Plotweaver.",
  "language": "yo",
  "voice_id": "aderonke",
  "model": null,
  "fast": false,
  "normalize": true,
  "mode": "quality"
}
```

| Field | Required | Notes |
|---|---|---|
| `text` | yes | Up to 5,000 characters after normalisation. Long text is split at sentence ends, rendered piece by piece and joined into one audio file with natural pauses. |
| `language` | yes | Code or name |
| `voice_id` | no | Built-in id or your cloned voice id. Omitted: the language's default voice. |
| `model` | no | `storm-v1`, `storm-gust`, `storm-v3` to pin an engine (`storm-v2` is still accepted and served by `storm-gust`) |
| `fast` | no | Skip quality retries for lower latency |
| `normalize` | no | Default `true`. Rewrites currencies, numbers, units, times and symbols into words before synthesis (e.g. `₦5.75 million` → `five point seven five million naira`), in `yo`, `ha`, `ig`, `pcm` and `en`. In other languages, write numbers, amounts and dates as words. Whatever this is set to, a word of four or more capital letters is read as an ordinary word (`STORM` → `Storm`) so every voice says it cleanly; shorter acronyms such as `ASR` or `TTS` are kept. |
| `mode` | no | `quality` or `speed`. `speed` serves the same built-in voice on `storm-gust` for the lowest latency (streamed first audio in about 0.1 s), with a little less expression. Default: `quality` here, `speed` for streaming. Nigerian languages only; cloned voices always use `storm-gust`. `X-Model` shows which engine answered. |

Response: `audio/wav` bytes.

| Header | Meaning |
|---|---|
| `X-Request-ID` | Quote this when contacting support |
| `X-Model` | Engine used |
| `X-Voice` | Voice used |
| `X-Language` | Language code |
| `X-Characters` | Billable characters (after normalisation) |

```bash
curl -X POST https://api.plotweaver.app/v1/speech \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Sannu, yaya kake?", "language": "ha"}' \
  --output hello.wav
```

```python
import requests

r = requests.post(
    "https://api.plotweaver.app/v1/speech",
    headers={"X-API-Key": API_KEY},
    json={"text": "How far, wetin dey happen?", "language": "pcm", "voice_id": "ovie"},
    timeout=120,
)
r.raise_for_status()
open("out.wav", "wb").write(r.content)
```

```javascript
const res = await fetch("https://api.plotweaver.app/v1/speech", {
  method: "POST",
  headers: { "X-API-Key": process.env.PLOTWEAVER_API_KEY, "Content-Type": "application/json" },
  body: JSON.stringify({ text: "Habari yako?", language: "sw" }),
});
const audio = Buffer.from(await res.arrayBuffer());
```

Generation takes a few seconds to ~20 s depending on length. Use a client timeout of at least 120 s.
### `POST /v1/speech/stream`

Same JSON body. Streams in the five Nigerian languages, with a built-in voice or a voice you cloned in a Nigerian language. Streaming runs on `storm-gust` by default for the fastest first audio; send `"mode": "quality"` (or pin `"model": "storm-v1"`) to stream a built-in voice on `storm-v1`. Returns raw PCM as it is generated: signed 16-bit little-endian, mono, 24 kHz (`X-Audio-Format: pcm_s16le`, `X-Sample-Rate: 24000`). A streamed take cannot be retried mid-stream, so prefer `POST /v1/speech` when quality matters more than latency.

Leading silence is trimmed, so the first bytes you receive are speech.

Capacity: each account can hold up to 12 streams (and `POST /v1/speech` calls) with built-in voices at once, and up to 8 with cloned voices. When `storm-v1` is busy, a request with a built-in voice is served by `storm-gust` with the same voice instead of waiting (`X-Model: storm-gust`, `X-Overflow: true`). Only when both are full do new requests get `429` with a `Retry-After` header, straight away instead of waiting in a queue.

Billing: once audio has started, the whole text is billed, including when you close the stream early (for example when the caller interrupts). A stream that fails before any audio, or because of an error on our side, is not billed. For live calls, send one sentence per request so an interruption costs only that sentence.

```bash
curl -sN -X POST https://api.plotweaver.app/v1/speech/stream \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" -H "Content-Type: application/json" \
  -d '{"text": "Bawo ni", "language": "yo"}' \
  | ffplay -autoexit -nodisp -f s16le -ar 24000 -ac 1 -i pipe:0
```

### `POST /v1/speech/clone`: one-off cloning

Clone from a clip for a single request without saving the voice. `multipart/form-data`: `text`, `language`, `reference_audio` (file), `reference_text` (required for non-Nigerian languages), optional `model`, `fast`, `normalize`. Returns `audio/wav`.

---
## Speech to text

Speech to text runs on **STORM ASR 2.0**: one model for Yoruba, Hausa, Igbo, Nigerian Pidgin, Nigerian English and code-mixed speech (for example Yoruba and English in one sentence). You do not need to tell it the language. Text comes back as written, with capitals, punctuation and full tone marks. Numbers, amounts, dates, times, measurements and phone numbers come back as digits ("₦20,000", "250 mg", "7:30 pm", "2023"), in every language, since they are said in English in Yoruba, Hausa and Igbo too; send `format=verbatim` for every word exactly as said.

**More African languages (beta).** Twenty more languages run on **STORM ASR 3.0**: Afrikaans (`af`), Amharic (`am`), Basaa (`bas`), Bemba (`bem`), Dyula (`dyu`), Fon (`fon`), isiXhosa (`xh`), Kabyle (`kab`), Kinyarwanda (`rw`), Luganda (`lg`), Luo (`luo`), Northern Sotho (`nso`), Pulaar (`fuc`), Southern Sotho (`st`), Swahili (`sw`), Swati (`ss`), Tigre (`tig`), Tswana (`tn`), Wolof (`wo`) and Zulu (`zu`). For these, `language` is required (the model does not detect the language, so the reply reports the language you sent). They are recordings only (no real-time stream), and `keyterms`, `domain` and `format` are not available for them yet: text comes back as the model writes it, with its own capitals and punctuation. The reply's `model` is `storm-asr-3.0`. Same price as the Nigerian languages.

### `POST /v1/transcriptions`

`multipart/form-data`: `file` (wav, mp3, m4a, ogg, flac…; max 25 MB), and optionally `language` (`yo`, `ha`, `ig`, `pcm`, `en`: only recorded with the request, the model does not need it; required for the beta languages above, e.g. `sw`), `timestamps` (`segment`), `response_format` (`json`, `srt`, `vtt`), and the hint options `keyterms`, `domain` and `format` (see **Word lists, domains and smart format** below).

```bash
curl -X POST https://api.plotweaver.app/v1/transcriptions \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F file=@speech.wav
```

```json
{
  "request_id": "b0c7…",
  "language": null,
  "detected_language": "yo",
  "languages_detected": ["yo"],
  "text": "Ẹ kú àárọ̀",
  "audio_duration_s": 3.2,
  "model": "storm-asr-2.0"
}
```

**Language detection.** Every transcript says which language was heard. `detected_language` is the main one (the language most of the speech is in) and `languages_detected` lists every language heard, in the order first heard. More than one means code-switched speech, for example `["yo", "en"]` for Yoruba mixed with English. Codes: `yo` Yoruba, `ha` Hausa, `ig` Igbo, `pcm` Nigerian Pidgin, `en` Nigerian English. `language` is only the language you sent, if any.

Audio longer than 15 seconds is split at natural pauses and each piece is transcribed separately, so long recordings come back complete. A typical clip comes back in well under a second. Billed by the minute of audio, measured to the second.

**Timestamps and subtitles.** Add `timestamps=segment` to get the transcript in timed pieces. The audio is split at pauses with voice activity detection, each piece is transcribed, and each comes back with its start and end in seconds. Pieces follow natural pauses and run up to 15 seconds, the right size for subtitles and for cutting silence in an edit. Each piece also says the language heard in it (`language`, and `languages` when it switches). Video files work too (mp4, mov, webm…). The price is the same.

```bash
curl -X POST https://api.plotweaver.app/v1/transcriptions \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F file=@interview.mp4 -F timestamps=segment
```

```json
{
  "request_id": "b0c7…",
  "language": null,
  "detected_language": "yo",
  "languages_detected": ["yo"],
  "text": "Ẹ kú àárọ̀. Ẹ káàbọ̀ sí ètò wa.",
  "audio_duration_s": 9.4,
  "model": "storm-asr-2.0",
  "segments": [
    { "start": 0.0, "end": 1.9, "text": "Ẹ kú àárọ̀.", "language": "yo", "languages": ["yo"] },
    { "start": 3.1, "end": 9.4, "text": "Ẹ káàbọ̀ sí ètò wa.", "language": "yo", "languages": ["yo"] }
  ]
}
```

For a subtitle file instead of JSON, send `response_format=srt` or `response_format=vtt`. Timed transcripts take up to 2 hours of audio.

**Word lists, domains and smart format.** Two optional fields help with specialist speech such as prescriptions or product names, and a third sets how numbers are written.

| Field | Value | What it does |
|---|---|---|
| `keyterms` | up to 1,000 terms: a JSON list, or one per line | Words and phrases the audio may contain (drug names, products, people, places, codes). Each term is up to 50 characters and 5 words. Add how a term is said after a `\|`, for example `Lonart\|lo nat`, or send `{"term": "Lonart", "sounds_like": ["lo nat"]}`. |
| `domain` | `medical` | Adds a built-in pack: about 300 drug names, 140 Nigerian brands, lab tests, organisms and prescription short forms (BD, TDS, QDS, OD, PRN, nocte, mane, stat, IV, IM). |
| `format` | `smart` (default) or `verbatim` | `smart` writes numbers as digits with their units, money, percentages, dates, years, blood pressure, times and phone numbers, in every language ("two hundred and fifty milligrams" becomes "250 mg", "twenty thousand naira" becomes "₦20,000"). With `domain=medical` it also writes prescription short forms where a prescription uses them ("four tablets bidi" becomes "4 tablets BD"). `verbatim` gives every word as said. |

```bash
curl -X POST https://api.plotweaver.app/v1/transcriptions \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F file=@prescription.wav \
  -F 'keyterms=["Coartem", "Lonart", "Emzor paracetamol"]' \
  -F domain=medical -F format=smart
```

```json
{
  "request_id": "b0c7…",
  "detected_language": "en",
  "languages_detected": ["en"],
  "text": "Tab Coartem 4 tablets BD for 3 days.",
  "raw_text": "Tab Coartem four tablets bidi for three days.",
  "keyterms_found": [
    { "term": "Coartem", "start_s": 0.42, "end_s": 1.18, "confidence": 0.81, "source": "client" }
  ],
  "changes": [
    { "from": "Coatem", "to": "Coartem", "step": "spotter", "term": "Coartem", "confidence": 0.81 },
    { "from": "four", "to": "4", "step": "format" },
    { "from": "bidi", "to": "BD", "step": "format" },
    { "from": "three", "to": "3", "step": "format" }
  ],
  "audio_duration_s": 3.9,
  "model": "storm-asr-2.0"
}
```

Every transcript in the default `smart` format also has `raw_text`, the transcript before formatting, with numbers as words, as said, and `changes`. `keyterms_found` lists the terms heard, with their times in the audio and how closely the sound matched. `changes` lists every word that was changed and why (`spotter`: a term matched by sound; `snap`: a near spelling of a term; `format`: smart formatting), so a person can check each one. Short forms change only in prescription position, so ordinary words are left alone, and a term goes in only where the sound matches it. A term on your list that sounds like the one spoken can still be chosen, so for clinical or financial records keep a person reviewing the transcript. With `timestamps=segment` each piece also has its own `raw_text`. The price is the same.

### `WSS /v1/transcriptions/stream`: real-time speech to text

For live calls and voice agents, in Yoruba, Hausa, Igbo, Nigerian Pidgin and Nigerian English (the beta languages are recordings only): stream the caller's audio as they speak. STORM ASR 2.0 hears when they start and stop talking, sends the transcript so far about every 0.4 seconds, and sends the finished sentence as soon as they pause.

Connect to `wss://api.plotweaver.app/v1/transcriptions/stream` with your key in the `X-API-Key` header (or as `api_key=` in the query string, for clients that cannot set headers). From a website, open the stream from your own backend and relay the audio, so the key never reaches the browser. Optional query parameters:

| Parameter | Default | Meaning |
|---|---|---|
| `sample_rate` | `16000` | sample rate of the audio you send, 8000 to 48000 |
| `encoding` | `pcm_s16le` | `pcm_s16le` (signed 16-bit little-endian) or `mulaw` (8-bit phone audio, e.g. from a telephony provider) |
| `endpoint_ms` | `700` | how long a pause (in milliseconds, 200 to 5000) ends a sentence; lower answers faster, higher lets slow speakers pause mid-sentence |
| `language` | none | optional, recorded with the request; the model does not need it |
| `domain` | none | `medical`: see **Word lists, domains and smart format** above |
| `format` | `smart` | `verbatim` for numbers as words, as said |
| `keyterms` | none | a short comma-separated term list; send a longer list with a `configure` event |

For phone calls, send the call audio as it arrives: `wss://api.plotweaver.app/v1/transcriptions/stream?sample_rate=8000&encoding=mulaw`.

| Direction | Message | Meaning |
|---|---|---|
| You send | binary frames | raw mono audio in the format above. Send small frames (20 to 100 ms) as they are captured. |
| You send | `{"event": "end"}` | optional: finish the current sentence now instead of waiting for the pause |
| You send | `{"event": "configure", "keyterms": [...], "domain": "medical", "format": "smart"}` | optional, at any time: set the word list (up to 1,000 terms), domain and format for the sentences that follow. Answered with `{"event": "configured", "keyterms": 3, "domain": "medical", "format": "smart"}`; sending none of the three switches them off |
| We send | `{"event": "speech_started", "utterance_id": 1, "start_s": 3.42}` | the caller started speaking (useful to stop your agent talking over them) |
| We send | `{"event": "partial", "text": "...", "utterance_id": 1}` | the sentence so far, about every 0.4 s while they speak |
| We send | `{"event": "final", "text": "...", "utterance_id": 1, "start_s": 3.42, "end_s": 6.10, "language": "yo", "languages": ["yo", "en"]}` | the finished sentence, once they pause, with the language heard (`languages` lists every one when the caller switches); with hint options it also carries `raw_text`, `keyterms_found` (times from the start of the stream) and `changes` |
| We send | `{"event": "heartbeat"}` | the connection is alive |
| We send | `{"event": "error", "status": 401, "detail": "..."}` | the request was refused, or the stream had to stop; `detail` says why (then the socket closes) |
| We send | `{"event": "closed", "reason": "done", "audio_seconds": 12.4}` | always the last message before the socket closes: `reason` is `done`, or `error` after an `error` event; `audio_seconds` is what you sent and are billed for |

One connection carries a whole conversation: each sentence gets its own `utterance_id`, and you can keep streaming after a `final`.

```python
import asyncio, json, os
from websockets.asyncio.client import connect

async def transcribe(pcm: bytes) -> list[str]:
    url = "wss://api.plotweaver.app/v1/transcriptions/stream"  # 16 kHz PCM16; add ?sample_rate=8000&encoding=mulaw for phone audio
    finals = []
    async with connect(url, additional_headers={"X-API-Key": os.environ["PLOTWEAVER_API_KEY"]}) as ws:
        async def listen():
            async for message in ws:
                event = json.loads(message)
                if event["event"] == "final":
                    finals.append(event["text"])
                elif event["event"] == "error":
                    raise RuntimeError(event["detail"])
        listener = asyncio.create_task(listen())
        for i in range(0, len(pcm), 3200):  # 100 ms frames, sent in real time
            await ws.send(pcm[i:i + 3200])
            await asyncio.sleep(0.1)
        await ws.send(json.dumps({"event": "end"}))
        await asyncio.sleep(1)
        listener.cancel()
    return finals
```

Billed per second of audio you send, however the connection ends. One connection carries up to 30 minutes of audio and closes after 30 seconds without any message from you. Refusals use the same status codes as the HTTP endpoints (`401`, `402`, `403`, `429`), sent as an `error` event; the close code is 4000 plus the status.

A stream never stops without saying why. If it has to end, you get an `error` event, then `closed`, then the close code 4000 plus the status:

| Status | What happened | What to do |
|---|---|---|
| `408` | nothing arrived from you for 30 seconds, usually your network | reconnect and carry on |
| `413` | the stream reached 30 minutes of audio | open a new stream |
| `502` | the connection to speech to text dropped | reconnect and send the audio after the last `final` again |
| `504` | speech to text stopped responding | reconnect and send the audio after the last `final` again |

Every `final` you received before the `error` is complete. If the socket closes with no `closed` message at all, the connection was cut between you and us (a network drop): reconnect. Up to 16 real-time connections are served at once (8 per account); when the service is at capacity the connection is refused at once with `{"event": "error", "status": 429, "retry_after_s": 5}` and close code `4429`. Retry after that many seconds.

---
## Translation

### `POST /v1/translations`

```json
{ "text": "How are you doing today?", "source_language": "en", "target_language": "ha" }
```

```json
{
  "request_id": "4e7d…",
  "source_language": "en",
  "target_language": "ha",
  "translated_text": "Yaya kake yau?",
  "pivoted": false,
  "pivot_intermediate_text": null,
  "model": "storm-mt-2.0"
}
```

Translation runs on **STORM MT 2.0**, one model for all 20 directions between `en`, `yo`, `ha`, `ig` and `pcm`. Pairs without English (e.g. `yo` → `ig`) are translated directly, so `pivoted` is always `false`; the field stays for compatibility.

Up to 2,000 characters per request. Send whole sentences: fragments of a few words cut from a transcript lose their meaning. Line breaks are kept. If many requests arrive at once, a request waits a few seconds for room; past that the API answers `429` with `Retry-After`. Translations can make mistakes, so check important text (medical, legal, financial) with a fluent speaker.

---

## Documents

### `POST /v1/documents/text`: get the text of a web page or document

Pull the readable text out of a web page, PDF, Word (`.docx`) or text file, ready to send to `POST /v1/speech`. Web pages give their main article text, without menus or adverts. Send **either** a `file` (multipart, up to 15 MB) **or** a `url` form field. Nothing is billed: you pay only when the text is spoken.

```bash
curl https://api.plotweaver.app/v1/documents/text \
  -H "X-API-Key: pw_prod_xxxxxxxxxxxxxxxxxxxxxxxx" \
  -F url=https://example.com/news/story
```

```json
{
  "title": "Lagos gets a new library",
  "text": "The state opened a new public library on Monday...",
  "characters": 1840,
  "words": 312,
  "source": "url",
  "pages": null,
  "truncated": false,
  "warning": null
}
```

| Field | Notes |
|---|---|
| `source` | `url`, `pdf`, `docx` or `text` |
| `pages` | PDFs only |
| `truncated` | `true` when the document was longer than 100,000 characters; the text stops at a sentence end |
| `warning` | Set when a PDF looks partly scanned (pictures of pages have no text), so some text may be missing |

Errors are `422` with a plain explanation: a scanned PDF with no text, a password-protected file, a page that needs a sign-in, or a link to a private address. Speech takes up to 5,000 characters per request: split longer text at paragraph ends and send the parts in order.

## Dubbing

### `POST /v1/dubbing`: dub a video or recording into another language

Upload a video or recording and get it back speaking another language: in the speaker's own voice, or one of ours. STORM ASR hears every line, STORM MT translates it, and STORM TTS speaks it phrase by phrase in the speaker's own rhythm, starting where they started and breathing where they breathed. Background music and sound effects stay at their own level; a background that is only room noise is replaced with a quiet bed of the room's own sound. The picture is never re-encoded: the video comes back exactly as uploaded, at the same size and quality, with the new sound.

**One speaker for now.** Dubbing follows one main speaker. If several people talk, they are all voiced in the main speaker's voice.

The job runs in the background (a 10 minute video takes a few minutes), even if you close the app; the dub is kept for 24 hours, then deleted. Poll `GET /v1/dubbing/{id}` until `status` is `done`.

**Price.** One price for the whole dub, whatever it takes to make it: 3 plan minutes per minute of video (US$0.18 a minute on Pay as you go), charged only when the dub is finished. A dub that fails costs nothing. Changing a line afterwards is billed as what it uses: the speech for that line, plus translation when you correct the original.

```bash
curl https://api.plotweaver.app/v1/dubbing \
  -H "X-API-Key: pw_prod_xxxxxxxxxxxxxxxxxxxxxxxx" \
  -F file=@sermon.mp4 \
  -F target_language=en \
  -F voice=clone \
  -F rights_confirmed=true
```

| Field | Notes |
|---|---|
| `file` | MP4, MOV, MKV, WebM (H.264, H.265, VP9, AV1) or MP3, WAV, M4A, OGG, FLAC. Up to 10 minutes and 500 MB |
| `target_language` | `yo`, `ha`, `ig`, `pcm` or `en` |
| `source_language` | The language spoken now, or `auto` (default) to detect it |
| `voice` | `clone` (default) speaks in the speaker's own voice; or a voice id from `GET /v1/voices`, or one of your cloned voices |
| `rights_confirmed` | Required `true` with `voice=clone`: you confirm you have the right to use the speaker's voice (Voice Cloning Policy) |
| `notify` | Optional. `true` emails the account owner when the dub is ready or fails, with a link to it. Off by default for API keys, on in the app |
| `background` | `auto` (default), `keep` (always keep what is behind the voice) or `drop` (the new voice over the room's own quiet sound) |

The reply is the job (`202`). When done it has `files` (signed links, valid for an hour; fetch the job again for fresh ones) and `lines`:

```json
{
  "id": "5f0c...",
  "status": "done",
  "source_language": "yo",
  "target_language": "en",
  "voice_used": "speaker's own voice",
  "background": "room_tone",
  "files": {
    "video.mp4": { "url": "/v1/dubbing/5f0c.../files/video.mp4?exp=...&sig=...", "download_url": "..." },
    "audio.mp3": { "url": "...", "download_url": "..." },
    "subtitles.srt": { "url": "...", "download_url": "..." },
    "original.srt": { "url": "...", "download_url": "..." }
  },
  "lines": [
    { "index": 0, "start": 1.2, "end": 5.8, "source_text": "Ẹ̀yin ará, ẹ kú àárọ̀.", "text": "Brothers and sisters, good morning.",
      "placed_start": 1.2, "placed_end": 4.9, "speed": 1.0, "fit": "ok", "status": "ready", "versions": 1, "version": 1 }
  ]
}
```

`status` moves through `queued`, `checking`, `separating`, `transcribing`, `translating`, `choosing_voice`, `voicing`, `mixing`, then `done` (or `failed` with `error`). `fit` is `tight` when a line was spoken a little faster (never more than 1.1x while the video has room) and `overflow` when it runs on into the pause after it; the dub catches up in the speaker's longer pauses, so you don't need to change it. A line with `"note": "shortened"` was given a shorter wording because the whole dub would otherwise have run past the end of the video; `full_text` keeps the full translation.

### Correcting a line

| Request | What it does |
|---|---|
| `PATCH /v1/dubbing/{id}/lines/{index}` with `{"source_text": "..."}` | Corrects what was said (for example a misheard word): STORM MT translates it again, then the line is voiced |
| `PATCH /v1/dubbing/{id}/lines/{index}` with `{"text": "..."}` | Changes the line in the new language and voices it exactly as written |
| `POST /v1/dubbing/{id}/lines/{index}/regenerate` | Voices the line again as it is (a new take) |
| `POST /v1/dubbing/{id}/lines/{index}/use` with `{"version": 1}` | Goes back to an earlier take |

Each returns `202`; the line shows `"status": "voicing"` and the files are updated within seconds. Only that line is redone.

`GET /v1/dubbing` lists your dubs from the last 24 hours; `DELETE /v1/dubbing/{id}` deletes one. Dubs and their files are deleted after 24 hours.

**Billing:** one charge per finished dub, 3 plan minutes per minute of video (shown on your usage as *Dubbing*). A corrected line is billed as text to speech for that line, plus translation when you correct the original.

## Voice isolation

### `POST /v1/voice-isolation`: keep only the voice in a recording or video

Upload a video (MP4, MOV, MKV, WebM) or recording (MP3, WAV, M4A, OGG, FLAC), up to 10 minutes and 500 MB, as multipart `file`. Optional: `title`, `notify` (email when ready; on in the app, off for API keys). Returns `202` with the job; poll `GET /v1/voice-isolation/{id}` until `status` is `done`.

Everything that isn't voice is removed: music, traffic, crowds, wind, hum. Every voice is kept (two people talking both stay) and singing counts as voice. Loudness is left as it was.

When done, `files` holds signed links (each with `url` to play and `download_url` to save):

| File | What it is |
| --- | --- |
| `voice.mp3`, `voice.wav` | the voice alone |
| `background.mp3` | everything that was removed |
| `original.mp3` | the sound as uploaded, for before and after |
| `video.mp4` | videos only: the same video with only the voice |
| `original.mp4`, `background.mp4` | videos only: the video as uploaded, and with only what was removed |

Billed once when it's finished, by the length of the recording: 1 plan minute per minute. A job that fails costs nothing. Files are kept for 24 hours. Also: `GET /v1/voice-isolation` (your recent jobs) and `DELETE /v1/voice-isolation/{id}`.

## Usage and billing

Every call is recorded against the API key that made it. Text to speech, voice cloning, speech to text, translation and dubbing, in the PlotWeaver app or through the API, all draw on **one pool of minutes**. Every account starts with a free trial of 100 minutes over 7 days (card on file, nothing charged). Plans, pay as you go and Enterprise are on the [pricing page](https://www.plotweaver.app/pricing); you choose and change them in the app under **Billing**.

| Service | Unit | What is measured | Weight |
|---|---|---|---|
| Text to speech | minutes | length of the audio returned | 1× |
| Voice cloning | minutes | length of the audio spoken in a cloned voice | 1× |
| Speech to text | minutes | length of the audio you send (real time: the audio sent) | 0.05× |
| Translation | characters | 1,000 characters of source text count as 1 minute | 1.5× |
| Dubbing | minutes | length of the video or recording, once, when the dub is finished | 3× |

Each request is rounded up to the next second. Speech to text counts 0.05×, so one minute from the pool transcribes 20 minutes of audio: US$0.003 a minute (US$0.18 an hour) on Pay as you go, less on a plan.

| Plan | Price | Minutes included | Extra minutes | Requests per minute |
|---|---|---|---|---|
| Pay as you go | US$0.06 a minute, prepaid from US$10 | none | US$0.06 each | 60 |
| Starter | US$49 a month | 1,000 | US$0.055 each | 300 |
| Growth | US$149 a month | 5,000 | US$0.045 each | 1,000 |
| Business | US$495 a month | 20,000 | US$0.035 each | 2,000 |
| Enterprise | committed use, from US$1,500 a month | agreed | agreed | agreed |

Annual plans are 10% off, paid yearly. The request limit counts every call to speech, transcription and translation across all of your keys; over it, calls return `429` with `detail.code` `rate_limit_exceeded` and a `Retry-After` header.

| `detail.code` | Meaning |
|---|---|
| `billing_setup_required` | No active plan, trial or prepaid balance: choose a plan or top up in the app |
| `payment_overdue` | A payment failed and the grace period has ended: update your card |
| `usage_limit_reached` | This month's minutes or your spending cap are used up; the body says how much is used and when it resets |

### `GET /v1/billing/account`

Your plan, payment status and this month's bill: minutes used and left, amounts already charged and what is still due. Sign in with your dashboard account (bearer token). `GET /v1/billing/payments` lists the invoices Stripe has charged, with links to each receipt.

### `GET /v1/billing`

This month so far: for each product its allowance, usage, remaining and running cost, plus the total. Sign in with your dashboard account (bearer token).

### `GET /v1/billing/invoices`

Your invoices, newest first. `GET /v1/billing/invoices/{period}` returns one month (`period` is `YYYY-MM`) and `GET /v1/billing/invoices/{period}/pdf` downloads it.

### `GET /v1/usage/summary`

Query: `start`, `end` (dates, UTC, inclusive; default the last 30 days, maximum 366 days).

Returns totals (requests, failed requests, characters, audio seconds, voices cloned, cost, languages used) and breakdowns `by_product`, `by_service`, `by_model`, `by_language`, `language_models` (which model served each language), `by_day` and `by_key` (requests, usage and cost for each of your API keys, plus calls made from the dashboard).

`GET /v1/usage/report.pdf` (same query) downloads it as a PDF.

---

## Errors

Errors are JSON: `{"detail": "...", "path": "...", "timestamp": "..."}`.

| Status | Meaning | What to do |
|---|---|---|
| `400` | Invalid input: unsupported language, voice not available for the language, text too long | Fix the request |
| `401` | Bad API key | Check the key |
| `402` | `billing_setup_required` or `payment_overdue` (see `detail.code`) | Choose a plan or update your card under Billing |
| `403` | `access_expired`, `service_not_enabled` or `account_suspended` (see `detail.code`) | Contact PlotWeaver |
| `404` | Voice not found | Check `voice_id` |
| `413` | Upload too large | Shorten the audio |
| `422` | Body failed validation | See `detail` |
| `429` | `rate_limit_exceeded`: your plan's requests per minute are used up (see `Retry-After`). `usage_limit_reached`: this month's allowance is used up. A plain `429` with `Retry-After` on speech or real-time transcription means the engine is at capacity right now. | Wait for `Retry-After` and retry, or upgrade for a higher limit |
| `502` | The model engine failed | Retry once; contact support with `X-Request-ID` if it persists |
| `503` | Engine busy or unreachable | Retry with backoff |

