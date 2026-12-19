# Voices

69 native Nigerian voices that speak all five Nigerian languages, voices for 80 more African languages, and the voices you clone.

## Listing voices

`GET /v1/voices` returns the built-in voices and the voices you have cloned. Every built-in voice has a playable sample, so you can listen before you generate anything.

```bash
curl "https://api.plotweaver.app/v1/voices?language=ig" \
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
    "sample_url": "https://.../samples/chinwe/ig.wav?X-Amz-Signature=...",
    "samples": [{ "language": "ig", "url": "https://.../samples/chinwe/ig.wav?..." }]
  }
]
```

| Query | Meaning |
|---|---|
| `language` | Every voice that can speak this language: the default voice and other native speakers first, then cross-lingual voices |
| `type` | `builtin` or `cloned` |

Sample links are signed and last one hour. Fetch the list again for fresh ones.

## Choosing a voice

Pass the voice id (`tola`) or the voice's name (`Adérónkẹ́`, with or without tone marks) as `voice_id`. Leave it out and you get the language's default voice.

Pick a voice whose native language matches your text whenever you can: a voice always sounds most natural in its own language.

## Cross-lingual voices

Every built-in STORM v1.5 voice can speak all five Nigerian languages. A Yoruba voice can read English, Hausa, Igbo or Pidgin, so one brand voice can stay the same across languages.

A voice speaking a language other than its native one is **cross-lingual**. The voice list marks it `cross_lingual: true`, and `POST /v1/speech` answers with `X-Cross-Lingual: true`. Voices you clone with `storm-gust` also speak all five Nigerian languages.

## Built-in Nigerian voices

69 voices, 41 female and 28 male, each a native speaker of the language they are listed under. Every one of them can speak all five languages.

| Native language | Female | Male |
|---|---|---|
| **Nigerian English** | `bisola`, `daisy`, `gloria`, `ifeyinwa`, `kemi`, `linda`, `patience`, `sandra`, `tola` | `anthony`, `emmanuel`, `henry`, `joseph` (default), `peter`, `stephen` |
| **Nigerian Pidgin** | `ufuoma` (default), `ese`, `ebiere`, `tamara`, `efe`, `mercy`, `ivie`, `doris`, `precious`, `vivian`, `peace` | `ovie`, `tega`, `monday`, `oghenero` |
| **Yoruba** | `abiola` (Abíọ́lá), `aderonke` (Adérónkẹ́, default), `ayomide` (Ayọ̀mídé), `folake` (Fọlákẹ́), `ibukun` (Ìbùkún), `mojisola` (Mọ́jísọ́lá), `olaitan` (Oláìtán), `yetunde` (Yétúndé) | `ayodeji` (Ayọ̀dèjì), `damilola` (Dàmilọ́lá), `gbenga` (Gbénga), `kola` (Kọ́lá), `olusegun` (Olúṣẹ́gun), `tobiloba` (Tóbilọ́ba) |
| **Hausa** | `asabe`, `bilkisu`, `khadija`, `ladi`, `maryam` (default), `rahama`, `safiya` | `aliyu`, `ibrahim`, `idris`, `kabiru`, `lawal`, `shehu`, `yusuf` |
| **Igbo** | `adanna`, `amarachi`, `chinwe` (default), `ebele`, `nkechi`, `uju` | `chidi`, `chukwuemeka`, `kelechi`, `somto`, `tochukwu` |

## Other African languages

Every language STORM v3 speaks outside Nigeria lists STORM v3's own voice first, with the id `storm`. It is the default when you send no `voice_id`. STORM Ensemble 3.0 voices follow, each speaking its own language only:

```bash
curl "https://api.plotweaver.app/v1/voices?language=sw" -H "X-API-Key: $PLOTWEAVER_API_KEY"
```

returns `storm` and then the Swahili Ensemble voices. Languages that only Ensemble speaks use their first Ensemble voice by default. See [Languages](languages.md) for every default.

## Your cloned voices

Voices you create with [voice cloning](voice-cloning.md) appear in the same list with `"type": "cloned"`, and work everywhere a built-in voice does.

## Earlier voice ids

The ids of our first catalogue (`morenike`, `adewale`, `amina`, `adaeze`, `yemi`, `john`) still work. Each now speaks with a STORM v1.5 voice of the same gender, a native speaker of the requested language where the old voice had one. The `X-Voice` header names the voice used. They are no longer listed: move to the new ids when convenient.
