# Languages

86 languages for speech, 70 for voice cloning, 25 for transcription (20 of them in beta) and five for translation.

PlotWeaver speaks **86 languages**. The five Nigerian languages have every service. The others have text to speech, and most of them voice cloning too.

| Service | Languages |
|---|---|
| Text to speech | 86 |
| Voice cloning | 70 |
| Speech to text | 5 (`yo`, `ha`, `ig`, `pcm`, `en`), plus 20 in beta on STORM ASR 3.0 |
| Translation | Any pair of `yo`, `ha`, `ig`, `pcm`, `en` |
| Streaming speech and real-time transcription | 5: `yo`, `ha`, `ig`, `pcm`, `en` |

Languages are addressed by code (`yo`) or by name (`Yoruba`), in any letter case.

## The live list

`GET /v1/languages` needs no key and is always current. Filter it with `?service=tts`, `tts_clone`, `asr` or `translation`.

```bash
curl "https://api.plotweaver.app/v1/languages?service=asr"
```

```json
[
  {
    "code": "yo",
    "name": "Yoruba",
    "services": ["tts", "tts_clone", "asr", "translation"],
    "tts_models": ["storm-v1", "storm-gust", "storm-v3"],
    "default_tts_model": "storm-v1",
    "default_voice_id": "aderonke"
  }
]
```

## How a request finds its model

You normally never choose a model. The API picks one from the language and the voice, and the `X-Model` response header tells you which engine answered. Pin one with `"model"` when you need to.

| Model | Used for | Chosen when |
|---|---|---|
| `storm-v1` | STORM v1.5, the built-in Nigerian voices. Highest quality, streams. | The language is `yo`, `ha`, `ig`, `pcm` or `en` and no cloned voice is given |
| `storm-gust` | STORM Gust 1.0: voice cloning in the Nigerian languages, and the fastest streaming | You use a voice cloned in a Nigerian language, or ask for `"mode": "speed"` |
| `storm-ensemble` | STORM Ensemble 3.0: built-in voices for 57 African languages outside Nigeria. Whole files only. | The language has Ensemble voices |
| `storm-v3` | STORM v3: 70 African languages, with a preset voice or cloning. Also available for the Nigerian languages if you prefer its sound. | Any other language, and cloning outside Nigeria |

## Nigerian languages

| Language | Code | Speech | Cloning | Transcription | Translation | Default voice |
|---|---|---|---|---|---|---|
| Nigerian English | `en` | Yes | Yes | Yes | Yes | `bisola` |
| Yoruba | `yo` | Yes | Yes | Yes | Yes | `aderonke` |
| Hausa | `ha` | Yes | Yes | Yes | Yes | `maryam` |
| Igbo | `ig` | Yes | Yes | Yes | Yes | `chinwe` |
| Nigerian Pidgin | `pcm` | Yes | Yes | Yes | Yes | `ufuoma` |

**Code-switching.** Text that mixes languages ("Ẹ kú àárọ̀ everyone, the meeting starts at ten") is read in one voice: set `language` to the main language of the text. Speech to text needs no language at all and handles mixed speech on its own.

## Other African languages

