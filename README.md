<p align="center"><img src="https://raw.githubusercontent.com/PlotweaverAI/Plotweaver-api-docs/main/assets/banner.png" alt="PlotWeaver API documentation" width="100%"></p>

# PlotWeaver API documentation

PlotWeaver is speech AI for African languages. One API gives you:

- **Text to speech** in Yoruba, Hausa, Igbo, Nigerian Pidgin, Nigerian English and more than 80 African languages.
- **Voice cloning** from 5 to 10 seconds of one person.
- **Speech to text** for the five Nigerian languages and speech that mixes them, plus 20 more African languages in beta.
- **Translation** between English, Yoruba, Hausa, Igbo and Nigerian Pidgin.
- **Dubbing** of videos and recordings, and **voice isolation**.

The same services work in the [PlotWeaver app](https://app.plotweaver.app) and, for AI assistants, through the [PlotWeaver MCP](https://github.com/PlotweaverAI/Plotweaver-mcp-docs).

## Basics

| | |
|---|---|
| Base URL | `https://api.plotweaver.app/v1` |
| Authentication | `X-API-Key: pw_prod_...` on every request (create keys in the app under **API Keys**) |
| Request bodies | JSON, or `multipart/form-data` for files |
| Interactive reference | `https://api.plotweaver.app/docs` |
| This reference as Markdown | `https://api.plotweaver.app/v1/docs.md` |

Keep your key on your server. Never put it in a mobile app, a browser bundle or a public repository.

## First request

```bash
curl -X POST https://api.plotweaver.app/v1/speech \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Ẹ kú àárọ̀, ẹ káàbọ̀ sí PlotWeaver.", "language": "yo"}' \
  --output welcome.wav
```

Or with a library:

```bash
pip install plotweaver
npm install plotweaver
```

See [Quickstart](guides/quickstart.md) for the full walkthrough.

## Models

You rarely choose a model: send a language and a voice, and the API sends the request to the right one.

| Model | Used for |
|---|---|
| STORM v1.5 (`storm-v1`) | Built-in voices for the five Nigerian languages |
| STORM Gust 1.0 (`storm-gust`) | Voice cloning and the fastest streaming in the five Nigerian languages |
| STORM Ensemble 3.0 (`storm-ensemble`) | Built-in voices for 57 African languages outside Nigeria |
| STORM v3 (`storm-v3`) | 70 African languages, with a preset or cloned voice |
| STORM ASR 2.0 | Speech to text for the five Nigerian languages and mixed speech |
| STORM ASR 3.0 (beta) | Speech to text for 20 more African languages |
| STORM MT 2.0 | Translation in all 20 directions between `en`, `yo`, `ha`, `ig` and `pcm` |

## Contents

**Getting started**

- [Quickstart](guides/quickstart.md)
- [Authentication](guides/authentication.md)
- [Languages](guides/languages.md)
- [Voices](guides/voices.md)

**Text to speech**

- [Text to speech](guides/text-to-speech.md)
- [Streaming speech](guides/streaming-speech.md)
- [Voice cloning](guides/voice-cloning.md)

**Speech to text**

- [Speech to text](guides/speech-to-text.md)
- [Real-time transcription](guides/realtime-transcription.md)

**Translation, documents and media**

- [Translation](guides/translation.md)
- [Documents](guides/documents.md)
- [Dubbing](guides/dubbing.md)
- [Voice isolation](guides/voice-isolation.md)

**Walkthroughs**

- [Phone voice agent](guides/build/phone-voice-agent.md)
- [Video subtitles](guides/build/video-subtitles.md)
- [Multilingual announcements](guides/build/multilingual-announcements.md)
- [Voiceover from a document](guides/build/voiceover-from-a-document.md)

**Account**

- [Billing](guides/billing.md)
- [Limits](guides/limits.md)
- [Errors](guides/errors.md)
- [Security and data](guides/security-and-data.md)
- [Support](guides/support.md)

**Reference**

- [API reference](api-reference/README.md): every endpoint, field and response
- [Python library](sdks/python.md)
- [JavaScript and TypeScript library](sdks/javascript.md)
- [PlotWeaver MCP](https://github.com/PlotweaverAI/Plotweaver-mcp-docs)

## Support

Write to [info@plotweaver.app](mailto:info@plotweaver.app) and include the `X-Request-ID` header from the response you are asking about.
