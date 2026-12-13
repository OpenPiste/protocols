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
                     piste · competition · fencer · bout   (Section 4)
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

## 4. Where the two meet: shared identifiers

Piste data and tournament data are joined only through identifiers that both sides use. These are the only places where the levels depend on each other, and the identifiers MUST be the same strings on both sides.

| Identifier | Piste data (Level 1 / Level 2) | Tournament data (Level 3) | Also in |
|---|---|---|---|
| Piste | `{piste_id}` topic segment (Level 1: also the EFP1.1 Piste field) | `piste` in the match message | — |
| Competition | `competition` in `software/match`, `apparatus/match` and `software/record` | `{competition_id}` | the cloud identity message (Level 2 Section 31.5) |
| Fencer | `id` in the `fencers` message | athlete `id` | — |
| Bout | `competition` + `phase` + `poule` + `match` in the `match` message | `match_id`, with `phase_id` and `pool_id` | — |

The bout row is not yet fully defined: how the Level 2 bout fields map to the Level 3 `match_id` is an open question (Section 6).

A subscriber that wants both — for example a results website that shows the live score of the bouts in progress — reads the Level 3 match message, takes its `piste`, and subscribes to that piste's Level 2 (or Level 1) topics.

## 5. Local and cloud

**Local.** At the venue, everything runs on one local MQTT broker: the pistes, the CMS and the local displays. One venue runs one tournament at a time. The local broker needs no internet connection.

**Cloud.** For use outside the venue, a bridge relays data from the local broker to a cloud broker, under a prefix that makes the topics unique worldwide: country, start date and tournament (Level 2 Section 31). The devices at the venue do not know that the bridge exists. On the cloud broker, a retained message is the last value relayed, not proof that a venue is still live (Level 2 Section 31.7).

Level 3 is the data that matters most outside the venue, so it is the main content of the cloud. How Level 3 topics are placed on the cloud broker, and how the bridge relays them, is not yet consistent between the documents (Section 6).

## 6. Open questions

| Question | Issue |
|---|---|
| Level 3 topics have the same shape as Level 2 piste topics on the local broker: the access control of Level 2 Section 30.3 does not cover them, and a piste and a tournament with the same identifier collide | [#48](https://github.com/OpenPiste/protocols/issues/48) |
| Level 2 Section 31 and Level 3 Section 20 describe different cloud bridging rules, and the bridge example in Level 2 Section 31.6 does not relay Level 3 | [#48](https://github.com/OpenPiste/protocols/issues/48) |
| The tournament is described twice: the identity message (Level 2 Section 31.5, published by the bridge) and the Level 3 tournament and competition messages (published by the CMS) | [#48](https://github.com/OpenPiste/protocols/issues/48) |
| How the bout identity of Level 2 maps to the Level 3 `match_id` | [#38](https://github.com/OpenPiste/protocols/issues/38) |
| Level 2 Section 31.2 says that one venue runs one tournament at a time; Level 3 Section 20 allows several tournaments at one venue | [#48](https://github.com/OpenPiste/protocols/issues/48) |
| Who may publish on the cloud broker | [#19](https://github.com/OpenPiste/protocols/issues/19) |

---

*OpenPiste Protocol is released under the MIT licence.*
