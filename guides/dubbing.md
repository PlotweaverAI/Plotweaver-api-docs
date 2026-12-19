# Dubbing

Dub a video or recording into Yoruba, Hausa, Igbo, Nigerian Pidgin or Nigerian English, in the speaker's own voice or one of ours.

How it works: STORM ASR hears every line, STORM MT translates it, and STORM TTS speaks it phrase by phrase in the speaker's own rhythm, starting where they started. Background music and sound effects stay at their own level. A background that is only room noise is replaced with a quiet bed of the room's own sound. The picture is never re-encoded: the video comes back exactly as uploaded, with the new sound.

**One speaker for now.** Dubbing follows one main speaker. If several people talk, they are all voiced in the main speaker's voice.

## Start a dub

`POST /v1/dubbing` with `multipart/form-data`. The job runs in the background, and a 10 minute video takes a few minutes.

```bash
curl https://api.plotweaver.app/v1/dubbing \
  -H "X-API-Key: $PLOTWEAVER_API_KEY" \
  -F file=@sermon.mp4 \
  -F target_language=en \
  -F voice=clone \
  -F rights_confirmed=true
```

| Field | Type | Required | Description |
|---|---|---|---|
| `file` | file | yes | MP4, MOV, MKV, WebM (H.264, H.265, VP9, AV1) or MP3, WAV, M4A, OGG, FLAC. Up to 10 minutes and 500 MB. |
| `target_language` | string | yes | `yo`, `ha`, `ig`, `pcm` or `en`. |
| `source_language` | string | no | The language spoken now, or `auto` (default) to detect it. |
| `voice` | string | no | `clone` (default) speaks in the speaker's own voice; or a voice id from `GET /v1/voices`, or one of your cloned voices. |
| `rights_confirmed` | boolean | with `clone` | `true` confirms you have the right to use the speaker's voice. |
| `background` | string | no | `auto` (default), `keep` (always keep what is behind the voice) or `drop` (the new voice over the room's own quiet sound). |
| `notify` | boolean | no | `true` emails the account owner when the dub is ready or fails. Off by default for API keys. |
| `title` | string | no | A name for the dub, shown in the app. |

The reply is the job, with `202`.

## Wait for it

Poll `GET /v1/dubbing/{id}` every few seconds until `status` is `done` (or `failed`, with `error`). On the way, `status` moves through `queued`, `checking`, `separating`, `transcribing`, `translating`, `choosing_voice`, `voicing` and `mixing`.

```python
from plotweaver import PlotWeaver

client = PlotWeaver()
job = client.dubbing.create(file="sermon.mp4", target_language="en", voice="clone", rights_confirmed=True)
job = client.dubbing.wait(job)
client.dubbing.download(job, "video.mp4", "sermon_en.mp4")
```

A finished job has `files` (signed links, valid for an hour; fetch the job again for fresh ones) and `lines`:

```json
{
  "id": "5f0c...",
  "status": "done",
  "source_language": "yo",
  "target_language": "en",
  "files": {
    "video.mp4": { "url": "...", "download_url": "..." },
    "audio.mp3": { "url": "...", "download_url": "..." },
    "subtitles.srt": { "url": "...", "download_url": "..." },
    "original.srt": { "url": "...", "download_url": "..." }
  },
  "lines": [
    { "index": 0, "start": 1.2, "end": 5.8, "source_text": "Ẹ̀yin ará, ẹ kú àárọ̀.", "text": "Brothers and sisters, good morning.",
      "fit": "ok", "status": "ready", "version": 1, "versions": 1 }
  ]
}
```

- `fit` is `tight` when a line was spoken a little faster (never more than 1.1x while the video has room), and `overflow` when it runs into the pause after it. The dub catches up in the speaker's longer pauses, so you don't need to change it.
- A line with `"note": "shortened"` was given a shorter wording so the dub would not run past the end of the video. `full_text` keeps the full translation.

## Correct a line

| Request | What it does |
|---|---|
| `PATCH /v1/dubbing/{id}/lines/{index}` with `{"source_text": "..."}` | Corrects what was said (for example a misheard word). It is translated again, then voiced. |
| `PATCH /v1/dubbing/{id}/lines/{index}` with `{"text": "..."}` | Changes the line in the new language and voices it exactly as written. |
| `POST /v1/dubbing/{id}/lines/{index}/regenerate` | Voices the line again as it is (a new take). |
| `POST /v1/dubbing/{id}/lines/{index}/use` with `{"version": 1}` | Goes back to an earlier take. |

Each returns `202`. The line shows `"status": "voicing"`, and the files are updated within seconds. Only that line is redone.

## Keep and delete

`GET /v1/dubbing` lists your dubs from the last 24 hours, and `DELETE /v1/dubbing/{id}` deletes one. Dubs and their files are deleted after 24 hours. Up to 2 dubs per account run at once.

## Billing

One charge per finished dub: 3 plan minutes per minute of video (US$0.18 a minute on Pay as you go), whatever it takes to make it. A dub that fails costs nothing. A corrected line is billed as text to speech for that line, plus translation when you correct the original.

Only dub someone's voice with their permission. See the [Voice Cloning Policy](https://app.plotweaver.app/voice-cloning-policy).
