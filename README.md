# OpenPiste Protocol

**Status:** Draft — working towards v1.0
**Author:** Piet Wauters
**Website:** https://openpiste.org

---

Fencing electronics have long relied on two communication protocols: EFP1.1 (known as Cyrano), the dominant standard for communication between scoring apparatus and competition management software, and RS422-FPA, a serial protocol for driving external displays and scoreboards. Both were designed for their era and both served the community well. EFP1.1 has been in use since 2008. RS422-FPA traces its roots to 1995.

The world around them has changed. [MQTT](docs/mqtt-introduction.md)  and JSON are now the lingua franca of connected devices. Libraries exist for every platform from microcontrollers to cloud services. The IoT ecosystem has solved, at scale, the same problems fencing electronics face: reliable message delivery, multiple subscribers, late-joining clients, structured extensible data. There is no longer a compelling reason to maintain a bespoke binary or CSV protocol when open, well-supported alternatives exist.

At the same time, there is a substantial installed base of EFP1.1-compatible apparatus and software. A new protocol that ignores this reality will not be adopted. Migration must be possible without requiring clubs and federations to replace working equipment overnight.

The **OpenPiste Protocol** is a proposal for a modern, open communication standard for fencing electronics. It covers two kinds of data: the live data of each **piste** (Level 1 or Level 2), and the data of the **tournament** — competitions, athletes, results (Level 3). The level numbers are historical; they do not form a stack. [How the documents fit together](docs/overview.md) explains how the levels relate and where they meet.

**Level 1** addresses the transition. It defines how existing EFP1.1 payloads can be transported over MQTT without any change to the payload itself. A bridge relays messages between the existing UDP network and an MQTT broker. Existing apparatus and software require no modification. New MQTT-native subscribers — displays, piste monitors, video tools — can immediately consume live scoring data from existing infrastructure. An intermediate step — EFP1.1 translated into JSON — was considered and rejected; see [Why no intermediate step](#why-no-intermediate-step-between-level-1-and-level-2).

**Level 2** is the destination. It defines a native JSON protocol designed from the ground up for MQTT, drawing on the field semantics of EFP1.1 and the message architecture of RS422-FPA while leaving behind the encoding constraints of both. It uses typed values, purpose-specific messages, retained state, and millisecond-precision timestamps. It is implementable on an ESP32 with standard open source libraries. The OpenPiste Remote Control Protocol (OPRCP) is part of Level 2: the command channel between a remote control and an apparatus.

Level 1 and Level 2 are two ways to carry the same piste data; a piste uses one or the other.

**Level 3** describes the tournament: its competitions, athletes, pools, tableaus, results and rankings, aligned with the FIE XML standard. It is published by the competition management software, mostly for use outside the venue — results websites, federations, media — and it does not depend on whether the pistes use Level 1 or Level 2. The two kinds of data are joined through shared identifiers: piste, competition, fencer and bout.

This is a working proposal, not a ratified standard. It is published in the hope that it will be useful, reviewed, and improved by the fencing electronics community.

---

## Documents

| Document | Description |
|----------|-------------|
| [docs/overview.md](docs/overview.md) | How the documents fit together — start here |
| [docs/mqtt-introduction.md](docs/mqtt-introduction.md) | A short introduction to MQTT |
| [docs/level1.md](docs/level1.md) | Level 1 — EFP1.1 over MQTT (piste data) |
| [docs/level2.md](docs/level2.md) | Level 2 — Native JSON over MQTT (piste data) |
| [docs/oprcp.md](docs/oprcp.md) | OPRCP — Remote control protocol, part of Level 2 |
| [docs/level3.md](docs/level3.md) | Level 3 — Tournament and competition data |
| [docs/deployment.md](docs/deployment.md) | Deployment — access rules, provisioning and the authenticator, for all levels |
| [schemas/](schemas/README.md) | JSON Schemas — planned, not yet available |

---

## How to participate

This specification is developed openly. All feedback is welcome — whether you build scoring apparatus, competition software, displays, video referee tools, or you simply use fencing electronics and have an opinion about how they should work.

**To contribute:**

- **Open an issue** to ask a question, report an error, or propose a change
- **Start a discussion** in the [Discussions](../../discussions) tab for broader topics
- **Submit a pull request** if you want to propose specific wording changes to the spec

There is no requirement to be a developer to contribute. Domain knowledge from armourers, referees, competition organisers, and federation officials is equally valuable.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening your first issue or pull request.

---

## Status

| Document | Status | Open items |
|-------|--------|----------------|
| Level 1 | Draft | Security model (Level 1 Section 9) |
| Level 2 | Draft | JSON Schema; how the cloud bridge obtains the tournament identity (Section 31.6) |
| OPRCP | Draft | BLE GATT profile; binary versioning; error signalling for COMPETITION commands (OPRCP Section 13) |
| Level 3 | Draft | Topic structure and cloud bridging ([#48](https://github.com/OpenPiste/protocols/issues/48)); bout identity shared with Level 2 ([#38](https://github.com/OpenPiste/protocols/issues/38)); JSON Schema |

Open questions and proposals are tracked in the [issues](https://github.com/OpenPiste/protocols/issues).

---

## Why no intermediate step between Level 1 and Level 2

An intermediate step was considered: parsing EFP1.1 into JSON, using the EFP1.1 field names as keys, and publishing the result over MQTT. It was rejected for four reasons:

- It adds no meaningful value over Level 1: consumers must still understand the EFP1.1 field semantics.
- It requires two parsing steps — CSV at the bridge, JSON at every consumer — which makes the bridge more complex than necessary.
- It inherits the structural limitations of EFP1.1 — string-encoded integers, awkward field names, a flat structure — in a format where consumers would reasonably expect clean, typed data.
- It gives the impression of a modern protocol while keeping the constraints of a legacy one.

Level 1 is honest about what it is. Level 2 makes a clean break. The intermediate step would be neither.

---

## Licence

MIT — see [LICENSE](LICENSE)
