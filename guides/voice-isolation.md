# Voice isolation

Keep only the voice in a recording or video. Music, traffic, crowds, wind and hum are removed. Every voice is kept, so two people talking both stay, and singing counts as voice. Loudness is left as it was.

## Start a job

`POST /v1/voice-isolation` with `multipart/form-data`:

```bash
curl https://api.plotweaver.app/v1/voice-isolation \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F file=@street-interview.mp4
```

| Field | Type | Required | Description |
|---|---|---|---|
| `file` | file | yes | A video (MP4, MOV, MKV, WebM) or recording (MP3, WAV, M4A, OGG, FLAC). Up to 10 minutes and 500 MB. |
| `title` | string | no | A name shown in the app. |
| `notify` | boolean | no | `true` emails the account owner when it is ready. Off by default for API keys. |

The reply is the job, with `202`.

## Get the result

Poll `GET /v1/voice-isolation/{id}` until `status` is `done`. Then `files` holds signed links, each with `url` to play and `download_url` to save:

| File | What it is |
|---|---|
| `voice.mp3`, `voice.wav` | The voice alone |
| `background.mp3` | Everything that was removed |
| `original.mp3` | The sound as uploaded, for before and after |
| `video.mp4` | Videos only: the same video with only the voice |
| `original.mp4`, `background.mp4` | Videos only: the video as uploaded, and with only what was removed |

```python
from plotweaver import PlotWeaver

client = PlotWeaver()
job = client.voice_isolation.create(file="street-interview.mp4")
job = client.voice_isolation.wait(job)
client.voice_isolation.download(job, "voice.wav", "interview_voice.wav")
```

`GET /v1/voice-isolation` lists your recent jobs, and `DELETE /v1/voice-isolation/{id}` deletes one. Files are kept for 24 hours.

## Billing

Billed once, when it is finished, by the length of the recording: 1 plan minute per minute. A job that fails costs nothing.
