# MOSAIC Protocol Specification

**M**edia **O**rchestration, **S**ynchronization and **A**pplication **I**ntegration **C**able

| | |
| --- | --- |
| Protocol version | `1.0` (draft) |
| Analysis data format | [ANALYSIS.md](ANALYSIS.md) |
| Machine-readable rules | [schema/mosaic.schema.json](schema/mosaic.schema.json) |
| License | MIT |

MOSAIC connects media applications in real time: players, DJ software, audio routers, lighting
control and video players. One connection carries information about the apps, control requests, a
prediction of what will be heard and seen, and any number of audio streams.

The words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in RFC 2119.

**Contents:**
[1 Concepts](#1-concepts) ·
[2 Transport](#2-transport) ·
[3 Session](#3-session) ·
[4 Security and rights](#4-security-and-rights) ·
[5 Time](#5-time) ·
[6 Describe](#6-describe-what-a-peer-offers) ·
[7 Requests](#7-requests-and-topics) ·
[8 Audio streams](#8-audio-streams) ·
[9 Prediction](#9-prediction) ·
[10 Video](#10-video-and-room-light) ·
[11 Standard topics](#11-standard-topics) ·
[12 Standard controls](#12-standard-controls) ·
[13 Reducing detail](#13-reducing-detail-on-slow-connections) ·
[14 Several sources](#14-several-sources-for-the-same-sound) ·
[15 Errors and limits](#15-errors-and-limits) ·
[16 Conformance](#16-conformance) ·
[17 Versioning](#17-versioning)

---

## 1. Concepts

| Term | Meaning |
| --- | --- |
| **Peer** | One running app that speaks MOSAIC. Identified by a UUID that is stable per installation. |
| **Connection** | A link between exactly two peers. The **host** listens, the **client** connects. After the handshake both sides have the same abilities. |
| **Endpoint** | A named audio or video source (`out`) or destination (`in`) of a peer, for example `music`, `deck1` or `main`. |
| **Channel** | One speaker signal of an audio endpoint, for example `FL`. |
| **Content** | *What* is played: a song, a film, a sound. Described by a list of content ids. |
| **Play** | *One playback* of a content. Every start gets a new UUID, the **play id**. The same song played twice, or on two decks, has two play ids. |
| **Timeline** | The prediction for one endpoint: which plays are heard when, at which position, and how they are mixed. |
| **Horizon** | How far into the future the timeline is known. 0 for an unknown live source, seconds for a DJ, a whole song or more for a player. |
| **Analysis** | The prediction of how one endpoint sounds or looks: beats, sections, events, energy. One endpoint is one stream, so it has exactly one analysis, whatever plays are in it. |
| **Topic** | A piece of information that can be read or subscribed to. |
| **Control** | Something another peer can change or trigger. |

A peer can have any number of connections and can be host and client at the same time. A typical setup:

```
SongRequest ──┐                       ┌── speakers
re-rekorbox ──┼──► AudioRouter ───────┤
CRAP+ player ─┘        │              └── recording
                       └──► QLC++ (prediction only, no audio needed)
```

No peer is special. Without a router, QLC++ connects to SongRequest directly and uses the same messages.

---

## 2. Transport

### 2.1 Overview

| | WebSocket (preferred) | Polling (fallback) |
| --- | --- | --- |
| URL | `ws://<host>:<port>/mosaic/v1/ws` | `http://<host>:<port>/mosaic/v1/poll` |
| Encrypted | `wss://` | `https://` |
| Messages | UTF-8 JSON text frames, one object per frame | Batches (2.4) |
| Audio | Binary frames | Same bytes inside batches |

- A host MUST offer both transports on the same port. A client MUST support both.
- A client tries WebSocket first. If it is not established within 5 s, it uses polling and tries
  WebSocket again every 60 s. An HTTP 401 or 403 answer is a refusal, not a transport problem: the
  client reports it and does not fall back. A web page cannot see this status. If the WebSocket and a
  request to `/info` both fail without a status, it tells the user that the app is either not running
  or has not allowed this website yet, and keeps trying as in 3.5.
- Everything above the transport is identical. A peer MUST NOT behave differently because of the
  transport, except for the reductions in section 13.
- WebSocket `permessage-deflate` MAY be used for text frames. Binary frames SHOULD be sent uncompressed.

### 2.2 Ports

| App | Default port | Suggested internet port (4.2) |
| --- | --- | --- |
| AudioRouter | 9750 | 9760 |
| SongRequest | 9751 | 9761 |
| re-rekorbox | 9752 | 9762 |
| QLC++ | 9753 | 9763 |
| Other apps | first free port in 9754–9759 | own port + 10 |

Ports MUST be configurable. If the configured port is in use, the app reports this and does not
silently pick another one.

### 2.3 Discovery

1. **Info request.** Every host MUST answer `GET /mosaic/v1/info` without authentication:

   ```json
   {
     "mosaic": "1.0",
     "peer": { "id": "b1d3a1de-52a8-4b0e-8f39-6f2c1f5e2b22", "app": "audiorouter", "name": "Studio PC" },
     "passwordRequired": true
   }
   ```

   It contains nothing else. For connections of scope `internet` (4.2) `peer.name` MUST be left out.
2. **Same computer.** Request `/mosaic/v1/info` on `127.0.0.1`, ports 9750–9759.
3. **LAN.** A host that is reachable from the LAN SHOULD announce the DNS-SD service `_mosaic._tcp`
   with the TXT keys `v=1`, `id`, `app`, `pw=0|1`. It MUST NOT announce itself when it only listens on loopback.
4. **Manual.** Every client MUST allow entering an address by hand. A web page can only offer the ports that its own security policy allows.

Finding a peer never connects to it automatically. The user chooses it once; the client then
reconnects by itself (3.5).

### 2.4 Polling

A polling client sends and receives **batches** with the content type `application/x-mosaic-batch`.
A batch is a sequence of entries, all integers little-endian:

| Bytes | Field |
| --- | --- |
| 1 | Kind: `0` = text (one JSON message), `1` = binary (one binary frame, section 8.3 or 2.5) |
| 4 | Length of the payload, `u32` |
| n | Payload |

| Request | Purpose |
| --- | --- |
| `POST /mosaic/v1/poll` | Open a session. The body is a batch with `hello`. The answer is `201` with the header `Mosaic-Session` and a batch with the reply (`challenge`, `welcome` or `error`). |
| `POST /mosaic/v1/poll/send` | Send a batch. Headers `Mosaic-Session` and `Mosaic-Seq`. Answer `204`. |
| `GET /mosaic/v1/poll/receive` | Fetch a batch. Headers `Mosaic-Session` and `Mosaic-Ack`. |
| `DELETE /mosaic/v1/poll` | Close the session. Header `Mosaic-Session`. Answer `204`. |

- **Session id.** 128 random bits or more, base64url. It is a secret: it only appears in the header, never in a URL or log.
- **Opening.** The opening request and its answer are not numbered and carry neither `Mosaic-Seq` nor
  `Mosaic-Ack`. If the host refuses the handshake, the answer is also `201`, with a batch that contains `error`.
- **Sending.** `Mosaic-Seq` starts at 1 and grows by 1 per batch. One `send` request at a time. The
  host processes each number once and answers `204` again if a batch is repeated.
- **Receiving.** Every non-empty answer to `receive` carries `Mosaic-Seq`, starting at 1. The client puts the last
  number it processed into `Mosaic-Ack` (`0` at the start). The host repeats a batch until it is
  acknowledged, then sends the next one. If nothing is waiting, the host holds the request for up to
  20 s and then answers `204`.
- **Timing.** The host sends a batch at the latest 50 ms after its first message became available. A
  sender closes a batch once it holds 256 KiB; the rest follows in the next batch.
- **End.** An unknown or expired session gets `410`. The host drops a session after 30 s
  without any request. When the host ends a session, it first delivers the waiting messages, including
  the final `error` or `bye`, and answers `410` only after that batch was acknowledged or 5 s have
  passed. Requests other than `receive` get `410` immediately.

### 2.5 Large messages

One long text message would block everything behind it. A text message above 64 KiB MUST therefore be
split into fragments of at most 64 KiB, so that audio, `ping` and `pong` can be sent in between. A
split message counts as sent when its last fragment is sent. A message that depends on it (7.3), or a
newer state of the same subscription, MUST NOT be sent earlier. A fragment is a binary frame:

| Offset | Type | Field |
| --- | --- | --- |
| 0 | u8 | Magic `0x4D` |
| 1 | u8 | Format version `1` |
| 2 | u8 | Kind `2` (fragment) |
| 3 | u8 | Reserved, `0` |
| 4 | u32 | Group id, chosen by the sender, unique among unfinished groups |
| 8 | u32 | Index, from 0 |
| 12 | u32 | Number of fragments in the group |
| 16 | bytes | Part of the UTF-8 text |

Fragments of one group are sent in order. The receiver joins the bytes and treats the result as one
text message. At most 8 groups may be unfinished at a time.

---

## 3. Session

### 3.1 Message envelope

Every text message is one JSON object with a `type`. Names are `camelCase`; enum values are `snake_case`.

| Field | Meaning |
| --- | --- |
| `type` | Message type, required |
| `id` | Request id, chosen by the sender and unique within the connection. The answer repeats it as `re`. |

- Unknown **fields** MUST be ignored.
- An unknown **type** with an `id` is answered with the error `unsupported`; without an `id` it is ignored.
- A field that is not known is left out. Senders MUST NOT send placeholder values such as `0`, `""`
  or `-1` for "unknown". `null` is only used where this document defines it.

### 3.2 Handshake

```
client                                host
  │ hello ──────────────────────────►  │
  │ ◄────────────── challenge          │   only if a password is set
  │ auth ───────────────────────────►  │   only after challenge
  │ ◄────────────── welcome            │
  │ ◄── grants, describe ──►           │   both directions
  │ ◄── basic topics ──►               │   both directions (7.4)
```

Before `welcome` the host MUST ignore everything except `hello`, `auth` and `bye`, and closes the
connection if the handshake takes longer than 10 s.

**`hello`** (client → host) identifies the sender:

```json
{
  "type": "hello",
  "protocol": "1.0",
  "peer": {
    "id": "3f0c8a52-7f0e-4c53-9d0b-0a6f7f0e1a11",
    "app": "songrequest",
    "name": "SongRequest on DJ laptop",
    "version": "7.3.2",
    "purposes": ["player", "requests", "soundboard"]
  },
  "nonce": "AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8=",
  "limits": { "maxMessageBytes": 4194304 }
}
```

| Field | Meaning |
| --- | --- |
| `protocol` | Highest protocol version the sender supports |
| `peer.id` | UUID, created once per installation and stored |
| `peer.app` | Short name of the software: `audiorouter`, `songrequest`, `rerekorbox`, `qlcplusplus`, `crapplus`, or another name |
| `peer.name` | Name shown to the user |
| `peer.purposes` | Any of `player`, `dj`, `router`, `lighting`, `video`, `requests`, `soundboard`, `analyzer`, `controller`, `display`, `recorder` |
| `nonce` | 32 random bytes, base64, new for every connection |
| `limits.maxMessageBytes` | Largest text message the sender accepts, at least 1 MiB (1048576) |

**`welcome`** (host → client) carries the same fields for the host, plus the scope the host assigned
(4.2). `proof` is present if a password was used (4.3).

```json
{
  "type": "welcome",
  "protocol": "1.0",
  "peer": {
    "id": "b1d3a1de-52a8-4b0e-8f39-6f2c1f5e2b22",
    "app": "audiorouter",
    "name": "Studio PC",
    "version": "0.1.0",
    "purposes": ["router", "soundboard", "recorder"]
  },
  "scope": "lan",
  "limits": { "maxMessageBytes": 4194304 },
  "proof": "JuR5bBYR2zJ3qOPPZiN07CM8ECd0PV6b9YJVasHFXss="
}
```

`welcome.protocol` is the version used on this connection (17).

### 3.3 Keep-alive and clock

Both sides send `ping` every 2 s, and five pings 100 ms apart directly after `welcome`. The answer
MUST be sent at once. A connection on which nothing arrived for 8 s is dead and is closed.

```json
{ "type": "ping", "t0": 81230000000 }
```

```json
{ "type": "pong", "t0": 81230000000, "t1": 5520001200, "t2": 5520001260 }
```

`t0` is the sending time on the asker's clock, `t1` the receiving time and `t2` the answering time on
the other clock (section 5).

### 3.4 End

`bye` announces a planned end: `{ "type": "bye", "reason": "shutdown" }`. Reasons: `shutdown`,
`disabled`, `user`, `duplicate`, `rights_changed`. When a connection ends, planned or not, each side
closes its streams, forgets the subscriptions, releases held controls (7.6) and treats the other
peer's endpoints as gone. A receiver that controls light or displays MAY keep using the last `plays`,
`timeline`, `analysis` and `roomLight` for up to 5 s, so that a short interruption or a page change is not visible.

### 3.5 Reconnecting and duplicates

- A client reconnects after 0.5 s, doubling up to 10 s, for as long as the connection is enabled.
  Nothing from the old connection remains valid. Both sides start again with the handshake.
- **Same initiator:** if a peer connects again while its old connection still seems open, the new one
  replaces the old one, which is closed with `bye`, reason `duplicate`.
- **After `duplicate`** a client MUST NOT reconnect by itself, only after an action of the user (for
  example starting playback in this browser tab) or a restart. Otherwise two tabs or two copied
  installations with the same id would push each other out forever.
- **Both connected to each other:** the connection opened by the peer with the smaller `peer.id`
  (compared as lower-case text) stays. The other one is closed with `bye`, reason `duplicate`. Its
  client connects again only if the remaining connection has ended.
- A peer with the same `peer.id` as the receiving peer itself (a copied installation) is refused with `duplicate_peer`.

`peer.id` is only a claim. With a password, these rules apply only after the password was verified.
Without a password, a new connection may replace an existing one only if both have the same scope and
the same remote address. Otherwise the existing one stays and the new one is refused with `busy`. If
the old connection is really dead, it ends after 8 s (3.3) and the next attempt succeeds.

---

## 4. Security and rights

### 4.1 Listening

A host listens on `127.0.0.1` by default. LAN access and internet access are two separate settings,
both off by default. MOSAIC as a whole is also a setting that the user turns on.

### 4.2 Scopes

The host assigns each connection a scope:

| Scope | When |
| --- | --- |
| `local` | The client's address is loopback |
| `lan` | The client's address is private or link-local (RFC 1918, `169.254/16`, `fc00::/7`, `fe80::/10`) |
| `internet` | Everything else |

- Behind a reverse proxy or tunnel every client seems to be local. Therefore a request with a
  `Forwarded` or `X-Forwarded-*` header is always `internet`, and hosts MUST offer a **separate
  internet port**, off by default, on which every connection has the scope `internet`. Proxies and
  tunnels are pointed at this port.
- A connection whose scope is not enabled in the settings (4.1) MUST be refused with HTTP `403` on all
  paths, including `/info`. The scope of each connection counts, not only the address on which the host listens.
- For scope `internet` the connection MUST be encrypted (`wss`/`https`), either by the host or by a
  proxy in front of it. An unencrypted connection that comes directly from a public address MUST be
  refused with `403` on every port. The internet port accepts unencrypted connections only from loopback
  or private addresses, that is, from the proxy. A client MUST refuse to connect unencrypted to a public address.
- In scope `lan` encryption is optional. Without it, others in the network can read the traffic, even with a password.

### 4.3 Password

**Every app MUST support a password, both as host (set one) and as client (enter one). Using it is
the user's choice.** Without a password a host accepts connections according to scope and rights only.
An app SHOULD warn when internet access is on and no password is set.

The password itself is never sent. If one is set, the host answers `hello` with:

```json
{
  "type": "challenge",
  "peer": { "id": "b1d3a1de-52a8-4b0e-8f39-6f2c1f5e2b22" },
  "nonce": "ICEiIyQlJicoKSorLC0uLzAxMjM0NTY3ODk6Ozw9Pj8=",
  "salt": "AAECAwQFBgcICQoLDA0ODw==",
  "iterations": 200000
}
```

The client answers with `auth`:

```json
{ "type": "auth", "proof": "+ioVTPf+4JbkinY8oL0R70xtlpfWCF62qrXgemKuXRI=" }
```

```
key     = PBKDF2-HMAC-SHA256(password as UTF-8 in NFC, base64decode(salt), iterations, 32 bytes)
message = "mosaic-v1" LF role LF client nonce LF host nonce LF client peer.id LF host peer.id
proof   = base64( HMAC-SHA256(key, message) )
```

- `role` is `client` in `auth` and `server` in `welcome`. `LF` is one byte `0x0A`. Nonces are used as
  the base64 text that was sent; peer ids are lower-case.
- The host verifies `auth.proof` and answers with its own proof in `welcome`. The client MUST verify
  it and MUST close the connection if it is wrong. So both sides know that the other one has the password.
- A client that has a password stored for a host MUST NOT continue if the host sends no `challenge`. It informs the user instead.
- `salt` is at least 16 random bytes, created when the password is set. `iterations` is 200000 by
  default; a client MUST refuse values outside 100000–1000000. The key can be stored instead of the password.
- Proofs MUST be compared in constant time. Wrong proofs are counted per scope and
  address. After 5 within a minute the host refuses new connections from this address in this scope for
  60 s. Existing connections are not affected, and scope `local` is never blocked, because all apps on
  the computer share one address. Behind a proxy the last entry of `X-Forwarded-For` is the address.
- Error for a wrong proof: `auth_failed`, then the connection is closed. The client MUST NOT try again
  by itself until the user has changed the password or asks for a new attempt.

Test vector: password `correct horse`, salt, iterations, nonces and peer ids as in the examples above
give the key `5201b39cf5575440e5063f6e00d88ad09423ed67a885b6161f1693c88b4fd429` and exactly the two
proofs shown.

### 4.4 Web pages

Any website can try to open a WebSocket to a local port. Therefore:

- If a request carries an `Origin` header, the host MUST check it against a list of allowed origins.
  The list is empty by default. The user adds an origin, or confirms it when it is first refused.
- An origin that is not allowed gets HTTP `403` before the WebSocket upgrade and on all HTTP paths, including `/info`.
- The origin `null` MUST always be refused and cannot be added, because any website can produce it.
- Refused origins are shown in the settings or as a notice that does not interrupt the app, at most
  once per origin. They are never allowed without an action by the user.
- For allowed origins the host answers `OPTIONS` on all `/mosaic/v1/` paths with `204`, without needing
  a session, and sends these headers:

  | Answer | Headers |
  | --- | --- |
  | All, also errors | `Access-Control-Allow-Origin` with exactly this origin, `Vary: Origin` |
  | `OPTIONS` | `Access-Control-Allow-Methods: GET, POST, DELETE`; `Access-Control-Allow-Headers: Content-Type, Mosaic-Session, Mosaic-Seq, Mosaic-Ack`; `Access-Control-Allow-Private-Network: true` if requested |
  | All except `OPTIONS` | `Access-Control-Expose-Headers: Mosaic-Session, Mosaic-Seq` |

  Polling answers always carry `Cache-Control: no-store`.

### 4.5 Rights

Each side decides what the **other** side may do with it. There are four rights:

| Right | Allows |
| --- | --- |
| `read` | Read and subscribe to topics, including the prediction |
| `audio` | Open audio streams in both directions |
| `control` | Use normal controls |
| `critical` | Use controls that can disturb a running show or destroy data, for example DJ faders, strobe, routing changes, deleting |

Defaults:

| Scope | `read` | `audio` | `control` | `critical` |
| --- | --- | --- | --- | --- |
| `local` | yes | yes | yes | no |
| `lan` | yes | yes | no | no |
| `internet` | yes | no | no | no |

- The user MUST be able to change the rights **per scope** and **per peer**. For `internet` the user
  MUST also be able to hide single endpoints, topics and controls.
- `peer.id` is only a claim. A rule for one peer that grants *more* than its scope MUST only be
  applied if the connection is `local` or the password was verified. Rules that grant less always apply.
- A client applies the same table to the host it connected to, based on the host's address.
- Topics, controls and endpoints can be marked `private` (personal data, for example request messages, titles of
  watched films, a microphone). They are offered in scope `local` only, unless the user allows more.
- A single play is marked with `"private": true` in `plays` (9.1). Peers that may not see private data
  still get this play and its timeline, but `content` is reduced to `kind` and `durationSec` in
  `plays` and `queue` (`rating`, `slot` and `via` stay), `nowPlaying` has no title and no artists, and requests for its `artwork`
  are answered with `not_allowed`. The `analysis` of an endpoint (9.7) is built for these peers without the data of private
  plays, so it can be empty. A forwarding peer MUST keep the mark and apply the same rule. If it cannot
  separate the private part of an analysis it received, it leaves that analysis out.
- Never sent, whatever the rights are: passwords, tokens, API keys, session ids, and absolute file paths.

After `welcome`, and whenever they change, each side tells the other its rights:

```json
{ "type": "grants", "rights": ["read", "audio"] }
```

A withdrawn right takes effect at once. The side that withdraws it ends the subscriptions and basic
topics, closes the streams with `stream.close` and releases the held controls that depended on it.
Then it sends the new `describe`.

---

## 5. Time

### 5.1 Clock

Every time field called `t`, `end` or `t0`–`t2` is an integer number of **microseconds** on the
**sender's** monotonic clock. The zero point is arbitrary. It MUST NOT jump, so wall-clock time is not
suitable. The value must stay below 2^53.

The receiver converts to its own clock. From each `ping`/`pong`, with `t3` as the arrival time of the `pong`:

```
rtt    = (t3 - t0) - (t2 - t1)
offset = ((t1 - t0) + (t2 - t3)) / 2          other clock = own clock + offset
```

Use the offset of the sample with the smallest `rtt` among the last 16. Follow changes smoothly (at
most 1 ms per second) unless the error is above 20 ms. In a LAN this is normally accurate to about a millisecond.

A peer that forwards times from another peer MUST convert them to its own clock first.

### 5.2 What a time means

`t` is always the **presentation time**: the moment at which the sound is *heard* or the picture is
*seen* at the output of the sender, including its known output latency. A sender that cannot measure
its latency estimates it from its buffers. A sender without its own output (a muted player feeding a
router) uses the moment at which it hands over the audio.

So a receiver never has to know the latency of another app. When audio passes a router, the router
publishes new times for its own outputs, which contain its own delay (14).

### 5.3 Content time

Positions inside a song or film are **seconds from its start** as floating-point numbers, independent
of the playback speed. The field names end in `Sec`. Zero is the first decoded sample of the file that is playing.

### 5.4 Relative time

The analysis of an endpoint (9.7) describes a stream, not a song. Its times are **seconds relative to the `t`
of the same message**, as floating-point numbers: 0 is what is heard at `t`, positive values are the
future, negative values the past. They are real seconds, so the playback speed is already included.

```
clock time = t + sec * 1000000
```

In the topic `analysis` and in its parameters, the field names that end in `Sec` or are called `sec` always have this meaning.

---

## 6. Describe: what a peer offers

After `grants` each side sends `describe`, and again completely whenever something in it changes. It
contains only what the other side may use.

```json
{
  "type": "describe",
  "revision": 4,
  "endpoints": [
    {
      "id": "music",
      "name": "Music",
      "media": "audio",
      "direction": "out",
      "role": "music",
      "layout": "2.0.0",
      "channels": [ { "index": 0, "position": "FL" }, { "index": 1, "position": "FR" } ],
      "sampleRate": 48000,
      "codecs": ["pcm_f32le", "pcm_s16le"],
      "audible": true,
      "offers": ["audio", "timeline", "analysis", "live"]
    }
  ],
  "topics": [
    { "name": "nowPlaying", "access": ["get", "subscribe"], "basic": true },
    { "name": "songRequests", "access": ["get", "subscribe"], "private": true },
    { "name": "artwork", "access": ["get"], "params": { "type": "object", "required": ["play"], "properties": { "play": { "type": "string" } } } }
  ],
  "controls": [
    { "name": "transport.playing", "kind": "value", "value": { "type": "boolean" }, "right": "control" },
    { "name": "transport.next", "kind": "action", "right": "control" }
  ]
}
```

### 6.1 Endpoints

| Field | Meaning |
| --- | --- |
| `id` | Text, unique within the peer and stable across restarts. `[A-Za-z0-9_.-]`, at most 64 characters |
| `name` | Shown to the user |
| `media` | `audio` or `video` |
| `direction` | `out`: the peer sends it. `in`: the peer accepts it |
| `role` | `master`, `music`, `deck`, `stem`, `soundboard`, `voice`, `microphone`, `cue`, `system`, `game`, `recording`, `main` (video), `other` |
| `layout`, `channels` | See 6.2. Audio only |
| `sampleRate` | Native sample rate in Hz. Audio only |
| `codecs` | Supported codecs (8.2). Audio only. Left out if the endpoint offers no audio |
| `audible` | `true` if this peer itself plays or shows this signal to the people in the room, not only through another peer. Also `true` if the sound comes from a device that is no peer itself, for example a DJ console whose state this peer reports. `cue` endpoints are never audible in this sense |
| `private` | See 4.5 |
| `partOf` | Id of the endpoint this one is mixed into, for example `deck1` is part of `master` |
| `offers` | `audio` (streams), `timeline`, `analysis`, `live`, `ambilight`, `roomLight`. All except `audio` are topics with this endpoint as parameter. An endpoint without `audio` still describes a sound that only its owner can play |

If an endpoint disappears or its `channels` change, its owner first closes the open streams of this
endpoint with `stream.close` and then sends the new `describe`. The other side opens them again if it
needs them. Subscriptions to a removed endpoint end without a message. An internal restart that leaves
the endpoint unchanged does not close the stream; it only causes a gap.

### 6.2 Channels

`layout` has the form `a.b.c`: ear-level speakers, subwoofers, height speakers. Examples: `1.0.0`
mono, `2.0.0` stereo, `5.1.0`, `7.1.4`. An endpoint has 1 to 64 channels. A peer accepts at least
stereo and MAY limit the rest; AudioRouter supports up to 15 (`9.2.4`).

`position` is one of:

```
M FL FR FC LFE SL SR FLC FRC RC RL RR TC TFL TFC TFR TRL TRC TRR RLC RRC FLW FRW
LFE2 FLH FCH FRH TFLC TFRC TSL TSR LLFE RLFE BC BLC BRC AUX0 … AUX63 UNK
```

The order of `channels` is the order in the audio packets.

### 6.3 Topics and controls

| Field | Meaning |
| --- | --- |
| `name` | Standard name (11, 12) or `x-<app>.<name>` for own ones |
| `access` | Topics: `get`, `subscribe` |
| `basic` | Topics: sent without being asked (7.4) |
| `params` | JSON Schema for the parameters, if there are any |
| `kind` | Controls: `value`, `momentary` or `action` (7.5, 7.6) |
| `value` | Controls: JSON Schema of the value. Keywords used: `type`, `minimum`, `maximum`, `multipleOf`, `enum`, `properties`, `required`, `items`, `description`. `type` may be a list: a control that can also be automatic has `["number", "null"]`, and `null` in `set` and `controls` means automatic, unless the control defines another meaning (12) |
| `unit` | Controls: `dB`, `Hz`, `ms`, `sec`, `percent`, `bpm`, `semitones`, `gain` (linear, 1 = unchanged) |
| `targets` | Controls: list of `{ "id", "name" }` if the control exists several times, for example per deck |
| `right` | Controls: `control` (default) or `critical` |
| `private` | See 4.5 |

A receiver can build a generic user interface from this without knowing the app.

---

## 7. Requests and topics

Both sides can send every request.

| Request | Fields | Right |
| --- | --- | --- |
| `get` | `topic`, `params` | `read` |
| `subscribe` | `topic`, `params`, `maxRateHz` | `read` |
| `unsubscribe` | `topic`, `params` | – |
| `set` | `control`, `value` | as described |
| `hold` | `control`, `value`, `leaseMs` | as described |
| `call` | `control`, `params` | as described |
| `stream.open`, `stream.close` | section 8 | `audio` |

### 7.1 Answers

Every request with an `id` gets exactly one answer, `result` or `error`, within 10 s. If the work takes
longer, the answer is `result` with `"pending": true`, and the outcome appears in a topic.

```json
{ "type": "result", "re": "r12", "data": { "playing": true } }
```

```json
{ "type": "error", "re": "r12", "code": "not_allowed", "message": "Control 'deck.fader' needs the right 'critical'" }
```

`message` is for people and is not parsed. The codes are in section 15.

### 7.2 Get and subscribe

```json
{ "type": "subscribe", "id": "s1", "topic": "timeline", "params": { "endpoint": "music" }, "maxRateHz": 30 }
```

After the `result` the current state follows at once, then every change:

```json
{ "type": "data", "topic": "queue", "revision": 18, "data": { "entries": [] } }
```

- `data` always contains the **complete** state of the topic, not a difference. A lost or skipped
  message therefore does no harm. `revision` grows with every change.
- `params` is repeated in `data` if the subscription had any. The combination of `topic` and `params`
  identifies a subscription; subscribing again replaces the old one.
- `maxRateHz` limits the rate. The sender skips intermediate states but always delivers the last one.
- Two topics are streams of events instead of states: `live` and `ambilight`. There, old values are dropped when the connection is slow.

### 7.3 Order

Messages arrive in the order in which they were sent. A sender MUST send `plays` before a `timeline`
that uses a new play id, a changed `timeline` before the `analysis` that belongs to it, and `describe` before data of a new endpoint.

### 7.4 Basic information

Topics marked `basic` are sent automatically after `describe`, without `subscribe`, and on every
change. These are the small topics everybody needs: `nowPlaying`, `routing` (if the peer has one) and
`controls`. `nowPlaying` is only offered by peers with an `out` endpoint, `quality` only by peers that send audio,
`live` or `ambilight`. A receiver can `unsubscribe`. The progress of the position alone is not a change of `nowPlaying`.

### 7.5 Controls with a value, and actions

```json
{ "type": "set", "id": "r13", "control": "deck.fader@deck1", "value": 0.8 }
```

```json
{ "type": "call", "id": "r14", "control": "queue.add", "params": { "content": { "ids": ["youtube:dQw4w9WgXcQ"] }, "at": "next" } }
```

- If a control has `targets`, the target follows after `@`.
- `set` always gives the **wanted state**, never "toggle". Sending it twice has the same effect as once.
- `set` without `id` gets no `result` (an `error` without `re` is possible). This is meant for moving faders.
- `call` MUST have an `id`. If the same `id` arrives again, the receiver repeats its answer and does not act twice.
- Actions that address a position in a list carry `ifRevision`, the `revision` of the topic the
  sender saw. If the list has changed since, the answer is `conflict`.
- The current values of all value controls, and the state of the momentary controls (`true` while held), are in the topic `controls`:
  `{ "values": { "transport.volume": 0.7, "deck.fader@deck1": 0.8 } }`. Exception: `transport.positionSec`
  and `deck.positionSec` are not contained; the position is in `timeline` and `nowPlaying`. While a
  control is moving, `controls` is sent at most 30 times per second, and the last value is always delivered.

### 7.6 Momentary controls

Strobe, push-to-talk and similar controls must not stay on when a connection breaks. They are held
with a lease:

```json
{ "type": "hold", "id": "r15", "control": "lighting.strobe", "value": true, "leaseMs": 500 }
```

The sender repeats `hold` before `leaseMs` (100–5000) is over. The control is released when the lease
ends, when `hold` arrives with `value` `false`, and when the connection ends. The receiver MAY release it
earlier (safety limits). Further `hold` messages are then answered with `not_available` until the sender
has released the control and a pause chosen by the receiver is over.

---

## 8. Audio streams

### 8.1 Opening

An audio stream leads from an `out` endpoint of one peer to the other peer. Either side can open it.

**The receiver asks for audio** (`direction` `receive`):

```json
{
  "type": "stream.open",
  "id": "r20",
  "direction": "receive",
  "endpoint": "music",
  "codecs": ["pcm_f32le", "pcm_s16le"],
  "sampleRate": 48000,
  "packetFrames": 480,
  "channels": [0, 1]
}
```

**The sender pushes audio** into an `in` endpoint (`direction` `send`). `endpoint` is then the
receiver's `in` endpoint, `source` the sender's own `out` endpoint, and `stream` is chosen by the sender:

```json
{
  "type": "stream.open",
  "id": "r21",
  "direction": "send",
  "endpoint": "mosaic_in",
  "source": "music",
  "stream": 7,
  "codecs": ["pcm_f32le"],
  "sampleRate": 48000,
  "packetFrames": 480,
  "channels": [0, 1]
}
```

The answer contains the final values:

```json
{
  "type": "result",
  "re": "r20",
  "data": { "stream": 1, "codecs": ["pcm_f32le", "pcm_s16le"], "sampleRate": 48000, "packetFrames": 480, "channels": [0, 1] }
}
```

- `stream` is a `u32` chosen by the side that sends the audio, unique among its open streams on this connection.
- `channels` lists channel indices of the source endpoint. Their order is the order in the packets.
- With `send` the receiver assigns the channels by `position`, using the `describe` of the `source`
  endpoint, which MUST have been described before. `M` goes to `FL` and `FR`; into a mono endpoint all
  channels are mixed. Channels with `UNK` or `AUX`, or without a matching position, are assigned by
  index if that channel is still free. Otherwise the receiver decides whether to mix or drop them.
- `codecs` in the answer is what both sides support. The sender MAY switch between them at any packet; each packet names its codec.
- The stream ends with `{ "type": "stream.close", "id": "r22", "stream": 1, "direction": "receive" }`,
  sent by either side. `direction` has the meaning it has for the side that sends the message.
- If the source endpoint also offers a `timeline`, a receiver that plays, processes or forwards the audio MUST subscribe to it (because of `outputGain`, 9.2).

### 8.2 Formats

**Base format.** Every peer that sends or accepts audio MUST support: codec `pcm_f32le`, 48000 Hz,
480 frames per packet (10 ms), one block per channel. This is exactly the internal format of
AudioRouter, so audio can pass through without conversion.

| Code | Codec | Payload | Support |
| --- | --- | --- | --- |
| 0 | `pcm_f32le` | 32-bit float, full scale ±1.0, may exceed it | MUST |
| 1 | `pcm_s16le` | 16-bit integer, dithered | SHOULD |
| 2 | `pcm_s24le` | 24-bit integer, 3 bytes per sample | MAY |
| 3 | `opus` | See below | SHOULD, important for slow and internet connections |

- **PCM is planar:** all samples of the first channel, then all samples of the second channel, and so on.
- Other sample rates (44100, 96000, …) MAY be agreed on. The **sender** converts; a peer whose device
  runs at 44100 Hz still has to offer 48000 Hz.
- `packetFrames`: 120 to 4800 for PCM, but only so many that a packet stays below 1 MiB (15). The answer to `stream.open` reduces the value if necessary. For Opus 480, 960 or 1920 (at 48000 Hz).
- **Opus:** the channels are coded as separate mono or stereo Opus streams. The answer to
  `stream.open` then contains `opusGroups`, for example `[[0,1],[2],[3],[4,5]]` for 5.1. The numbers
  are positions in `channels`. The payload holds one entry per group: length as `u16`, then the Opus packet.

### 8.3 Audio packet

One packet is one binary frame. Integers are little-endian.

| Offset | Type | Field |
| --- | --- | --- |
| 0 | u8 | Magic `0x4D` (`M`) |
| 1 | u8 | Format version `1` |
| 2 | u8 | Kind `1` (audio) |
| 3 | u8 | Codec (8.2) |
| 4 | u32 | Stream |
| 8 | u32 | Packet number, starts at 0, wraps around |
| 12 | u16 | Frames in this packet |
| 14 | u8 | Number of channels |
| 15 | u8 | Flags |
| 16 | u64 | Position: number of the first frame, counted since the stream was opened |
| 24 | u64 | `t`: presentation time of the first frame (section 5) |
| 32 | bytes | Payload |

| Flag | Meaning |
| --- | --- |
| `0x01` | **Gap:** audio before this packet is missing. `Position` tells how much |
| `0x02` | **Silence:** all samples are zero, there is no payload |
| `0x04` | **Idle:** no more packets until playback continues. No payload, `Frames` is 0 |

- `Position` counts every frame of the stream's time, also dropped ones. It stands still while idle.
- Without a packet the receiver plays silence. `Idle` tells it that this is intended. The first packet after `Idle` has the gap flag.
- The receiver ignores packets with a wrong magic, an unknown version, stream or codec, or a wrong payload length.

### 8.4 Buffering and drift

- The receiver chooses its buffer. Recommended: 30–60 ms on the same computer, 60–150 ms in a LAN,
  500 ms or more over the internet, 1000 ms or more with polling over the internet.
- The sound cards of two computers never run at exactly the same speed. The receiver keeps its buffer
  level constant by resampling very slightly (up to 0.2 %). It MUST NOT let the buffer grow without limit.
- Streams of the same sender that a receiver mixes together MUST stay aligned: packets with the same `t`
  are played at the same time, with one common buffer level and one common resampling factor. The sender
  gives the parts of the same audio block exactly the same `t` in all streams.
- Once per second the receiver reports the state so that the sender can react (13):

  ```json
  { "type": "stream.status", "stream": 1, "bufferMs": 48, "targetMs": 50, "lostPackets": 0, "underruns": 0 }
  ```

  `lostPackets` and `underruns` count only what happened since the previous `stream.status` of this
  stream. Missing audio while the stream is idle or paused by the sender is not an underrun.
- A sender MUST NOT queue more than 200 ms of audio for a WebSocket connection, or 1000 ms with polling
  (including the batch that is not yet acknowledged). Audio that the app has rendered in advance but not yet released for sending does not count. It drops the oldest packets and sets the gap flag.
- Audio callbacks never wait for the network. They hand their samples to a queue.

### 8.5 Avoiding double sound

If a player sends its music to a router on the same computer and also plays it itself, it is heard
twice. A peer that plays an `out` endpoint with the offer `audio` on its own device MUST offer the control
`endpoint.localOutput@<endpoint>` (boolean), except for endpoints with the role `cue`. For a stream of an
endpoint with `partOf`, the control of the endpoint named there is used. The router or the user turns it off. While it is off, the
endpoint is described with `audible: false`. Switching changes the meaning of `t` (5.2) by the output latency,
so the timeline is sent again at once, and the stream continues with the new times.

If a peer has turned the output off and its last stream of this endpoint ends, for whatever reason
(`stream.close`, `bye` or a broken connection), the owner turns its own output on again after 2 s,
unless the user has disabled this. Streams of endpoints that are `partOf` this endpoint
count as well; streams to other peers do not matter. If the user of the app has
turned the output off, it stays off.

---

## 9. Prediction

The prediction of an endpoint has two parts:

- **What is played, when and how** is the `timeline`: the plays, their positions and their mix. It is small and is sent again on every change.
- **How the result sounds** (beats, energy, sections, …) is the [analysis](#97-analysis). An endpoint is one
  audio stream, so there is **exactly one analysis per endpoint**, with times relative to now. It is not
  bound to a play: it can exist although the play is unknown, and there is still only one when several plays are mixed.

A receiver that only wants to know what will be heard reads the analysis and needs neither the plays
nor the mix: a drop at `sec` 1.0 is heard 1 s after `t`. The timeline tells which songs these are.

### 9.1 Plays

The topic `plays` describes everything that the timelines of this peer mention:

```json
{
  "type": "data",
  "topic": "plays",
  "revision": 7,
  "data": {
    "plays": [
      {
        "play": "0d9e7a52-3b57-4c0e-a1bb-1f6f6f3c2a10",
        "content": {
          "kind": "song",
          "ids": ["youtube:dQw4w9WgXcQ", "isrc:GBARL9300135"],
          "title": "Never Gonna Give You Up",
          "artists": ["Rick Astley"],
          "durationSec": 213.09
        }
      }
    ]
  }
}
```

| Field | Meaning |
| --- | --- |
| `play` | Play id: a new UUID for every playback. It stays the same during pause, seek, loop and crossfade, and when another peer forwards the sound. Repeating a song from the start is a new playback. When a DJ starts a track again from the cue point, the DJ app decides |
| `content` | Description, see [ANALYSIS.md, section 2](ANALYSIS.md#2-content). `kind` is `song`, `movie`, `episode`, `clip`, `ad`, `sound`, `speech`, `live` or `unknown`. The ids MAY be empty |
| `private` | `true` if the content is personal, for example a watched film. See 4.5 |
| `rating` | Age rating in years, for films |
| `slot` | Where it plays in the app, for example `deck1`. Stays the same for the same player |

- **A change of the song is a change of the play ids in the timeline.** Receivers do not compare titles.
- If a song is recognised later, `content` is updated. The play id stays.
- An unknown live source (microphone, line input) also gets a play id. It is `live` or `speech` and lasts for as long as the source is connected.
- A play can be removed from `plays` 5 s after the last timeline that mentions it.

### 9.2 Timeline

Topic `timeline`, parameter `endpoint`. Example: a crossfade from one song to the next.

```json
{
  "type": "data",
  "topic": "timeline",
  "params": { "endpoint": "music" },
  "revision": 311,
  "data": {
    "t": 81230000000,
    "state": "playing",
    "horizonMs": 185000,
    "plays": [
      {
        "play": "0d9e7a52-3b57-4c0e-a1bb-1f6f6f3c2a10",
        "segments": [
          { "t": 81230000000, "end": 81242000000, "positionSec": 201.09, "rate": 1.0, "certainty": "planned" }
        ],
        "mix": { "gain": { "points": [[81238000000, 1.0], [81242000000, 0.0]], "curve": "equal_power" } }
      },
      {
        "play": "7b1f5c1e-91c2-4a53-8a43-52b7b1a0c9d4",
        "segments": [
          { "t": 81238000000, "end": 81415000000, "positionSec": 0.0, "rate": 1.0, "certainty": "planned" }
        ],
        "mix": { "gain": { "points": [[81238000000, 0.0], [81242000000, 1.0]], "curve": "equal_power" } }
      }
    ]
  }
}
```

| Field | Meaning |
| --- | --- |
| `t` | Time at which this state was valid |
| `state` | `playing`, `paused`, `stopped`, `buffering` |
| `horizonMs` | **The timeline is complete for this many milliseconds after `t`**, including positions and mix. 0 = nothing is known about the future, also when `stopped`. Receivers may treat everything inside the horizon as certain, except `suggested` |
| `plays` | All plays that are heard now or within the horizon. Later, less certain ones MAY follow |
| `channels` | Differences per channel (9.4) |
| `outputGain` | Gain applied after the point where the audio stream is taken, for example ducking. An automation (9.3). Default 1. A receiver that plays or forwards the stream MUST apply this gain itself, because it is not contained in the samples, and includes it in the `mix.gain` of its own timeline. Switching off the own output (8.5) is not part of `outputGain` |
| `beatClock` | Beat of the whole endpoint (9.5) |

**The end of the horizon means "unknown", not "end of the song".** Receivers MUST NOT read anything
into missing information after it.

- If the music really stops, the `end` of the last segment is **less than** `t + horizonMs` and nothing
  follows. A sender that knows this sets the horizon at least 1 s beyond the end.
- If the last segment ends exactly at the horizon or later, it is unknown what follows.
- A segment MUST NOT be cut at the horizon. `end` is the expected real end, or `null`. Everything after
  the horizon counts as `likely` at most, even inside a segment marked `planned`.

**Segments.** A segment maps clock time to content time:

```
p(x) = positionSec + rate * (x - t) / 1000000        for t <= x < end
```

Without a loop, the position is `p`. With `loopSec` = `[a, b]` it is

```
rate > 0 and p >= b:   a + ((p - a) mod (b - a))
rate < 0 and p <  a:   b - ((b - p) mod (b - a))
otherwise:             p
```

So a segment can start before the loop and play into it.

| Field | Meaning |
| --- | --- |
| `t`, `end` | Start and end. `end` is `null` if the end is not known |
| `positionSec` | Content position at `t` |
| `rate` | Content seconds per second: 1 normal, 1.02 pitched up, 0 paused, negative backwards |
| `loopSec` | `[start, end]` in content seconds, `start < end`: the position stays in this range while the segment lasts, in both directions (see formula) |
| `certainty` | `planned`: happens unless somebody intervenes. `likely`: expected, for example the songs of a queue after the next one. `suggested`: may well not happen, for example an automatic recommendation that can be cancelled |
| `accuracyMs` | Error of the position, if above 20 ms. Example: a position estimated from a DJ console |

A play can have several segments: a planned jump, a loop and what comes after it, or a pause.

While `paused` or `buffering`, the play stays in the list with one segment with `rate` 0, `end` `null` and
the current `positionSec`. `horizonMs` is 0, because nobody knows when it continues. Only `stopped` has an empty list.

**Typical horizons:**

| Situation | `horizonMs` |
| --- | --- |
| Microphone, line input, unknown app | 0 |
| DJ | until the next point where a manual change is likely; 0 while scratching. A few seconds in normal mixing |
| Unmixed playback | until the end of the song or of the known queue; 1 s more if playback stops there for certain |
| Film | as for unmixed playback |

A DJ app that has loaded the complete song still sends its remaining segment (`certainty` `likely`) after the horizon. The receiver gets the long view and knows that it is not certain.

**When to send.** At once on every change: play, pause, seek, load, rate, loop, queue, mix. During
continuous movements (scratching, moving a fader) at most 60 times per second. Without a change,
again when half of the horizon has passed, but not more often than every 500 ms, and at the latest every 2 s while playing. Also when the real
position differs by more than 5 ms from the announced one.

### 9.3 Mix

`mix` tells how a play is contained in the endpoint. **If `mix` is missing, it is unknown.** If a
play is alone and unchanged, the sender says so with `{ "gain": 1.0 }`.

If several plays have no `mix`, their relation is unknown: a receiver that needs one leading play keeps the present one, otherwise it takes the first in the list.

If `mix` is present, missing fields mean *unchanged*, as an exception to 3.1: gain 1 (also for frequency
ranges and stems that are not listed), no filter, no effects, `keyShift` 0. Fields that the sender cannot observe are named in `unknown`.

```json
{
  "gain": 0.8,
  "levelGain": 0.71,
  "bands": [
    { "toHz": 300, "gain": 0.0 },
    { "fromHz": 300, "toHz": 4000, "gain": 1.0 },
    { "fromHz": 4000, "gain": 0.7 }
  ],
  "highpassHz": 180,
  "stems": { "vocals": 0.0, "drums": 1.0, "bass": 1.0, "other": 1.0 },
  "effects": [ { "type": "echo", "amount": 0.4, "beats": 0.75 } ],
  "keyShift": 0,
  "keyLock": true
}
```

| Field | Meaning |
| --- | --- |
| `gain` | How loud the play is in this endpoint, linear, 1 = normal. Product of all faders. **Does not include** corrections that only make songs equally loud |
| `levelGain` | These corrections (trim, auto gain, normalisation), linear |
| `bands` | Gain per frequency range: `fromHz` (default 0), `toHz` (default: no limit), linear. Describes every equaliser |
| `highpassHz`, `lowpassHz` | Active filter |
| `stems` | Gain per instrument group: `vocals`, `drums`, `bass`, `other`, `instrumental`. A karaoke version is `vocals: 0` |
| `effects` | Active effects: `type`, `amount` 0..1, `beats` (length if synchronised to the beat). Types: `echo`, `delay`, `reverb`, `filter`, `flanger`, `phaser`, `roll`, `gate`, `pitch`, `brake`, `spinback`, `scratch`, `noise`, `crush`, `other` |
| `keyShift` | Semitones |
| `keyLock` | `true` if the pitch stays the same when the rate changes |
| `unknown` | Names of the fields of `mix` that the sender does not know, for example `["bands", "effects"]` |

**Automation.** `gain`, `levelGain`, `outputGain`, each `bands[].gain`, each value in `stems`,
`highpassHz` and `lowpassHz` can be a number or a curve over time:

```json
{ "points": [[81238000000, 1.0], [81242000000, 0.0]], "curve": "equal_power" }
```

Before the first point the first value applies, after the last point the last value. `curve` is
`linear` (default), `equal_power` (`sin`/`cos` between the two values) or `step` (jump at the point).

For two values `a` and `b` and progress `p` from 0 to 1, `equal_power` is `a + (b-a) * sin(p*π/2)` if
`b > a`, otherwise `b + (a-b) * cos(p*π/2)`.

### 9.4 Channels

Usually all channels contain the same plays. If not, `channels` in the timeline describes the
difference. Example: a router puts music on the front speakers and a microphone on the centre.

```json
{
  "channels": [
    { "index": 0, "gain": 1.0, "plays": [ { "play": "0d9e7a52-3b57-4c0e-a1bb-1f6f6f3c2a10" } ] },
    { "index": 1, "gain": 1.0, "plays": [ { "play": "0d9e7a52-3b57-4c0e-a1bb-1f6f6f3c2a10" } ] },
    { "index": 2, "gain": 0.5, "plays": [ { "play": "c2b8f0de-0f4c-4d0b-8a43-7a7c55a0be11", "mix": { "gain": 1.0, "highpassHz": 80 } } ] }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `index` | Channel of the endpoint |
| `gain` | Loudness relative to the whole endpoint. Number or automation |
| `plays` | The subset of the plays in this channel. `mix` is applied **in addition** to the mix of the play in the endpoint. An empty list means the channel is silent |

A channel that is not listed contains all plays without a difference. What a single channel sounds like
can be described in addition, in `channels` of the analysis (9.7).

### 9.5 Beat clock of an endpoint

A sender that knows the beat of the endpoint can state it directly in the timeline. This helps simple
receivers that do not read the analysis, and senders that do not offer one.

```json
{
  "beatClock": { "t": 81230000000, "beat": 172.37, "bpm": 126.48, "beatsPerBar": 4, "beatInBar": 1.37, "locked": true, "confidence": 0.95 }
}
```

- `beat` counts from any start value, but without jumps while `locked` is `true`. `beatInBar` runs from
  1 up to (but not including) `beatsPerBar + 1`.
- It describes the beat at `t`, not later changes. If the analysis of the endpoint has a `grid`, both MUST
  agree, and the grid takes precedence.
- Events of the endpoint (drop, silence, …) are part of the analysis (9.7).

### 9.6 Live features

Topic `live`, parameter `endpoint`: measured values of the actual signal, 20–60 per second. Together with the past in the analysis (9.7) this is the source for unknown audio with horizon 0.

```json
{
  "type": "data",
  "topic": "live",
  "params": { "endpoint": "main" },
  "data": {
    "t": 81230000000,
    "rms": 0.21,
    "peak": 0.74,
    "bands": { "sub": 0.12, "low": 0.15, "mid": 0.08, "high": 0.03 },
    "onsets": { "kick": 0.9 },
    "bpm": 126.5,
    "bpmConfidence": 0.8,
    "channels": [ { "index": 0, "rms": 0.22 }, { "index": 1, "rms": 0.2 } ]
  }
}
```

- `rms`, `peak` and `bands` are linear, relative to full scale. Bands: `sub` below 60 Hz, `low`
  60–250 Hz, `mid` 250–4000 Hz, `high` above 4000 Hz; each is the RMS of its range.
- The values describe what is heard, so they include `outputGain`.
- `onsets`: strength 0..1 of `kick`, `snare`, `hat`, `perc` that started since the last message.
- `t` can be in the **future** if the sender analyses the audio before it is played. A router with 50 ms of buffer can announce a kick 50 ms ahead.

### 9.7 Analysis

Topic `analysis`, parameter `endpoint`: how the endpoint will sound, as a window that moves along with
time. Example: the crossfade of 9.2. The old song leads until 10.048 s, then the first bar of the new one.

```json
{
  "type": "data",
  "topic": "analysis",
  "params": { "endpoint": "music" },
  "revision": 42,
  "data": {
    "t": 81230000000,
    "fromSec": -60.0,
    "toSec": 185.0,
    "producers": [ { "id": "sr", "app": "songrequest", "version": "7.3.2", "model": "song-analyzer 4.2" } ],
    "parts": {
      "grid": {
        "by": "sr", "confidence": 0.9, "bpm": 113.3, "firstBeatSec": -59.915, "beatsPerBar": 4, "firstBeatInBar": 3,
        "tempoChanges": [ { "sec": 10.048, "bpm": 124.0, "firstBeatSec": 10.048, "firstBeatInBar": 1 } ]
      },
      "sections": { "by": "sr", "items": [
        { "startSec": -71.4, "endSec": -20.6, "type": "chorus", "energy": 0.9 },
        { "startSec": -20.6, "endSec": 10.048, "type": "outro", "energy": 0.5 },
        { "startSec": 10.048, "endSec": 39.08, "type": "intro", "energy": 0.4 },
        { "startSec": 39.08, "endSec": 69.05, "type": "build", "energy": 0.6 },
        { "startSec": 69.05, "endSec": 99.77, "type": "drop", "energy": 1.0 }
      ] },
      "events": { "by": "sr", "items": [ { "type": "riser", "sec": 61.0, "endSec": 69.0 }, { "type": "drop", "sec": 69.05, "confidence": 0.95 } ] }
    }
  }
}
```

| Field | Meaning |
| --- | --- |
| `t` | Presentation time (5.2) at which the message was valid. Zero point of all other times in it (5.4) |
| `fromSec`, `toSec` | The window: from the past (0 or negative) to the end of the prediction (0 or positive) |
| `parts` | The parts of [ANALYSIS.md, section 4](ANALYSIS.md#4-parts), valid for the whole endpoint |
| `producers` | Who made the parts, optional |
| `channels` | Additional analysis of single channels, optional (see below) |

**One analysis per endpoint.** `parts` describes the sound of the whole endpoint, as it is heard: with the
mix, `outputGain`, speed and key of the plays. It names no plays.

- If several plays are mixed, **the sender combines them into one analysis**. DJ software has to merge
  two songs, while a router that only adds a microphone to a song can take over the analysis of the song. How: [ANALYSIS.md, 1.3](ANALYSIS.md#13-making-the-analysis-of-an-endpoint).
- If the play is unknown, the analysis comes from the signal itself, or there are only the parts that can be measured.
- A part that is not known is missing. If nothing is known, `parts` is empty.

**The future** begins at `t` and reaches as far as a prediction is available.

- For known plays that is at most the end of the last segment that is `planned` or `likely`. `suggested` segments are not included.
- What lies within `horizonMs` of the timeline is as certain as the timeline. Everything later counts as `likely` at most, even if its `confidence` is high.
- A source without prediction has the `toSec` of its own buffer, or 0. If it recognises a steady beat, it
  MAY continue the `grid` into the future, with a lower `confidence`.
- **`toSec` means "unknown from here on", not "end of the song".** The same is true for gaps in the `coverage` of a part.
- While `state` is not `playing`, `toSec` is 0, because nobody knows when it continues.

**The past** has negative times. It is optional and gives context, for example how the last minutes
sounded when a song ends. It has the same form as the prediction, and describes what was really heard
on this endpoint, also across song changes and jumps. A sender that offers it SHOULD keep 3 minutes. Receivers MUST NOT
trigger effects for it, except for events that are at most 100 ms late.

**Edges of the window.** Entries that reach into the window are sent complete, with their real start and
end, even if these lie outside. So a receiver without the past still knows since when the present section
is running. An unknown end is left out. Series are cut to the window.

**Channels.** Usually one analysis is enough. If single channels carry something else, for example a song
on the stereo speakers and an announcement on the centre, `channels` can describe them in addition:

```json
{
  "t": 81230000000,
  "fromSec": 0,
  "toSec": 12.0,
  "parts": { "grid": { "bpm": 124.0, "firstBeatSec": 0.21 } },
  "channels": [
    { "index": 2, "parts": { "events": { "items": [ { "type": "vocal_in", "sec": 1.5 }, { "type": "vocal_out", "sec": 9.0 } ] } } }
  ]
}
```

- Each entry describes **the channel as a whole**, not single plays in it. `index` is the channel of the endpoint and appears at most once.
- `t` and the window are the same as for the endpoint. `parts` of the endpoint stays complete without `channels`; receivers MAY ignore it.
- What is missing in an entry is not known for this channel alone. A channel that is not listed has no own statement.

**Parameters** besides `endpoint`, all optional:

| Parameter | Meaning |
| --- | --- |
| `parts` | Names of the wanted parts. Without it, all parts except `ambilight` are sent |
| `fromSec`, `toSec` | Largest window the receiver wants, relative to `t` of each message. `"fromSec": 0` = no past |

```json
{ "type": "subscribe", "id": "s4", "topic": "analysis", "params": { "endpoint": "music", "parts": ["grid", "sections", "events"], "fromSec": -30 } }
```

- `ambilight` is only sent if `toSec` is at most 60. The window moves on by itself, so nothing has to be requested again.
- Large and small parts can be subscribed to separately, because different `params` are different subscriptions (7.2). Each one is only sent again if something in its parts or its window changed.
- If a message would exceed the `maxMessageBytes` of the receiver, the sender shortens the window: first
  the past, then the far future. `fromSec` and `toSec` show the result.
- Parts that are still being computed are missing at first and follow in a new message. A subscription MAY start this computation.

**When to send.**

- **At once** if the present message is no longer true: seek, jump, pause, start, another song, changed speed. If the new
  analysis is not ready yet, the sender first sends one with a shorter window or fewer parts. A wrong prediction MUST NOT stay valid.
- At most 4 times per second during continuous movements (fader, filter, scratching). `timeline` and `live` show these faster.
- **When time passes,** a message stays valid: the receiver calculates with 5.4, so the future gets shorter and the
  past longer. The sender sends a new one if it knows more than the receiver has, but only after half of the future sent
  last has passed, and not more often than every 500 ms. New songs in the queue or new parts are sent at once.

**Events** in the analysis belong to a moment in time. The same event is repeated in every message whose
window contains it. A receiver triggers it once: an event of the same type on the same endpoint whose clock
time differs by less than 50 ms from one that was already triggered is the same event. A future event
that is missing in a newer message is cancelled.

Peers that cannot provide an analysis leave `analysis` out of `offers`.

---

## 10. Video and room light

Video endpoints have `media` `video`. Version 1 does not transport the picture itself, only what
others need to react to it. `plays`, `timeline` and `analysis` work as for audio. A film
that has sound is one play that appears in a video endpoint **and** in an audio endpoint.

### 10.1 Room light

Topic `roomLight`, parameter `endpoint`: what the light in the room should do.

```json
{
  "type": "data",
  "topic": "roomLight",
  "params": { "endpoint": "player" },
  "revision": 3,
  "data": { "phase": "playing", "suggestion": "dim", "level": 0.05, "transitionMs": 3000 }
}
```

| Field | Values |
| --- | --- |
| `phase` | `idle`, `menu`, `ad`, `intro`, `playing`, `paused`, `credits`, `ended` |
| `suggestion` | `off`, `dim`, `raise`, `normal` |
| `level` | Suggested brightness 0..1, optional |
| `transitionMs` | Fade time |
| `next` | The next expected phase, optional: the same fields plus `t` (when it begins) and `certainty` (9.2). Example: `{ "phase": "credits", "suggestion": "raise", "transitionMs": 5000, "t": 81240000000, "certainty": "planned" }`. Replaced or removed by the next message |

These are suggestions. The lighting app decides.

### 10.2 Ambilight

Topic `ambilight`, parameter `endpoint`: the colours along the edge of the picture.

```json
{
  "type": "data",
  "topic": "ambilight",
  "params": { "endpoint": "player" },
  "data": {
    "t": 81230000000,
    "zones": { "top": 8, "right": 4, "bottom": 8, "left": 4 },
    "colors": "EBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQ",
    "average": "#101010"
  }
}
```

- `colors` is base64 of 3 bytes (R, G, B in sRGB) per zone. Order: clockwise as seen by the viewer,
  starting at the top left corner: top from left to right, right from top to bottom, bottom from right to left, left from bottom to top.
- Rate 10–30 per second. `t` can be in the future.
- Black bars SHOULD be detected and left out.
- If the colours are known in advance, they can be part of the analysis of the video endpoint (`ambilight`, ANALYSIS.md 4.11). The topic is then not needed.

### 10.3 Effects

Effects in the picture (lightning, explosion, fire, …) are `events` in the analysis of the video endpoint (9.7). Types and fields: [ANALYSIS.md, section 4.4](ANALYSIS.md#44-events).

A receiver that creates flashes MUST apply its own limits for photosensitive people. No message can switch these limits off.

---

## 11. Standard topics

`get` and `subscribe` are possible for all topics unless stated otherwise. Fields marked `?` are optional.

| Topic | Parameters | Data |
| --- | --- | --- |
| `nowPlaying` | – | Basic. `{ endpoint, play?, title?, artists?, state, positionSec?, durationSec?, t }`. The simple view for displays |
| `plays` | – | 9.1 |
| `timeline` | `endpoint` | 9.2 |
| `live` | `endpoint` | 9.6 (only `subscribe`) |
| `analysis` | `endpoint`, `parts`?, `fromSec`?, `toSec`? | 9.7 |
| `controls` | – | Basic. Current values (7.5) |
| `routing` | – | Basic. 11.1 |
| `queue` | – | 11.2 |
| `songRequests` | – | Private. 11.3 |
| `soundboard` | – | 11.4 |
| `library` | `query`?, `kind`?, `offset`?, `limit`? | Only `get`. `{ total?, items: [ { content, artwork? } ] }`. `limit` at most 200 |
| `artwork` | `play` or `content`, `maxSize`?, `variant`? | Only `get`. `{ mime, data }` with base64. JPEG or PNG, at most 512 KiB. `variant`: `cover` (default), `poster`, `backdrop`, `logo` |
| `roomLight`, `ambilight` | `endpoint` | Section 10 |
| `lighting` | – | 11.5 |
| `room` | – | 11.6 |
| `quality` | – | Basic, only `subscribe`. Section 13 |

### 11.1 `routing`

```json
{
  "endpoints": [
    { "id": "mic", "name": "Mic", "direction": "in", "channels": [ { "index": 0, "position": "FL", "gain": 1.0, "delayMs": 0 } ] },
    { "id": "headphones", "name": "Headphones", "direction": "out", "channels": [ { "index": 0, "position": "FL", "gain": 1.0, "delayMs": 0 } ] }
  ],
  "routes": [ { "from": "mic/0", "to": "headphones/0", "gain": 1.0 } ],
  "masterGain": 1.0
}
```

`direction` is seen from the router: `in` flows into it. Only connected routes are listed. `from` and
`to` are `<endpoint>/<channel index>`. Gains are linear.

### 11.2 `queue`

```json
{
  "entries": [
    { "entry": "e41", "play": "7b1f5c1e-91c2-4a53-8a43-52b7b1a0c9d4", "content": { "kind": "song", "ids": [], "title": "Next Song", "durationSec": 181.0 }, "certainty": "planned", "origin": "request" }
  ],
  "repeat": "off"
}
```

`entry` identifies the place in the queue. `play` is the id the playback will have; it is optional.
`origin`: `user`, `request`, `playlist`, `automatic`. `repeat`: `off`, `one`, `all`. The current song is not in the list.

### 11.3 `songRequests`

```json
{
  "accepting": true,
  "requests": [
    { "request": "youtube:dQw4w9WgXcQ", "content": { "kind": "song", "ids": ["youtube:dQw4w9WgXcQ"], "title": "Never Gonna Give You Up" }, "message": "For Anna!", "state": "pending", "sentAt": "2026-12-22T19:14:03Z" }
  ]
}
```

`state`: `pending`, `approved`, `rejected`, `queued`, `played`. A peer sends only the states it knows.

### 11.4 `soundboard`

```json
{
  "pages": [
    { "id": "main", "name": "Main", "columns": 4, "rows": 3, "sounds": [ { "id": "main/0/1", "name": "Airhorn", "row": 0, "column": 1, "color": "#ff8800", "durationSec": 1.8, "playing": false } ] }
  ]
}
```

### 11.5 `lighting`

```json
{
  "active": true,
  "section": "drop",
  "energy": 0.82,
  "look": "DROP_DRIVE",
  "palette": { "id": "UV_NIGHT", "colors": ["#3a00ff", "#9d00ff", "#00e5ff", "#ffffff"] },
  "play": "0d9e7a52-3b57-4c0e-a1bb-1f6f6f3c2a10",
  "blackout": false
}
```

`play` is the play that currently leads the light. `look` and `palette.id` are names of the lighting app.

### 11.6 `room`

A common coordinate system for surround, ambilight and light. Metres; **x to the right, y to the
front, z up**, seen from the listener who looks at the stage or screen. The origin is chosen by the peer that sends the topic.

```json
{
  "listener": { "x": 0, "y": 0, "z": 1.2 },
  "objects": [
    { "id": "par1", "kind": "light", "x": -2.0, "y": 3.5, "z": 2.8 },
    { "id": "FL", "kind": "speaker", "x": -1.5, "y": 3.0, "z": 1.2 },
    { "id": "screen", "kind": "screen", "x": 0, "y": 3.8, "z": 1.5, "width": 2.4, "height": 1.35 }
  ]
}
```

`listener` is always present: two peers with different origins align their rooms by it. A `screen` MAY name its video `endpoint`.

Directions are given as `azimuth` in degrees (0 = front, 90 = right, -90 = left, 180 = behind) and `elevation` (0 = ear level, 90 = above).

---

## 12. Standard controls

An app offers those that make sense for it. Same meaning, same name. "Right" is the minimum; an app MAY demand `critical`.

| Control | Kind | Value or parameters | Right |
| --- | --- | --- | --- |
| `transport.playing` | value | boolean | control |
| `transport.positionSec` | value | number ≥ 0 | control |
| `transport.rate` | value | number, 1 = normal | control |
| `transport.volume` | value | 0..1 | control |
| `transport.muted` | value | boolean | control |
| `transport.repeat` | value | `off`, `one`, `all` | control |
| `transport.next`, `transport.previous`, `transport.stop` | action | – | control |
| `queue.add` | action | `content`, `at`: `next` or `end` | control |
| `queue.remove` | action | `entry` | control |
| `queue.move` | action | `entry`, `before` (entry, or `null` for the end) | control |
| `queue.clear` | action | – | critical |
| `requests.setState` | action | `request`, `state` | control |
| `requests.accepting` | value | boolean | control |
| `soundboard.play` | action | `sound` | control |
| `soundboard.stop` | action | `sound`? (all if missing) | control |
| `announcement.active` | momentary | boolean | control |
| `endpoint.gain@<endpoint>` | value | linear, 0..4 | control |
| `endpoint.muted@<endpoint>` | value | boolean | control |
| `endpoint.localOutput@<endpoint>` | value | boolean (8.5) | control |
| `routing.route` | action | `from`, `to`, `gain` (0 = disconnect) | critical |
| `deck.load@<deck>` | action | `content` | critical |
| `deck.playing@…`, `deck.positionSec@…`, `deck.rate@…` | value | as for `transport` | critical |
| `deck.fader@…`, `deck.trim@…` | value | linear | critical |
| `deck.eqLow@…`, `deck.eqMid@…`, `deck.eqHigh@…` | value | linear gain | critical |
| `deck.filter@…` | value | -1 low-pass .. 0 off .. 1 high-pass | critical |
| `mixer.crossfader` | value | -1..1 | critical |
| `lighting.blackout` | value | boolean | critical |
| `lighting.master` | value | 0..1 | control |
| `lighting.moment` | value | text, names of the lighting app | control |
| `lighting.strobe` | momentary | boolean | critical |
| `lighting.fog` | momentary | boolean | critical |
| `track.audio`, `track.subtitle` | value | one of the track names listed as `enum` in the value schema; for subtitles also `null` = off. The list changes with the content, so `describe` is sent again | control |

---

## 13. Reducing detail on slow connections

A sender watches how much data waits in its send queue and the `stream.status` of the receiver. If more
than 150 ms of data (with polling: 700 ms) is waiting for 1 s, or if underruns are reported, it reduces one step. After 10 s
without problems it goes one step back.

| Step | Reduction |
| --- | --- |
| 1 | `live` and `ambilight` at most 15 per second |
| 2 | Audio as `opus` if agreed on, otherwise `pcm_s16le` |
| 3 | `live` and `ambilight` at most 5 per second, `analysis` only with the parts `grid`, `sections`, `events` and without the past |
| 4 | Audio channels beyond the first two are removed, or mixed into them |
| 5 | Audio paused |

**Never reduced:** handshake, rights, requests and answers, `controls`, `plays` and `timeline`. Light and displays keep working even if audio is impossible.

- When a step removes channels or pauses audio, the stream stays open. Removed channels are sent as
  silence; the packet keeps its number of channels.
- The sender announces its state in the topic `quality`: `{ "step": 2, "reasons": ["bandwidth"] }`.
  Step 0 is full detail. Reasons: `bandwidth`, `cpu`, `transport`, `user`.
- **Polling** starts at step 2 and never goes below it.
- The user can set a fixed step per connection, for example for internet connections.

---

## 14. Several sources for the same sound

A song from SongRequest that runs through AudioRouter is reported by both. The **play id** makes this visible, and these rules resolve it:

1. **A peer that forwards sound keeps the play id** and the `content`. It publishes its own timeline
   for its own endpoint, on its own clock, with its own delay and its own mix.
2. A forwarded play carries `via` in `plays`: the list of `peer.id` of all peers it already passed, the origin first.
3. A receiver that finds the same play id in several timelines, of one or several peers, counts it
   **once per media type** (`audio` and `video` separately). It chooses in this order:
   1. Endpoints with `audible: true`. Others are used only if none of the connected peers has an
      audible endpoint, or if the user selects one.
   2. An endpoint is ignored if the endpoint named in its `partOf` also contains the play.
   3. The longest `via`, because this is closest to the ear.
   4. The endpoint chosen by the user, otherwise the first one in `describe`; between peers the smaller `peer.id`.
4. The receiver keeps its choice while the endpoint exists and falls back to the next one if it disappears.
5. A peer MUST NOT forward a play if its own `peer.id` is already in `via`. This prevents loops.
6. The analysis belongs to the endpoint. A receiver uses the one of the endpoint it has chosen and never
   adds that of another endpoint. A forwarding peer makes the analysis of its own endpoint from those of the endpoints that
   feed it, with converted times, its own delay and its own mix (ANALYSIS.md, 1.3).
7. A forwarding peer passes on requests for `artwork` to the origin, or offers what it has cached.

**Horizon when mixing:** the horizon of a mixed endpoint is the smallest horizon of all audible parts
that have a prediction. Parts without prediction (`speech`, `sound`, `live` and `unknown` with horizon 0:
microphones, voice chat, system and game sound, line inputs) are not counted as long as another audible
part has a horizon above 0. Otherwise an open input would erase the prediction of the music. The parts
that are not counted appear with an open segment (`end: null`). If there are only such parts, the horizon is 0.
For the same reason these parts do not shorten the window of the analysis.

**Sound without information:** if a router receives audio from an app that does not speak MOSAIC, it
creates a play of the kind `live` or `unknown` itself and offers `live` features. It MAY offer an analysis of the signal as well.

**Sound on another way:** the sound of a MOSAIC peer can reach the router without a MOSAIC stream, for
example from a browser player through a virtual sound device, or from a DJ console through a line input.
The user can assign an endpoint of that peer to this input. The router then treats the input like a
stream of that endpoint: it subscribes to the timeline, keeps the play ids, sets `via` and creates no
play of its own. Because the delay of such a path is not known exactly, it sets `accuracyMs`.

**Video:** a router MAY offer a video endpoint of a connected peer again as its own. `timeline`, `analysis`, `roomLight`
and `ambilight` are passed on with converted times, `via` and the play id, as for sound. The endpoint keeps the `role`
and the `audible` value of the original, as an exception to 6.1. This is needed
when the video player can only reach an app on its own computer.

---

## 15. Errors and limits

| Code | Meaning |
| --- | --- |
| `bad_request` | Message or parameters are invalid |
| `unsupported` | Unknown message type, topic, control or codec |
| `not_allowed` | The right is missing |
| `not_found` | Unknown endpoint, play, entry or stream |
| `not_available` | Exists, but not now (nothing loaded, ad is running) |
| `out_of_range` | The value is outside the allowed range |
| `conflict` | The list has changed (`ifRevision`) |
| `busy` | Too many requests or streams |
| `too_large` | The message exceeds `maxMessageBytes` |
| `auth_failed` | Wrong password |
| `version` | No common protocol version |
| `duplicate_peer` | Peer id already used by the receiver itself |
| `internal` | Error in the app |

WebSocket close codes: `4000` bye, `4001` authentication failed, `4002` protocol error or handshake
timeout, `4003` not allowed, `4004` no common version, `4009` duplicate connection, `4010` keep-alive timeout.

Limits that each peer MUST enforce: `maxMessageBytes` per text message (also for joined fragments),
1 MiB per binary frame, 64 subscriptions, 32 audio streams and 100 requests per second per connection.
A receiver MUST check lengths before it reserves memory. Requests above the limit are answered with `busy`.

`set` without `id` does not count towards the request limit. A sender sends at most 60 per second and
control. If they arrive faster than the receiver can apply them, it MAY skip intermediate values of the
same control, but MUST apply the last one.

---

## 16. Conformance

| Profile | Contents | Sections |
| --- | --- | --- |
| **Core** | Both transports, info request, handshake, password, scopes, rights, clock, `describe`, requests, `nowPlaying` | 2–7, 15 |
| **Host** | Core as host. Everybody except apps that run in a browser | 2–4 |
| **Source** | `plays`, `timeline` with the correct horizon, `mix` | 9.1–9.5 |
| **Audio sender / Audio receiver** | Streams in the base format, status, reduction | 8, 13 |
| **Router** | Audio sender and receiver, `routing`, rules for forwarding | 11.1, 14 |
| **Analysis provider** | `analysis` of its endpoints, one for each, combined if plays are mixed | 9.7, ANALYSIS.md |
| **Video source** | Video endpoint, `roomLight`; `ambilight` optional | 10 |
| **Light** | Uses `plays`, `timeline`, `analysis`, `live`; offers `lighting` | 9, 10, 11.5 |

| App | Profiles | Own specification |
| --- | --- | --- |
| AudioRouter | Core, Host, Router, Source, Analysis provider | `docs/MOSAIC.md` in [AudioRouter](https://github.com/CodeRebelsAlliance/AudioRouter) |
| SongRequest | Core, Host, Source, Audio sender, Analysis provider | `docs/MOSAIC.md` in [SongRequestDesktopV2Rewrite](https://github.com/CodeRebelsAlliance/SongRequestDesktopV2Rewrite) |
| re-rekorbox | Core, Host, Source, Audio sender, Analysis provider | `docs/MOSAIC.md` in [re-rekorbox](https://github.com/Dominator2104/re-rekorbox) |
| QLC++ | Core, Host, Light | `docs/MOSAIC.md` in [qlcplus](https://github.com/CSG-TechnikAG/qlcplus) |
| CRAP+ | Core (client in the browser), Source, Video source, Analysis provider | `docs/MOSAIC.md` in [crap_plus](https://github.com/CodeRebelsAlliance/crap_plus) |

---

## 17. Versioning

- The version is `major.minor`. The major version is part of the URL (`/mosaic/v1/…`) and of the binary format.
- New optional fields, topics, controls, codecs, enum values and message types raise the minor
  version. Old peers ignore them. An unknown enum value is treated like a missing field.
- The version used on a connection is the smaller of the two minor versions. If the major versions differ, the host answers with the error `version` and closes.
- Own extensions use names that start with `x-<app>.` for topics, controls and message types, and `x-<app>` for fields. They MUST NOT change the meaning of standard fields.