Twenty of these also have speech to text in beta on STORM ASR 3.0 (recordings only, with `language` required): `af`, `am`, `bas`, `bem`, `dyu`, `fon`, `xh`, `kab`, `rw`, `lg`, `luo`, `nso`, `fuc`, `st`, `sw`, `ss`, `tig`, `tn`, `wo` and `zu`. See [Speech to text](speech-to-text.md#more-african-languages-beta).

The voice in the last column is the default. `storm` is STORM v3's own voice; a named id is a STORM Ensemble 3.0 voice. 16 languages are spoken only by Ensemble, among them Adangme, Bimoba, Buli, Deg, Gonja, Kabuverdianu and Kasem.

| Language | Code | Engines | Cloning | Default voice |
|---|---|---|---|---|
| Acholi | `ach` | `storm-ensemble`, `storm-v3` | Yes | `aciro` |
| Adangme | `ada` | `storm-ensemble` |  | `tetteh` |
| Afrikaans | `af` | `storm-ensemble`, `storm-v3` | Yes | `magriet` |
| Akan | `ak` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Amharic | `am` | `storm-ensemble`, `storm-v3` | Yes | `tesfaye` |
| Arabic | `ar` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Bambara | `bm` | `storm-v3` | Yes | `storm` |
| Baoulé | `bci` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Basaa | `bas` | `storm-v3` | Yes | `storm` |
| Bemba | `bem` | `storm-v3` | Yes | `storm` |
| Bimoba | `bim` | `storm-ensemble` |  | `naab` |
| Buli | `bwu` | `storm-ensemble` |  | `atiah` |
| Chichewa | `ny` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Dagaare | `dga` | `storm-ensemble`, `storm-v3` | Yes | `dapilah` |
| Dagbani | `dag` | `storm-ensemble`, `storm-v3` | Yes | `mahama` |
| Deg | `mzw` | `storm-ensemble` |  | `yendi` |
| Dyula | `dyu` | `storm-v3` | Yes | `storm` |
| Efik | `efi` | `storm-v3` | Yes | `storm` |
| Ewe | `ee` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Ewondo | `ewo` | `storm-v3` | Yes | `storm` |
| Fante | `fat` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Fon | `fon` | `storm-v3` | Yes | `storm` |
| Fulfulde | `fuv` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Ga | `gaa` | `storm-v3` | Yes | `storm` |
| Gonja | `gjn` | `storm-ensemble` |  | `seidu` |
| Kabuverdianu | `kea` | `storm-ensemble` |  | `carminha` |
| Kabyle | `kab` | `storm-v3` | Yes | `storm` |
| Kalenjin | `kln` | `storm-v3` | Yes | `storm` |
| Kamba | `kam` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Kasem | `xsm` | `storm-ensemble` |  | `atanga` |
| Kikuyu | `ki` | `storm-ensemble`, `storm-v3` | Yes | `wanjiru` |
| Kimeru | `mer` | `storm-ensemble`, `storm-v3` | Yes | `kanyua` |
| Kinyarwanda | `rw` | `storm-v3` | Yes | `storm` |
| Konkomba | `xon` | `storm-ensemble` |  | `imoro` |
| Kposo | `kpo` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Kusaal | `kus` | `storm-ensemble` |  | `abugri` |
| Lelemi | `lef` | `storm-ensemble` |  | `kossi` |
| Lingala | `ln` | `storm-ensemble`, `storm-v3` | Yes | `tshibangu` |
| Lozi | `loz` | `storm-v3` | Yes | `storm` |
| Luganda | `lg` | `storm-ensemble`, `storm-v3` | Yes | `namuli` |
| Luo | `luo` | `storm-ensemble`, `storm-v3` | Yes | `otieno` |
| Malagasy | `mg` | `storm-ensemble`, `storm-v3` | Yes | `hanitra` |
| Masaaba | `myx` | `storm-ensemble`, `storm-v3` | Yes | `wanyama` |
| Moroccan Amazigh | `zgh` | `storm-v3` | Yes | `storm` |
| Ndebele | `nd` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Northern Sotho | `nso` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Ntcham | `bud` | `storm-ensemble` |  | `essodina` |
| Nyankole | `nyn` | `storm-ensemble`, `storm-v3` | Yes | `kobusingye` |
| Nzema | `nzi` | `storm-ensemble` |  | `kwamena` |
| Oromo | `om` | `storm-ensemble`, `storm-v3` | Yes | `diriba` |
| Pulaar | `fuc` | `storm-v3` | Yes | `storm` |
| Pular | `fuf` | `storm-v3` | Yes | `storm` |
| Sango | `sg` | `storm-v3` | Yes | `storm` |
| Sehwi | `sfw` | `storm-ensemble` |  | `kwabena` |
| Serer | `srr` | `storm-v3` | Yes | `storm` |
| Shona | `sn` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Sidama | `sid` | `storm-ensemble`, `storm-v3` | Yes | `sagale` |
| Sisaala | `sil` | `storm-ensemble` |  | `azara` |
| Soga | `xog` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Somali | `so` | `storm-ensemble`, `storm-v3` | Yes | `axmed` |
| Southern Sotho | `st` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Susu | `sus` | `storm-v3` | Yes | `storm` |
| Swahili | `sw` | `storm-ensemble`, `storm-v3` | Yes | `zawadi` |
| Swati | `ss` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Taita | `dav` | `storm-v3` | Yes | `storm` |
| Tarifit | `rif` | `storm-v3` | Yes | `storm` |
| Tigre | `tig` | `storm-v3` | Yes | `storm` |
| Tigrinya | `ti` | `storm-ensemble`, `storm-v3` | Yes | `yonas` |
| Tonga | `toi` | `storm-v3` | Yes | `storm` |
| Tsonga | `ts` | `storm-ensemble`, `storm-v3` | Yes | `tiyani` |
| Tswana | `tn` | `storm-ensemble`, `storm-v3` | Yes | `lorato` |
| Tunisian | `aeb` | `storm-v3` | Yes | `storm` |
| Twi | `tw` | `storm-ensemble`, `storm-v3` | Yes | `agyeman` |
| Umbundu | `umb` | `storm-ensemble` |  | `tchissola` |
| Vagla | `vag` | `storm-ensemble` |  | `musah` |
| Venda | `ve` | `storm-ensemble`, `storm-v3` | Yes | `ndivhuwo` |
| Wolaytta | `wal` | `storm-ensemble`, `storm-v3` | Yes | `tigist` |
| Wolof | `wo` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| isiXhosa | `xh` | `storm-ensemble`, `storm-v3` | Yes | `storm` |
| Zaghawa | `zag` | `storm-v3` | Yes | `storm` |
| Zulu | `zu` | `storm-ensemble`, `storm-v3` | Yes | `nomvula` |

> [!NOTE]
> Outside the five Nigerian languages, write numbers, amounts and dates as words: automatic text normalisation covers `yo`, `ha`, `ig`, `pcm` and `en`.
