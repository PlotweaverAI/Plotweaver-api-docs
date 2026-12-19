# JavaScript and TypeScript library

```bash
npm install plotweaver
```

Node 18 or newer, plus Bun, Deno and edge runtimes. ES modules and CommonJS, fully typed.

```ts
import { PlotWeaver } from "plotweaver";

const client = new PlotWeaver(); // reads PLOTWEAVER_API_KEY

const speech = await client.speech.create({ text: "Ẹ kú àárọ̀, ẹ káàbọ̀ sí PlotWeaver.", language: "yo" });
await speech.save("welcome.wav");

const result = await client.transcriptions.create({ file: "welcome.wav" });
console.log(result.text, result.languages_detected);
```

| Area | Methods |
|---|---|
| Text to speech | `speech.create`, `speech.stream`, `speech.clone` |
| Speech to text | `transcriptions.create`, `transcriptions.subtitles`, `transcriptions.realtime` |
| Translation | `translations.create` |
| Voices | `voices.list`, `voices.get`, `voices.clone`, `voices.update`, `voices.delete`, `voices.consentPrompt`, `voices.referenceAudio` |
| Languages | `languages.list`, `languages.get` |
| Documents | `documents.text` |
| Dubbing | `dubbing.create`, `dubbing.wait`, `dubbing.download`, `dubbing.correctLine`, `dubbing.regenerateLine`, `dubbing.useTake` |
| Voice isolation | `voiceIsolation.create`, `voiceIsolation.wait`, `voiceIsolation.download` |
| Usage | `usage.summary` |

The client refuses to start in a browser, where anyone could copy your key. Call PlotWeaver from your backend.

Busy engines (429, 502, 503, 504) and network errors are retried twice with backoff, honouring `Retry-After`. Errors are typed by status: `RateLimitError`, `PaymentRequiredError`, `AuthenticationError` and so on, each with `status`, `code`, `requestId` and `retryAfter`. Pass `{ signal }` to cancel any call.

Full guide and examples: [github.com/PlotweaverAI/plotweaver-js](https://github.com/PlotweaverAI/plotweaver-js)
