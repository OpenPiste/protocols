# OpenPiste Protocol — How the documents fit together

**Status:** Draft — working towards v1.0
**Author:** Piet Wauters
**Repository:** https://github.com/OpenPiste/protocols
**Website:** https://openpiste.org

---

The OpenPiste Protocol consists of several documents called "levels". The numbering is historical: it is the order in which the documents were written. It does **not** describe a stack in which each level builds on the one below. This document explains how the levels relate to each other, what they share, and where they meet.

## 1. Two kinds of data

A fencing competition produces two kinds of data, with different producers, different audiences and a different lifetime.

| | Piste data | Tournament data |
|---|---|---|
| **What** | The live state of one piste: lights, clock, score, cards, fencers on the piste, the bout being fenced | The tournament and its competitions: athletes, pools, tableaus, results, rankings |
| **Produced by** | The scoring apparatus, with software, remotes, video referee and scoresheets for their own parts | The competition management software (CMS) only |
| **Used by** | Displays, repeaters, video referee, scoresheets, the CMS — mostly at the venue | Results websites, federations, media, spectators — mostly outside the venue |
| **Status** | Live, and still provisional: it can be corrected while the bout is fenced | Confirmed: accepted and published by the CMS |
| **Changes** | Many times per second | A few times per bout |
| **Lifetime** | Current while the bout is fenced | Kept after the tournament: the results remain |
| **Organised by** | Piste: `openpiste/{piste_id}/...` | Tournament: `openpiste/{tournament_id}/...` |
| **Documents** | Level 1 or Level 2 (with OPRCP) | Level 3 |

```
          PISTE DATA                                TOURNAMENT DATA
   (live, per piste, at the venue)          (structure and results, per tournament)

 ┌──────────────────────────────────┐        ┌──────────────────────────────┐
 │ Level 2 — native JSON            │        │ Level 3                      │
 │   apparatus, software, remote,   │        │   published by the CMS       │
 │   var, scoresheet                │        │   tournament, competitions,  │
 │   + OPRCP for remote controls    │        │   athletes, pools, tableaus, │
 ├──────────── or ──────────────────┤        │   results, rankings          │
 │ Level 1 — EFP1.1 (Cyrano)        │        │                              │
 │   over MQTT                      │        │                              │
 └────────────────┬─────────────────┘        └──────────────┬───────────────┘
                  │                                         │
                  └────────── shared identifiers ───────────┘
                     piste · competition · fencer · bout   (Section 5)
```

## 2. Piste data: Level 1 or Level 2

**Level 1** and **Level 2** do the same job in two different ways. Both carry the communication between a scoring apparatus and the competition management software, on the same piste topics `openpiste/{piste_id}/{publisher}/{message_type}`.

- [Level 1](level1.md) carries unchanged EFP1.1 (Cyrano) messages over MQTT. Existing apparatus and software keep working, through a bridge that relays between UDP and MQTT. It is the migration path.
- [Level 2](level2.md) is a native JSON protocol designed for MQTT: typed fields, one topic per kind of message, retained state, millisecond timestamps. It is the destination.
- [OPRCP](oprcp.md), the OpenPiste Remote Control Protocol, is part of Level 2: the command channel between a remote control and an apparatus.

A piste uses Level 1 or Level 2. A venue can mix them during a transition, and an apparatus can support both.

## 3. Tournament data: Level 3

[Level 3](level3.md) is not a further step after Level 2. It describes something else: the tournament in which the pistes take part. Its structure follows the FIE XML standard for competition results.

- All Level 3 data is published by the competition management software.
- Level 3 does not depend on the protocol used on the pistes. A CMS that talks to its apparatus with EFP1.1 (directly, or as Level 1) can publish Level 3 just as well as a CMS that uses Level 2.
- Level 3 data is retained and outlives the tournament: after the last bout, the results remain available.

## 4. Live and confirmed: the score and the scoresheet

The dividing line between the levels is not the subject of the data — almost everything that happens on a piste is also part of the tournament — but its role and its status:

- **Level 1/2** is the conversation at the piste: the devices that work together while a bout is fenced, each publishing what it produces, live and still open to correction.
- **Level 3** is the record of the tournament: what the CMS has accepted, checked and combined, published by the CMS alone.

The same information therefore often appears on both sides, at different moments. The **score** is published live by the apparatus (`apparatus/score`, Level 2); after the CMS has accepted the end of the bout (`ACK`), the result is part of the Level 3 match and pool results.

The **electronic scoresheet** follows the same pattern:

