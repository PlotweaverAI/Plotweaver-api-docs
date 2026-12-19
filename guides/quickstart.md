# Quickstart

Get a key and turn text into Yoruba speech in under two minutes.

### 1. Get an API key

Sign in to the [PlotWeaver app](https://app.plotweaver.app), open **API Keys** and select **Create key**.

Keep it in an environment variable rather than in your code:

```bash
export PLOTWEAVER_API_KEY="pw_prod_..."
```

### 2. Make your first audio

**curl**

```bash
curl -X POST https://api.plotweaver.app/v1/speech \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Ẹ kú àárọ̀, ẹ káàbọ̀ sí PlotWeaver.", "language": "yo"}' \
  --output welcome.wav
```

**Python** with the [official library](../sdks/python.md) (`pip install plotweaver`)

```python
from plotweaver import PlotWeaver

client = PlotWeaver()  # reads PLOTWEAVER_API_KEY

speech = client.speech.create(text="Ẹ kú àárọ̀, ẹ káàbọ̀ sí PlotWeaver.", language="yo")
speech.save("welcome.wav")
print("Voice:", speech.voice, "Model:", speech.model)
```

**JavaScript and TypeScript** with the [official library](../sdks/javascript.md) (`npm install plotweaver`)

```javascript
import { PlotWeaver } from "plotweaver";

const client = new PlotWeaver(); // reads PLOTWEAVER_API_KEY

const speech = await client.speech.create({ text: "Ẹ kú àárọ̀, ẹ káàbọ̀ sí PlotWeaver.", language: "yo" });
await speech.save("welcome.wav");
console.log("Voice:", speech.voice, "Model:", speech.model);
```

Any other language works with plain HTTP and the `X-API-Key` header, as in the cURL example.

Play `welcome.wav`. You just heard Adérónkẹ́, the default Yoruba voice on STORM v1.5.

### 3. Pick a voice

List every voice that can speak a language, each with a sample you can play first:

```bash
curl "https://api.plotweaver.app/v1/voices?language=pcm" \
  -H "X-API-Key: $PLOTWEAVER_API_KEY"
```

Then pass its id as `voice_id`:

```bash
curl -X POST https://api.plotweaver.app/v1/speech \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "How far? Your order don land, e go reach you by two o clock.", "language": "pcm", "voice_id": "ovie"}' \
  --output order.wav
```

### 4. Go further

- **[Stream speech](streaming-speech.md)**: Start playing in about 0.1 seconds.
- **[Transcribe audio](speech-to-text.md)**: Turn Nigerian speech into text and subtitles.
- **[Clone a voice](voice-cloning.md)**: Your own voice, in all five Nigerian languages.
- **[Use it from your AI assistant](https://github.com/PlotweaverAI/Plotweaver-mcp-docs)**: No code: just ask.

> [!TIP]
> Every response carries an `X-Request-ID` header. Log it: it is the fastest way for our team to find a request if you ever need help.
