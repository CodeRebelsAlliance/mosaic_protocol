# mosaic_protocol
Internationally:

**MOSAIC** - **M**edia **O**rchestration, **S**ynchronization and **A**pplication **I**ntegration **C**able

German:

**MOSAIK** - **M**edien **O**rchestrierungs, **S**ynchronisierungs und **A**nwendungs**I**ntegrations**K**abel

is an open protocol developed by **CodeRebelsAlliance** for exchanging real-time data between media systems. Its primary use is by our own softwares, especially SongRequest, AudioRouter and CRAP+ applications. It is licensed under the MIT License.

## Documents

| Document | Contents |
| --- | --- |
| [SPEC.md](SPEC.md) | The protocol: connection, rights, audio streams, prediction, controls, video and room light |
| [ANALYSIS.md](ANALYSIS.md) | Data format for analyses: one per endpoint while playing, and one per song or film for files and databases. Content ids and the simple fingerprint `mfp1` |
| [schema/mosaic.schema.json](schema/mosaic.schema.json) | JSON Schema of all messages, topics and content documents |

How each app fills the protocol is described in its own repository in `docs/MOSAIC.md`. The list is in [SPEC.md, section 16](SPEC.md#16-conformance).