- The scoresheet *device* — the table official's tablet — is a participant at the piste and belongs to Level 2. It works with the apparatus and the CMS in real time (`NEXT_SLOT`, `RESERVE`, following a fencer swap), receives its context from `software/record` on the piste topic, and has its own publisher role for access control and provisioning (Level 2 Sections 17, 18, 22 and 30).
- Its *content* — cards with their reasons, medical notes, the results of the bouts — becomes part of the tournament record once the CMS has accepted it. The CMS publishes it in Level 3; the scoresheet never publishes Level 3 itself, so that Level 3 keeps a single publisher whose data has been checked.

**Following a pool from outside the venue.** A spectator who wants to see "the scoresheet" usually means the pool sheet: the matrix with all results and cards. There are two sources:

- **Live, per piste:** the cloud bridge relays the Level 2 piste topics, including `software/record` and `scoresheet/record` (Level 2 Section 31). This is immediate, but provisional, and covers one piste.
- **Confirmed, per pool:** Level 3 (`pool/composition`, `pool/results` and the match messages). This is organised per pool, not per piste, so it also covers a pool that is fenced on several pistes at the same time.

Level 3 does not yet carry the confirmed annotations (cards with reasons, medical notes) per match; see Section 7.

## 5. Where the two meet: shared identifiers

Piste data and tournament data are joined only through identifiers that both sides use. These are the only places where the levels depend on each other, and the identifiers MUST be the same strings on both sides.

| Identifier | Piste data (Level 1 / Level 2) | Tournament data (Level 3) | Also in |
|---|---|---|---|
| Piste | `{piste_id}` topic segment (Level 1: also the EFP1.1 Piste field) | `piste` in the match message | — |
| Competition | `competition` in `software/match`, `apparatus/match` and `software/record` | `{competition_id}` | the cloud identity message (Level 2 Section 31.5) |
| Fencer | `id` in the `fencers` message | athlete `id` | — |
| Bout | `competition` + `phase` + `poule` + `match` in the `match` message | `match_id`, with `phase_id` and `pool_id` | — |

The bout row is not yet fully defined: how the Level 2 bout fields map to the Level 3 `match_id` is an open question (Section 7).

A subscriber that wants both — for example a results website that shows the live score of the bouts in progress — reads the Level 3 match message, takes its `piste`, and subscribes to that piste's Level 2 (or Level 1) topics.

## 6. Local and cloud

**Local.** At the venue, everything runs on one local MQTT broker: the pistes, the CMS and the local displays. One venue runs one tournament at a time. The local broker needs no internet connection.

**Cloud.** For use outside the venue, a bridge relays data from the local broker to a cloud broker, under a prefix that makes the topics unique worldwide: country, start date and tournament (Level 2 Section 31). The devices at the venue do not know that the bridge exists. On the cloud broker, a retained message is the last value relayed, not proof that a venue is still live (Level 2 Section 31.7).

Level 3 is the data that matters most outside the venue, so it is the main content of the cloud. How Level 3 topics are placed on the cloud broker, and how the bridge relays them, is not yet consistent between the documents (Section 7).

## 7. Open questions

| Question | Issue |
|---|---|
| Level 3 topics have the same shape as Level 2 piste topics on the local broker: the access control of Level 2 Section 30.3 does not cover them, and a piste and a tournament with the same identifier collide | [#48](https://github.com/OpenPiste/protocols/issues/48) |
| Level 2 Section 31 and Level 3 Section 20 describe different cloud bridging rules, and the bridge example in Level 2 Section 31.6 does not relay Level 3 | [#48](https://github.com/OpenPiste/protocols/issues/48) |
| The tournament is described twice: the identity message (Level 2 Section 31.5, published by the bridge) and the Level 3 tournament and competition messages (published by the CMS) | [#48](https://github.com/OpenPiste/protocols/issues/48) |
| How the bout identity of Level 2 maps to the Level 3 `match_id` | [#38](https://github.com/OpenPiste/protocols/issues/38) |
| Level 2 Section 31.2 says that one venue runs one tournament at a time; Level 3 Section 20 allows several tournaments at one venue | [#48](https://github.com/OpenPiste/protocols/issues/48) |
| Level 3 does not carry the confirmed annotations per match (cards with reasons, medical notes, reserve), which a public pool sheet needs | [#53](https://github.com/OpenPiste/protocols/issues/53) |
| How a pool fenced on several pistes at the same time maps to slots (`software/record` and `scoresheet/record` are per piste) | [#53](https://github.com/OpenPiste/protocols/issues/53) |
| Who may publish on the cloud broker | [#19](https://github.com/OpenPiste/protocols/issues/19) |

---

*OpenPiste Protocol is released under the MIT licence.*
