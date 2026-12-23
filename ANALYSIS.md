# MOSAIC Analysis Format

Format version `1`. Part of the [MOSAIC protocol](SPEC.md), but the form for files and databases can be used without it.

An analysis describes how something sounds or looks: beats, sections, energy, instruments, directions,
themes, picture colours. The same parts (section 4) are used in two forms:

| Form | Describes | Times | Used for |
| --- | --- | --- | --- |
| **Endpoint analysis** (1.1) | What is heard at one endpoint, from the past to the end of the prediction | Relative to now, negative = past | The topic `analysis` ([SPEC.md 9.7](SPEC.md#97-analysis)) |
| **Content document** (1.2) | One song or film, independent of any playback | Seconds from its start | Files, databases, and as the material from which an app makes its endpoint analysis |

Only the endpoint analysis is sent over MOSAIC. There is exactly one per endpoint.

Goals:

- **Any amount of data.** Every part is optional. A quick real-time model delivers a beat grid, a
  strong offline model delivers everything.
- **Compatible in both directions.** Readers ignore what they do not know and manage without what is missing.
- **Honest.** Every part says who made it, how certain it is and which time range it covers.

This document defines data only. A database service (interface, accounts, hosting) is not part of version 1.

---

## 1. The two forms

### 1.1 Endpoint analysis

```json
{
  "t": 81230000000,
  "fromSec": -60.0,
  "toSec": 185.0,
  "producers": [ { "id": "sr", "app": "songrequest", "version": "7.3.2", "model": "song-analyzer 4.2" } ],
  "parts": {
    "grid": { "by": "sr", "confidence": 0.93, "bpm": 113.3, "firstBeatSec": -59.915, "beatsPerBar": 4, "firstBeatInBar": 3 }
  }
}
```

The fields, the window, `channels` and the rules for sending are defined in [SPEC.md 9.7](SPEC.md#97-analysis).
All times are seconds relative to `t`. It contains no `content` and no play ids, because one analysis can span
several songs, a mix of them, or a sound that nobody knows. Which songs these are is in the [timeline](SPEC.md#92-timeline).

### 1.2 Content document

```json
{
  "format": "mosaic-analysis",
  "formatVersion": 1,
  "content": {
    "kind": "song",
    "ids": ["mfp1:213041:52:4a951aa952aa952acd52a5552a5372a5aac51aacd1aacd22cd5264d566cd36ad", "isrc:GBARL9300135"],
    "title": "Never Gonna Give You Up",
    "artists": ["Rick Astley"],
    "durationSec": 213.09
  },
  "startSec": 0.052,
  "revision": 2,
  "producers": [
    { "id": "sr", "app": "songrequest", "version": "7.3.2", "model": "song-analyzer 4.2", "createdAt": "2026-12-22T19:00:00Z" }
  ],
  "parts": {
    "grid": { "by": "sr", "confidence": 0.93, "bpm": 113.3, "firstBeatSec": 0.31, "beatsPerBar": 4 }
  }
}
```

| Field | Meaning |
| --- | --- |
| `format`, `formatVersion` | Required. A reader refuses higher format versions |
| `content` | Required, section 2 |
| `startSec` | Time of the first audible sound in the file that was analysed (from `mfp1`, section 3). Needed to use the analysis with another file of the same recording |
| `revision` | Grows with every change of the document |
| `producers` | Who made the parts. `id` is used in `by` |
| `parts` | The results, section 4 |

**Times** are seconds from the first decoded sample of the analysed file. If another file of the same
recording is played, times are converted: `t_playing = t_analysis - startSec(analysis) + startSec(playing file)`.
If one of the two values is unknown, the times are used unchanged.

**Files** are UTF-8 JSON with the extension `.mosaic.json`, optionally gzip-compressed (`.mosaic.json.gz`).

### 1.3 Making the analysis of an endpoint

The app that sends the endpoint does this, because only it knows the mix. Its material is content documents
(a player, DJ software), the analyses of the endpoints that feed it (a router), or the signal itself.

**Step 1: convert the times.**

- From a content document, with each segment of the play in the timeline (`t`, `positionSec`, `rate`):

  ```
  sec = (segment.t - t) / 1000000 + (contentSec - positionSec) / rate
  ```

  Only what lies between the start and the end of the segment is used. A loop repeats its range as often as it is played; if its end is not known, up to the horizon, and the window ends there.
- If the position of the play is only known with an `accuracyMs` above 150 (SPEC.md 9.2), `grid` and `onsets` are left out: a wrong beat is worse than none.
- From the analysis of a feeding endpoint: `sec_new = sec_old + (t_old + delay - t_new) / 1000000`, with `t_old`
  in the own clock and the own delay in microseconds.

**Step 2: apply what the mix changes.**

| Change | Effect |
| --- | --- |
| Speed (`rate`) | `bpm` × `rate`; durations and `hopSec` ÷ `rate`. With a negative `rate`, `grid`, `sections` and `events` are left out |
| `keyShift`, or speed without `keyLock` | `key` is shifted. If the result is no semitone, `key` is left out |
| Loudness (`gain`, `levelGain`, `outputGain`) | `energy` and `spatial.channels` + 20 · log10(gain) dB; `stems` stay relative to the play |
| `bands`, filters | `energy.bands` in the same way, `level` as the power sum of the bands |
| `stems` | `stems.activity` × gain. Stems below 0.1 also lose their `onsets`, `vocal_in`, `vocal_out` and, for vocals, `lyrics` |

An analysis that comes from another endpoint already contains the mix of that endpoint, including its
`outputGain`. Only the own changes are added.

**Step 3: combine.** If only one of the plays has beats and sections, for example a song with a microphone
or a sound effect on top, its analysis is taken as it is. If several have them, there is one **leading play** at every moment:

- It is the play with the highest `gain * (0.5 + 0.5 * gain below 250 Hz)`. While the values differ by less than 0.15, the present one stays.
- The change is moved to the nearest start of a bar of the new play, if one is less than half a bar away. An app that knows better, for example from a planned transition, uses its own moment.
- If the mix is unknown, the play that has been running longest leads, with a `confidence` of at most 0.5.

| Part | Combined value |
| --- | --- |
| `grid`, `key`, `sections`, `character`, `themes`, `lyrics`, `patterns`, `cues`, `spatial.sources`, `spatial.direction` | From the leading play of that moment. At a change of the lead the old section ends and the new one begins. Two songs are never averaged |
| `events` | `drop`, `riser`, `downlifter`, `fill`, `key_change`, `tempo_change` from the leading play; all others from every play with a `gain` of at least 0.25. `cut` and `silence` only if nothing else is heard then. Equal types less than 50 ms apart are one event |
| `energy`, `spatial.channels` | Power sum: `10 * log10(sum of 10^(dB / 10))` |
| `stems.activity` | Highest value of `activity * gain` |
| `onsets` | All of the plays with a `gain` of at least 0.25 |
| `ambilight` | From the picture that is shown |

Series with a different `hopSec` are first converted to a common one. Parts that only some of the plays have get a `coverage`.
A producer that analyses the finished mix itself does not need this step; its result is better than the table.

**Step 4: single channels**, only if they differ and it is useful: steps 1 to 3 with the plays and gains of this channel ([SPEC.md 9.4](SPEC.md#94-channels)).

**The past** is kept from what was sent and heard: when a prediction has come true, it moves to negative times. Measured
values replace predicted ones, for example `energy`. Predictions that did not come true are removed.

---

## 2. Content

| Field | Meaning |
| --- | --- |
| `kind` | `song`, `movie`, `episode`, `clip`, `ad`, `sound`, `speech`, `live`, `unknown` |
| `ids` | List of ids, best first. May be empty |
| `title`, `artists`, `album`, `year`, `genres` | Metadata as text; `artists` and `genres` are lists |
| `series`, `season`, `episode` | For episodes |
| `durationSec` | Length of the file |
| `links` | Links to streaming platforms: `[ { "service": "spotify", "url": "https://…" } ]` |

An id is `<scheme>:<value>`:

| Scheme | Value | Identifies |
| --- | --- | --- |
| `mfp1` | Simple fingerprint, section 3 | The recording, compared with tolerance |
| `sha256` | SHA-256 of the file, lower-case hex | Exactly this file, or an encoding that was made from it for streaming |
| `isrc` | ISRC without hyphens, upper case | The recording |
| `musicbrainz` | Recording UUID | The recording |
| `acoustid` | AcoustID UUID | The recording |
| `chromaprint` | Compressed fingerprint of `fpcalc` | The recording (needs its own comparison) |
| `spotify`, `tidal`, `deezer`, `applemusic`, `beatport`, `youtube` | Track or video id of the platform | An entry on this platform |
| `imdb`, `tmdb` | Id, `tmdb` as `movie/603` or `tv/1396/1/1` | The film or episode |
| `x-<app>` | Any | An id that only this app understands |

**Are two contents the same?** Yes, if they share an identical id with the scheme `sha256`, `isrc`,
`musicbrainz`, `acoustid`, `imdb`, `tmdb` or one of the streaming platforms, or if their `mfp1` match.
An ISRC can be wrong or shared by different edits, and a film can exist in several cuts. Therefore the times of an analysis are only transferred if also `mfp1`
matches, or, if there is no `mfp1`, the durations differ by less than 1 s. Title and artist alone are only a hint.

Writers add only ids they know. An id is never guessed from the title.

---

## 3. Simple fingerprint `mfp1`

Purpose: recognise the same recording with very little work, even if one file is an MP3 and the other a
FLAC. It needs the complete song, but no FFT and no resampling. It is not suitable for finding a song from a short excerpt.

1. Decode the file. Average all channels to mono, floating point. Keep the sample rate.
2. Compute the RMS of blocks of 10 ms. `start` is the beginning of the first and `end` the end of the
   last block that is not more than 50 dB below the loudest block.
3. Make a second signal with a low-pass: `y[i] = y[i-1] + a * (x[i] - y[i-1])`, `a = 1 - exp(-2π * 200 / rate)`, starting with `y = 0` at the first sample of the file.
4. Divide the range from `start` to `end` into 129 equal windows. Compute the mean power of each window for both signals.
5. Bit `i` (0..127) is 1 if the power of window `i+1` is higher than that of window `i`. First the 128
   bits of the full signal, then the 128 bits of the low-pass signal, highest bit first, as 64 lower-case hex digits.
6. The id is `mfp1:<end - start in ms>:<start in ms>:<hex>`.

```python
import math
import numpy as np
from scipy.signal import lfilter

def mfp1(samples, rate):                      # samples: float array [frames, channels]
    x = samples.mean(axis=1).astype(np.float64)
    n = round(rate * 0.01)                    # 10 ms blocks
    blocks = len(x) // n
    rms = np.sqrt((x[:blocks * n].reshape(blocks, n) ** 2).mean(axis=1))
    loud = np.nonzero(rms >= rms.max() * 10 ** (-50 / 20))[0]
    start, end = loud[0] * n, (loud[-1] + 1) * n
    a = 1 - math.exp(-2 * math.pi * 200 / rate)
    low = lfilter([a], [1, a - 1], x)         # y[i] = y[i-1] + a * (x[i] - y[i-1])
    bits = ""
    for signal in (x, low):
        edges = [start + i * (end - start) // 129 for i in range(130)]
        power = [np.mean(signal[edges[i]:edges[i + 1]] ** 2) for i in range(129)]
        bits += "".join("1" if power[i + 1] > power[i] else "0" for i in range(128))
    ms = lambda frames: round(frames * 1000 / rate)
    return f"mfp1:{ms(end - start)}:{ms(start)}:{int(bits, 2):064x}"
```

**Comparison:** first the durations, then the number of different bits of the 256.

| Duration difference | Different bits | Result |
| --- | --- | --- |
| ≤ 500 ms | ≤ 24 | Same recording |
| ≤ 500 ms | 25–48 | Uncertain: confirm with another id or with title and artist |
| otherwise | | Different |

- Content shorter than 15 s or completely silent gets no `mfp1`.
- A database finds candidates by duration (± 500 ms) and then compares the bits.
- The `start` value is also the `startSec` of the content document.

**Test vector:** 20 s at 44100 Hz, both channels equal, sample `i` from 0 (`//` is integer division):

```
amp(i) = 0                                      for i < 22050
         0.1 + 0.8 * ((i//4410 * 37) % 101) / 100   otherwise
x(i)   = amp(i) * ( 0.5 * sin(2π*110*i/44100) * ((i//8820 * 53) % 89) / 88 + 0.5 * sin(2π*1760*i/44100) )

mfp1:19500:500:4a951aa952aa952acd52a5552a5372a5aac51aacd1aacd22cd5264d566cd36ad
```

**Status of the thresholds:** checked with 24 synthetic songs of similar structure. After band limiting,
noise, shifting and resampling at most 4 bits differed, after real MP3 (128 kbit/s), Opus (64 kbit/s) and AAC
(96 kbit/s) encoding of 6 songs at most 12. Two different songs differed by at least 97 bits. A test with a
large collection of real music is still open; the thresholds are to be confirmed with it before version 1.0 is final.

---

## 4. Parts

### 4.0 Common fields

In a content document, all times are positions in the file. In an endpoint analysis, the same fields are
relative to `t` and can be negative (1.1). The examples below use positions in a file. Every part is an object and can contain:

| Field | Meaning |
| --- | --- |
| `by` | `id` of the producer |
| `confidence` | 0..1, own estimate. Also possible on single entries |
| `coverage` | Analysed ranges `[[startSec, endSec], …]`. Missing = the whole content, or the whole window of an endpoint analysis. **Outside of it nothing is known**; readers MUST NOT take it for silence or the end |
| `estimated` | `true` if derived roughly, for example word times that were calculated from line times |
| `edited` | `true` if a person has checked or corrected it |

**Series** are values at a constant interval:

```json
{ "startSec": 0.0, "hopSec": 0.1, "values": [0.0, 0.2, 0.4] }
```

Value `i` belongs to the range from `startSec + i * hopSec` to `startSec + (i+1) * hopSec`. `null` in `values` means unknown.

**Values without a time**, for example `key.key` or `character.genres`, are valid from the beginning. Where they
change, `changes` lists the new values with their `sec`. This happens within a song, and in an endpoint analysis at every new song.

**An unknown end** (`endSec`) is left out in an endpoint analysis. In a content document it is always given.

**Combining several content documents** of the same content: part by part, never mixed inside one part. Order:
`edited` first, then the higher `confidence`, then the newer one. Parts whose `coverage` includes the needed time come before others.

### 4.1 `grid`: beats

```json
{
  "confidence": 0.95,
  "bpm": 124.0,
  "firstBeatSec": 0.112,
  "beatsPerBar": 4,
  "firstBeatInBar": 1,
  "tempoChanges": [ { "sec": 247.9, "bpm": 125.0 } ],
  "beats": [ { "sec": 0.112, "inBar": 1 }, { "sec": 0.596, "inBar": 2 } ]
}
```

- `beats` lists every beat and is exact for any tempo and irregular bars. If present, it takes precedence over the constant description.
- `inBar` starts at 1 = first beat of the bar. If the bar is unknown, `inBar`, `beatsPerBar` and `firstBeatInBar` are left out. They are not assumed to be 4/4.
- `tempoChanges` is sorted by `sec`. From `sec` on only the length of the beats changes. The beat phase and
  the bar count continue without a jump: `beat(x) = beat(sec) + (x - sec) * bpm / 60`. `sec` does not have to be a beat.
- If the beat phase jumps, for example at the change from one song to the next, the entry also has `firstBeatSec` (time of a beat, at or
  after `sec`) and, if known, `firstBeatInBar` and `beatsPerBar`: `{ "sec": 10.048, "bpm": 124.0, "firstBeatSec": 10.048, "firstBeatInBar": 1 }`.
  From `sec` on, only these values count. For frequent jumps `beats` is used instead.
- Times have at least millisecond resolution.

### 4.2 `key`

`{ "key": "Am", "camelot": "8A", "changes": [ { "sec": 250.0, "key": "Bm", "camelot": "10A" } ] }`

`key` is the tonic (`C C# D D# E F F# G G# A A# B`) with `m` for minor. If the key becomes unknown, the entry in `changes` has only `sec`.

### 4.3 `sections` and `patterns`

```json
{ "items": [ { "startSec": 0.112, "endSec": 31.08, "type": "intro", "label": "Intro", "confidence": 0.9, "energy": 0.4 } ] }
```

| `type` | |
| --- | --- |
| Calm or without beat | `silence`, `intro`, `break`, `breakdown`, `outro` |
| Song | `verse`, `pre_chorus`, `chorus`, `post_chorus`, `hook`, `bridge`, `instrumental`, `solo` |
| Electronic music | `build`, `drop`, `groove` |
| Film | `logo`, `opening`, `dialogue`, `action`, `music`, `credits` |
| | `unknown` |

A `break` is a short pause of the drums, a `breakdown` a longer calm part before the next build. A build-up
inside a verse is an own section `build`; the verse is split.

Sections are sorted and do not overlap. Gaps are allowed and mean "unknown". `label` is the original
name of the producer. A reader that does not know a type treats it like `unknown`.

`patterns` marks parts that sound the same:
`{ "layers": { "overall": [ { "startSec": 61.05, "endSec": 76.41, "id": "A", "variant": 0, "similarity": 1.0 } ] } }`.
Layers: `overall`, `drums`, `bass`, `vocals`, `other`. Same `id` = same music within the layer.
`variant` 0 is like the first time, other numbers are clear changes. In an endpoint analysis an `id` keeps its
meaning on this endpoint, also in later messages, and different songs have different ids.

### 4.4 `events`

```json
{ "items": [ { "type": "drop", "sec": 61.05, "confidence": 0.95 }, { "type": "riser", "sec": 53.0, "endSec": 61.0, "strength": 0.8 }, { "type": "lightning", "sec": 1204.2, "strength": 1.0, "color": "#dfe8ff", "azimuth": -40 } ] }
```

| Field | Meaning |
| --- | --- |
| `type` | See below |
| `sec`, `endSec` | Start and, for events with a duration, end |
| `strength` | 0..1 |
| `confidence` | 0..1 |
| `color` | `#rrggbb` |
| `azimuth`, `elevation` | Direction in degrees, as in [SPEC.md 11.6](SPEC.md#116-room) |
| `text` | Free description |

| Group | Types |
| --- | --- |
| Music | `drop`, `riser`, `downlifter`, `fill`, `cut` (sudden silence, with `endSec`), `impact`, `vocal_in`, `vocal_out`, `key_change`, `tempo_change`, `silence` (longer than 2 s, with `endSec`) |
| Film and effects | `lightning`, `thunder`, `explosion`, `gunshot`, `fire`, `flash`, `siren`, `water`, `wind`, `alarm`, `impact`, `scene_cut`, `flicker_start`, `flicker_end` (warning for photosensitive people) |

When a receiver triggers events and when an event is cancelled: [SPEC.md 9.7](SPEC.md#97-analysis).

### 4.5 `energy`

```json
{ "measure": "rms", "level": { "startSec": 0, "hopSec": 0.1, "values": [-60.0, -22.4] }, "bands": { "low": { "startSec": 0, "hopSec": 0.1, "values": [-70.0, -28.1] } } }
```

- `level`: loudness in **dB**, `measure` `rms` (dBFS) or `lufs` (momentary loudness).
- `bands`: RMS in dBFS of `sub` (below 60 Hz), `low` (60–250 Hz, or below 250 Hz if there is no `sub`),
  `mid` (250–4000 Hz), `high` (above 4000 Hz). Producers with other limits add `bandLimitsHz`, for example `[100, 1500]` for `low`, `mid`, `high`.
- Values are not normalised. A reader that needs 0..1 scales them itself.
- In an endpoint analysis these are the levels that are heard, with all gains. In a content document they are the levels in the file.

### 4.6 `stems` and `onsets`

- `stems`: activity 0..1 per instrument group as series: `{ "activity": { "vocals": { "startSec": 0, "hopSec": 0.05, "values": [0, 0.3] } } }`.
  Names: `vocals`, `drums`, `bass`, `guitar`, `piano`, `other`.
- `onsets`: exact times: `{ "kick": [0.112, 0.596], "snare": [0.354], "hat": [], "perc": [], "any": [0.112, 0.354] }`.
  An empty list means "none found", a missing one "not analysed". `any` is for producers that do not distinguish instruments.

### 4.7 `loudness`

`{ "integratedLufs": -8.1, "rangeLu": 5.2, "truePeakDb": -0.3, "samplePeakDb": -0.4, "integratedRmsDb": -9.0 }`

Values for a whole song or film, therefore only in content documents. Endpoint analyses use `energy`.

Only real measurements according to ITU-R BS.1770 are called `integratedLufs`, `rangeLu` and `truePeakDb`. Simpler values use `integratedRmsDb` and `samplePeakDb`.

### 4.8 `character`

```json
{
  "genres": [ { "name": "tech house", "confidence": 0.8 } ],
  "moods": [ { "name": "euphoric", "confidence": 0.6 } ],
  "arousal": 0.8,
  "valence": 0.55,
  "danceability": 0.9,
  "aggressiveness": 0.3,
  "halfTime": false,
  "curves": { "arousal": { "startSec": 0, "hopSec": 1.0, "values": [0.2, 0.3] } }
}
```

All numbers 0..1. `arousal`: calm to excited. `valence`: sad to happy.

`changes` lists other values from a moment on: `[ { "sec": 10.048, "genres": [ { "name": "house", "confidence": 0.7 } ], "arousal": 0.6 } ]`.
Each entry replaces **all** values without a time. `curves` run through independently of it.

### 4.9 `lyrics`

```json
{ "language": "en", "lines": [ { "startSec": 31.42, "endSec": 33.1, "text": "She was more", "words": [ { "startSec": 31.42, "endSec": 31.66, "text": "She" } ] } ] }
```

`words` is optional. `estimated: true` if the word times are calculated. Lyrics are protected by
copyright: apps pass them on only between the user's own peers and do not put them into shared databases.

### 4.10 `spatial` and `themes`

`spatial` describes surround sound: where sounds come from.

```json
{
  "layout": "5.1.0",
  "sources": [ { "name": "helicopter", "stem": "other", "points": [ { "sec": 12.0, "azimuth": -120, "elevation": 30, "level": 0.4 }, { "sec": 15.0, "azimuth": 100, "elevation": 40, "level": 0.7 } ] } ],
  "direction": { "startSec": 0, "hopSec": 0.1, "azimuth": [0, -20], "spread": [1.0, 0.4] },
  "channels": { "SL": { "startSec": 0, "hopSec": 0.1, "values": [-60, -31.5] } }
}
```

- `sources`: single sounds that move. Between points the way is interpolated along the shorter side. `level` 0..1.
- `direction`: overall direction of the sound over time. `spread` 0 = one point, 1 = everywhere.
- `channels`: level of each channel in dBFS. The simplest form, always possible for surround material.

`themes` describes the mood of a section in keywords, for music and films:
`{ "items": [ { "startSec": 1180.0, "endSec": 1260.0, "theme": "storm", "confidence": 0.8 } ] }`.
Recommended keywords: `storm`, `rain`, `underwater`, `fire`, `forest`, `space`, `city_night`, `desert`,
`snow`, `horror`, `romance`, `battle`, `party`, `religious`, `retro`. Others are allowed. Themes may overlap.

### 4.11 `ambilight`

```json
{ "zones": { "top": 8, "right": 4, "bottom": 8, "left": 4 }, "startSec": 0, "hopSec": 0.1, "frames": 2, "data": "…" }
```

`data` is base64 of `frames` times the colours of one picture edge, in the order of
[SPEC.md 10.2](SPEC.md#102-ambilight). In the topic `analysis` it is only sent for a window of at most
60 s, which moves along with the film ([SPEC.md 9.7](SPEC.md#97-analysis)).

### 4.12 `cues`

Marks that a person has set: `{ "items": [ { "sec": 61.0, "name": "Drop", "type": "hot", "color": "#ff0000" } ] }`.
`type`: `hot`, `memory`, `loop` (with `endSec`), `load`, `chapter`, `skip` (part that can be skipped, with `endSec`).

---

## 5. Which model delivers what

| Class | Speed | Typical parts |
| --- | --- | --- |
| **Live** | Real time, horizon 0 | No content document. An endpoint analysis made from the signal: the past, the present section with an open end, `grid`, `key`, `energy`. Also `live` features and `beatClock` ([SPEC.md 9](SPEC.md#9-prediction)) |
| **Fast** | Faster than real time, on every device | `grid`, `energy`, `loudness`, `mfp1` |
| **Standard** | About real time or faster | plus `key`, `sections`, `events`, `onsets` |
| **Deep** | Offline, graphics card | plus `stems`, `character`, `patterns`, `lyrics`, `spatial`, `themes`, `ambilight` |

A model that runs while the song is playing publishes what it has with `coverage`. The endpoint analysis is
sent again when something is added.

---

## 6. Database records

A record is a content document (1.2). Endpoint analyses are not stored in databases. Rules, so that databases can exchange records:

- It has at least one id that is not `x-…`, and an `mfp1` for songs.
- `content.links` connects it to the streaming platforms.
- It contains no data about persons: no file names, no paths, no play history, no `x-…` ids of an installation.
- `lyrics` are left out (4.9).
- Two records are merged only if the condition for transferring times in section 2 is met: matching
  `mfp1` or, if one of them has none, a shared id and durations that differ by less than 1 s. Records
  whose `mfp1` differ are never merged, even if they share another id.
- When merging, the ids and links are united and the parts combined as in 4.0. The times of the second record are first converted with `startSec`.

---

## 7. Relation to existing formats

| Format | Relation |
| --- | --- |
| QLC++ Music Data API `track.analysis`, `lightshow.json` in `.smpkg` | Same idea and similar structure. Differences: lower-case enum values, `BUILD` and `BREAKDOWN` are sections and not events, energy in dB, series with `startSec`, `coverage` for partial analyses. The conversion is defined in the QLC++ specification |
| Stem packages (`.smpkg`) | Remain the format for the audio of stems. A content document can be stored in the package as `analysis.mosaic.json` |
| rekordbox ANLZ, SongRequest `SongAnalysis` | Converted by the app, see its specification |
