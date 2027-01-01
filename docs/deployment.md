# OpenPiste Protocol — Deployment
## The broker, its access rules and provisioning

**Status:** Draft — working towards v1.0
**Author:** Piet Wauters
**Repository:** https://github.com/OpenPiste/protocols
**Website:** https://openpiste.org

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Roles in a deployment](#2-roles-in-a-deployment)
3. [Reserved topics](#3-reserved-topics)
4. [Trust model](#4-trust-model)
5. [Asymmetric access model](#5-asymmetric-access-model)
6. [Publisher-scoped access control](#6-publisher-scoped-access-control)
7. [Provisioning: two tiers by device capability](#7-provisioning-two-tiers-by-device-capability)
8. [Tier A: certificate-based provisioning](#8-tier-a-certificate-based-provisioning)
9. [Tier B: credential-based provisioning](#9-tier-b-credential-based-provisioning)
10. [Credentials on a component](#10-credentials-on-a-component)
11. [The authenticator](#11-the-authenticator)
12. [Component profile for Tier A](#12-component-profile-for-tier-a)
13. [Broker requirements](#13-broker-requirements)
14. [The broker's lifetime](#14-the-brokers-lifetime)
15. [Capability signaling](#15-capability-signaling)
16. [What this document does not specify](#16-what-this-document-does-not-specify)
17. [Open questions](#17-open-questions)
18. [Revision history](#18-revision-history)

---

## 1. Introduction

A **deployment** is one MQTT broker and everything that connects to it: the apparatus,
remotes, scoresheets and video referee of every piste, the competition management
software (CMS), displays, bridges and the authenticator. A deployment can serve several
pistes and several tournaments, over Level 1, Level 2 and Level 3 at the same time.

This document describes what belongs to the deployment rather than to one level: who may
publish what, how a component gets the credential it publishes with, and what the broker
and the authenticator must do. It applies to every level. It is not a "Level 4": the
levels are not a stack ([How the documents fit together](overview.md)), and this
document is not one more step on top of them.

The access model and provisioning were previously Section 30 of the Level 2 document.

## 2. Roles in a deployment

A deployment consists of roles, not products. One product can fill several roles: a
CMS can include the broker and the authenticator, or a broker package can include the
authenticator. Another product can fill only one. This document only says what each
role does.

| Role | What it does |
|---|---|
| Broker | Relays all messages and enforces the access rules (Sections 5, 6, 13) |
| Authenticator | Provisions components: holds the deployment CA, issues certificates and Tier B credentials, revokes them, and keeps the broker's credentials and access rules up to date (Section 11) |
| Publishers | `apparatus`, `software` (the CMS), `remote`, `var`, `scoresheet` and vendor-defined roles (Level 2 Sections 5 and 29.5) |
| Subscribers | Displays, monitors, bridges and every other client that only reads |

**One authenticator per deployment.** A deployment MUST have at most one authenticator.
Two would mean two CAs (a component could not tell which one its broker uses), two
answers to one request, and two writers of the same broker configuration (Section 11).

Where no separate authenticator is present, the CMS fills this role, as Level 2 Section
30 described until now. A product that fills both roles needs the permissions of both
(Section 6).

## 3. Reserved topics

**The `_` prefix.** A second topic segment that starts with an underscore (`_`) is
reserved for the deployment: `openpiste/_…`. Piste identifiers (Level 1 and Level 2
Section 5) and tournament identifiers (Level 3 Section 5) MUST NOT start with `_`.

**`_system`.** Topics of the deployment use `openpiste/_system/{publisher}/{message_type}`,
the same shape as a piste topic:

```
openpiste/_system/provision/request                      Section 8
openpiste/_system/authenticator/response/{device_id}     Section 8
openpiste/_system/authenticator/connection               Section 11
```

`provision` is not a role. `openpiste/_system/provision/request` is the one topic that a
client without credentials may publish to (Section 5), and nothing else may be published
under `openpiste/_system/provision/`.

Topics under `openpiste/_…` stay at the deployment. A bridge MUST NOT relay them
(Level 2 Section 31.6).

## 4. Trust model

OpenPiste assumes a physically-secured local competition network as the outer
perimeter — this document does not attempt to defend against a hostile public network,
and does not require cryptographic strength beyond what a human-supervised bootstrap
ritual plus TLS already provides. Every provisioning path in this document traces back
to an operator taking an action that vouches for a new component, the same way
physically deploying an apparatus at a venue already does. This is a deliberate,
stated bar, not an oversight: implementers SHOULD NOT build additional cryptographic
machinery beyond what this document specifies, and MUST NOT assume physical/network
access alone is sufficient without it.

## 5. Asymmetric access model

Subscribing is unauthenticated. Any client MAY connect and subscribe to `openpiste/#`
without credentials. Publishing MUST be authenticated, gated per the publisher-scoped
model below.

The only exception is the provisioning request (Section 8): a component that has no
credential yet MAY publish without authentication to exactly
`openpiste/_system/provision/request`, and to no other topic.

A closed club network MAY do without authenticated publishing (Section 7, "Open form").

## 6. Publisher-scoped access control

Each publisher role MUST be restricted, at the broker, to publishing only within its
own topic namespace:

| Publisher | Permitted publish namespace |
|-----------|---------------------------|
| `apparatus` | `openpiste/+/apparatus/#` |
| `software` | `openpiste/+/software/#` |
| `remote` | `openpiste/+/remote/#` |
| `var` | `openpiste/+/var/#` |
| `scoresheet` | `openpiste/+/scoresheet/#` |
| `authenticator` | `openpiste/_system/authenticator/#` |

Level 3 topics have no publisher segment; only `software` publishes them. Where Level 3 is used, the `software` role is also permitted to publish to `openpiste/+/meta`, `openpiste/+/pistes`, `openpiste/+/officials`, `openpiste/+/competition/#` and `openpiste/+/match/+`. No other role may publish there. These patterns do not overlap with any piste topic.

This prevents a misconfigured or compromised remote control from publishing score
corrections, prevents software from spoofing apparatus connection state, and prevents
a scoresheet from publishing video review decisions. How a broker implements this
restriction internally (a static ACL file, a plugin, a database-backed check) is not
specified — only the restriction itself is normative.

Clients without credentials MAY publish to `openpiste/_system/provision/request` and to
nothing else (Section 5). Because the authenticator publishes the provisioning
responses under its own namespace, they need no special rule: no other role may publish
there. The patterns of the piste roles also match `openpiste/_system/{role}/…`; no such
topic is defined, and a broker MAY refuse them. With Mosquitto's static ACL file, for
example:

```
# anonymous clients
topic read openpiste/#
topic write openpiste/_system/provision/request

# in the block of the authenticator's user
topic write openpiste/_system/authenticator/#
```

## 7. Provisioning: two tiers by device capability

A component earns the credential it authenticates with via a provisioning exchange,
not by manual broker configuration alone. Provisioning always requires an operator
action (Section 4) — there is no zero-human-involvement path, by design.

Two tiers exist because device capability genuinely differs, not because of a
compliance shortcut. Both are legitimate; neither is a fallback for the other:

- **Tier A** — components able to present a TLS client certificate at connection time
  (embedded firmware, native applications). Provisioned via a fully scripted MQTT
  exchange (Section 8), no manual OS-level step beyond initial physical setup.
- **Tier B** — components unable to present a TLS client certificate (browser-based
  components — no browser exposes an API for a web page to select or supply a client
  certificate at connection time). Provisioned via an out-of-band credential exchange
  (Section 9) that necessarily includes at least one manual step.

Tier is a property of what a given implementation can do, independent of which
publisher role it fills — a native scoresheet application is Tier A; a browser-based
apparatus display, were one ever built, would be Tier B. A component capable of Tier A
MAY always use it regardless of role.

**Open form: a club network without credentials.** On a closed club network, a
deployment MAY let components publish without credentials. A component still sends the
request of Section 8, without a code, so that the operator sees it, approves it and
assigns its piste (`piste_id`). The answer contains no certificate, and the component then
publishes without one.

The open form identifies components; it does not authenticate them. A `device_id` is only
what a client says about itself. The open form prevents mistakes, such as a box on the
wrong piste. It does not protect against anyone on the network: every client can publish
as any role on any piste. Therefore:

- It MUST be an explicit choice of the operator, never the default and never a fallback
  when something else fails.
- It MUST NOT be used on a broker whose data is relayed outside the club, for example by a
  bridge (Level 2 Section 31): everyone who relies on that data would be exposed.
- It SHOULD NOT be used at a competition with official results. That decision belongs to
  the organiser, not to the club that owns the components.

In the open form, the authenticator (here usually the CMS, Section 2) needs no CA. It MAY
remember a `device_id` and approve it again without asking, also outside a pairing window
(Section 8). It announces the open form with `"provisioning_tiers": ["open"]` (Section 15),
so that components and operators can see that the network is not authenticated.

## 8. Tier A: certificate-based provisioning

**Credential.** A TLS client certificate, signed by the deployment's own CA. The
requesting component MUST generate its own key pair locally, a new one for every
request, and submit only a certificate signing request (CSR) — the private key MUST NOT
be transmitted. Section 12 fixes the algorithms and the certificate contents.

**Topics:**
```
openpiste/_system/provision/request
openpiste/_system/authenticator/response/{device_id}
```
`{device_id}` is a client-generated opaque correlation id. Both topics: QoS 1, not
retained (Level 2 Section 4.5's rationale for `control` applies identically here — a
one-shot exchange, not state).

**Connection.** A component that is not yet provisioned has no client certificate. It
connects without one: on port 1883, or with TLS on port 8883 without a client
certificate. A broker that requires a client certificate on every TLS listener
therefore needs at least one listener that accepts clients without one (with
Mosquitto: `per_listener_settings true`, and that listener with `allow_anonymous true`).
After a grant, the component reconnects with its new certificate (Section 12).

**Request** (published by the new component):

```json
{
  "protocol": "OPP2", "version": "1.0", "seq": 1, "ts": 1715539200000,
  "code": "482913",
  "role": "apparatus",
  "device_id": "b6a1c2d3-...",
  "device_label": "OpenPiste-ESP32",
  "csr": "-----BEGIN CERTIFICATE REQUEST-----..."
}
```

| Field | M/O | Description |
|-------|-----|-------------|
| `code` | O | Ticket code issued by the authenticator (see "Ticket codes"; how it reaches the operator is out of scope). Absent: the component asks for approval by the operator (see "Approval without a code"). |
| `role` | M | Publisher role being requested: `apparatus`, `scoresheet`, `remote`, `var`, or a vendor-defined role (Level 2 Section 29.5). The authenticator grants only the roles it is configured to grant. Never `software` or `authenticator`: these receive their credentials when they are installed, not through this exchange. |
| `device_id` | M | Client-generated opaque id; also the response topic's correlation segment. A component SHOULD use the same one for all its requests. |
| `device_label` | O | Human-readable description |
| `csr` | M | PEM-encoded certificate signing request. Only a component that supports nothing but the open form (Section 7) MAY omit it. |

**Response** (published by the authenticator):

```json
{ "protocol": "OPP2", "version": "1.0", "seq": 2, "ts": 1715539201000,
  "status": "granted", "role": "apparatus", "piste_id": "3",
  "key_fingerprint": "a1b2c3d4e5f6a7b8...",
  "cert": "-----BEGIN CERTIFICATE-----...", "ca_cert": "-----BEGIN CERTIFICATE-----..." }
```

| Field | M/O | Description |
|-------|-----|-------------|
| `status` | M | `granted`, `denied` or `pending` (waiting for the operator, see "Approval without a code") |
| `role` | M if granted | The role granted |
| `cert`, `ca_cert` | M if granted | The component's certificate and the deployment CA. Both absent in the open form (Section 7). |
| `key_fingerprint` | M if the request had a CSR | Fingerprint of the public key in the CSR of the request that this answers: all 64 digits, in the format of "Comparing keys". Sent with every status. |
| `piste_id` | O | If granted: the piste assigned to the component (see "Piste assignment") |
| `reason` | M if denied | Why the request was denied, see below |

| `reason` | Meaning |
|---|---|
| `invalid_or_expired_code` | The code is unknown, already used, expired or disarmed |
| `role_not_granted` | This authenticator does not grant the requested role |
| `approval_not_open` | No code was sent, and the operator has not opened a pairing window |
| `rejected` | The operator refused the request |
| `expired` | The pairing window closed before the operator answered |
| `too_many_requests` | Too many requests are waiting for approval |
| `csr_required` | No CSR was sent, and this deployment does not use the open form |

A component MUST treat a reason it does not know as a denial.

**Which request an answer belongs to.** Two components can have the same `device_id`, by
mistake or on purpose, and then receive each other's answers. Therefore:

- A component MUST ignore a response whose `key_fingerprint` is not that of its own key.
- Before it stores a certificate, a component MUST check that the certificate contains its
  own public key. Otherwise it could replace a working credential with one it cannot use.
- A component MUST NOT store a certificate if the `role` in the response is not the one it
  asked for.

**After a denial.** After `denied`, a component MUST NOT send another request by itself: the
operator starts a new one. Otherwise a component with a mistyped code could reach the limit
of invalid codes alone (see "Ticket codes").

**A lost grant.** The connection can drop just when the grant is sent. The component then
sends the same request again, with the same `device_id` and CSR. For a few minutes after a
grant, the authenticator SHOULD answer that request with the same grant, without a new
approval or code. This repeated request is not a sign that someone else knew the code.
After that time, the component needs a new request, with a new key.

**A `device_id` that already has a certificate.** This is usually the same component, for
example after a reset. It can also be another one with the same `device_id`, and the
authenticator cannot tell the difference: the key is new in both cases. If it revoked the
old certificate by itself, it could cut off a component that is in use. An authenticator
therefore MUST NOT revoke the old certificate without asking. It SHOULD tell the operator
that the `device_id` already has a valid certificate, and offer to revoke it. This applies
with and without a ticket code.

A signed certificate is not confidential — broadcasting it to any subscriber discloses nothing
usable without the private key, which never left the device — so no additional
access restriction on the response topic is required.

**Ticket codes.** The request topic is readable by anyone (Section 5), so the code
is the only protection of the exchange:

- The code MUST be issued by the authenticator, and armed, before the component
  sends its request. A code generated or shown by the component itself MUST NOT be
  used: it would be visible on the request topic before it is armed, and any other
  client could send its own CSR with it.
- A code is single-use: the first valid request consumes it. It SHOULD expire within
  minutes if unused. An authenticator answers only codes it issued itself.
- A request that carries a code already consumed means someone else knew the code. The
  authenticator SHOULD alert the operator, who can revoke the certificate issued for it.
- The authenticator cannot tell senders apart: MQTT does not deliver the sender's client
  id or address to subscribers, and `device_id` is chosen by the sender. It MUST
  therefore count failures globally: while any code is armed, it counts requests with
  an invalid code, and after a small number of them (RECOMMENDED: at most 10) it
  disarms every armed code. The operator then issues a new one. It SHOULD count copies of
  the same request, with the same `code`, `device_id` and CSR, as one invalid code: MQTT can
  deliver a QoS 1 message twice.
- A broker MAY limit the message size and publish rate on
  `openpiste/_system/provision/request` against flooding. This is not required, because
  not every broker can do it.
- A request with a valid code is granted without approval by the operator, also while a
  pairing window is open.

**Approval without a code.** An authenticator MAY accept requests without a code and let
the operator approve them on its own screen. The operator then does not type anything on
the component:

- The operator opens a **pairing window**. It MUST close by itself, and SHOULD do so
  within minutes. Outside a window, the authenticator denies requests without a code
  (`approval_not_open`), except from a `device_id` that it remembers in the open form
  (Section 7).
- During the window, the authenticator answers `pending` and shows the request to the
  operator, who approves or rejects it. The component stays connected and waits. If it
  loses the connection, it sends the same request again, with the same `device_id` and
  CSR; this is not a new request.
- If a repeated request has a different `role` or `device_label`, the authenticator MUST
  ignore the difference: the first request counts. Anyone can copy a waiting request from
  the request topic and change these fields, and the digits to compare would still match.
- Every request MUST be approved by the operator. The authenticator MUST NOT approve one
  because it knows the `device_id`: anyone can read it on the request topic and use it
  with a CSR of their own. (In the open form it may, because there is nothing to protect.)
- **Comparing keys.** `device_id` and `device_label` do not prove which component sent the
  request. The key does: only the component that made it can use the certificate. The
  authenticator MUST show the fingerprint of the public key in the CSR (SHA-256 of the DER
  encoding of its SubjectPublicKeyInfo, in lowercase hexadecimal): its first 16 digits, in
  groups of four, for example `a1b2 c3d4 e5f6 a7b8`. A component that sends a request
  without a code MUST show the same 16 digits, on its display or user interface. The
  operator approves only if they are equal. The fingerprint is not a secret. A component
  that cannot show it uses a ticket code. Fewer digits are not enough: the request topic is
  public, and a key with the same first 8 digits can be found within minutes.
- The authenticator MUST warn the operator if two waiting requests have the same
  `device_id`, or if a request shows the same digits as another one that is waiting or was
  approved in the same window. The same request sent again is not a second request.
- The authenticator MUST limit the number of waiting requests, and drops them when the
  window closes (`expired`). Someone who fills the list can prevent approval, but gains
  nothing; the operator then uses ticket codes.
- A request without a code does not count as an invalid code (see "Ticket codes").

The comparison is not needed in the open form.

**Piste assignment.** The operator MAY choose the piste when issuing the code or
approving the request. The authenticator then sends it as `piste_id`, which follows the
rules for piste identifiers (Level 2 Section 5). A component that receives a `piste_id`
SHOULD use it, show it, and store it with the credential of that deployment. This is a
one-time assignment: it does not prevent the operator from changing the piste on the
component later. A component that serves several pistes ignores `piste_id` and gets its
pistes in another way. The authenticator SHOULD warn when it assigns an apparatus to a piste
that already has one.

**First connection.** Before the grant, the component does not have the deployment CA
(it arrives as `ca_cert` in the response), so it cannot verify the broker on its first
connection and trusts the broker it was pointed at. This is accepted under Section 4:
provisioning is an operator-supervised step on a physically secured network. After the
grant, the component MUST verify the broker's server certificate against the received
`ca_cert` (Section 12).

The operator can check that the component received the right CA. The authenticator
SHOULD show the fingerprint of its CA certificate (SHA-256 of the DER encoding, in
lowercase hexadecimal), and publishes it in its `connection` message (Section 11). A
component with a display or user interface SHOULD show the fingerprint of the `ca_cert` it
received, at least its first 16 hexadecimal digits, so the operator can compare the two.
A display MAY group the digits for reading.

**Revocation.** A compliant deployment MUST support revoking a Tier A component's
access. Revocation SHOULD be implemented via a certificate revocation list (CRL)
checked at the TLS handshake, not via a live responder (OCSP) — a static,
occasionally-reloaded file is sufficient, matching the non-urgent nature of
revocation generally (Section 9). Certificates SHOULD carry a bounded validity
period (deployment-scale, not decades) as a complementary, non-exclusive safeguard —
so an unrevoked but lost or decommissioned device still stops working within a
bounded window.

**CRL renewal.** A CRL has its own expiry date, and a broker with an expired CRL refuses
every certificate. This also happens when the authenticator was switched off between two
events. The authenticator MUST renew the CRL before it expires: at least every time it
starts, and on a schedule while it runs. A validity of months rather than days leaves a
margin.

## 9. Tier B: credential-based provisioning

**Credential.** An MQTT username/password pair, unique per device — never a shared
credential, and never a certificate (Section 7). A device's compromise is confined to
that device alone, individually revocable, and directly attributable.

**Provisioning does not require a broker capable of live credential creation.** An
operator knows, before a competition, approximately how many Tier B devices will need
pairing. The authenticator MAY pre-generate a batch of N credentials ahead of time via a
static mechanism (e.g. a password file), tracking assignment in its own records. What
must be immediate is *assignment* of an already-existing credential to a device, not its
*creation* — this is a local operation of the authenticator with no broker interaction
at pairing time. Revocation (disabling one entry) MAY be a static, occasionally-reloaded
operation, consistent with the Tier A revocation model (Section 8) — revocation is rare
and exceptional, not latency-sensitive the way pairing is.

**Delivery is out-of-band — not a network exchange.** The assigned credential MUST be
conveyed to the device via a channel that does not traverse the broker or a
cross-network API — e.g. a QR code scanned by the device's camera, or manual entry.
This is a direct consequence of the credential being a secret with no equivalent to
Tier A's "a certificate is safe to broadcast" property: MQTT pub/sub would expose it
to any subscriber, and even a point-to-point network channel (HTTP) would still
require the requesting component and the authenticator to negotiate a shared origin or
CORS policy, which is not guaranteed across vendors. An out-of-band, human-supervised
channel avoids both problems at once and requires no new infrastructure beyond what
Section 7's operator-vouches-for-the-device model already assumes. The exact
payload format (e.g. a URI-style QR payload) is not yet finalised.

**Accepted, not solved:**
- The delivered credential is long-lived, not a short-lived ticket — a photograph of
  the QR captures a working credential for as long as it remains valid. This is
  accepted given the operator's control over when and how long it is displayed, not
  because the exposure is zero.
- At-rest storage on the device (e.g. browser `localStorage`) is plaintext, readable
  by anything with access to that specific device. No mechanism in this document
  addresses this — it is a platform property of Tier B devices, not a protocol gap.
  Per-device credentials (above) bound the *consequence* of this floor; they do not
  remove it.

**Operational recommendations (not normative requirements):** operators SHOULD
dismiss a credential-bearing display promptly once shown; devices holding a Tier B
credential SHOULD use their platform's own lock screen when not in active use. Both
raise the bar against casual physical access, the realistic threat model here.

## 10. Credentials on a component

**Several deployments.** A component MAY keep credentials for more than one deployment,
one per CA (identified by its fingerprint). A new grant replaces only the credential of
its own CA. A component that keeps a single credential is equally conformant: for it, a
new grant replaces everything. The same applies to Tier B credentials.

**Explicit reset.** A component MUST offer an operator action, on the component itself,
that discards all its credentials, so that it can be provisioned from scratch. How is
up to the implementation.

**A failed connection never discards credentials.** A component cannot tell why its
certificate is refused: an expired CRL on the broker (Section 8) looks the same as a
revocation. If components discarded their credentials on a failed connection, one missed
CRL renewal would mean provisioning every device again. Therefore:

- A component MUST NOT discard credentials because connecting fails. Only a successful
  grant (for that CA) or the explicit reset removes them.
- It SHOULD show the failure, if it has a display, and offer provisioning, while it
  keeps retrying with its stored credentials.
- While provisioning, it publishes nothing but the request (Section 8).
- A component that holds a credential MUST NOT fall back on its own to publishing
  without one when its authenticated connection fails. Otherwise disturbing that
  connection would be enough to push it onto the open path.
  This includes an open-form grant (Section 7): a component that holds a credential ignores
  it. Going back to the open form takes the explicit reset.

**Other ways to control a component.** Access rules on the broker do not help if a
component also takes commands from anyone in another way, such as a web page that adds a
hit. Once a component holds a credential, every other network interface through which it
can be controlled or configured SHOULD be off, limited to the component's own access
point, or protected by an authentication of its own, such as pairing with one remote. This
includes Cyrano over UDP, which has no authentication, when the CMS uses the broker.
Buttons on the component and directly connected remotes are not affected. A component
without a credential, for example in a club, can stay open.

**A refusal can look like a network failure.** The broker may close the connection before
the component has read the TLS alert, and with TLS 1.3 the refusal arrives only after the
handshake seems complete. A component therefore MUST NOT depend on recognising a refusal.

When the operator enters a ticket code, or starts a request for approval without a code,
while the component has no connection with its credentials, it SHOULD send the provisioning request over an anonymous connection, as on
first use, without requiring a reset. On that connection it publishes nothing but the
request, and sets no Last Will. It keeps its stored credentials until the grant.
Only an action of the operator on the component may start this. If components sent such
requests by themselves, a short broker failure could fill the operator's list with every
component in the hall.

**Lending a component (recommendation for operators).** When a component leaves its
owner's custody, for example when it is lent to another event, the owner SHOULD reset it
and revoke its certificates. This is what protects the home deployment: whoever holds a
component can change its settings, and on most small devices read its memory, so
nothing the component does by itself can be relied on once it has left. When it
returns, it is provisioned again with a new ticket code. An authenticator MAY offer a
"lend out" action that revokes the component's credentials and frees its slot
(Section 11).

## 11. The authenticator

The authenticator is the role that provisions components. It typically runs next to the
broker, because it has to change the broker's credentials and access rules, but it is a
role and MAY be part of another product (Section 2).

**Responsibilities.**

- It holds the deployment CA and its private key, and signs certificates (Section 8).
- It issues ticket codes and Tier B credentials (Sections 8 and 9), and MAY let the
  operator approve requests without a code (Section 8).
- It revokes credentials, and keeps the CRL valid (Section 8).
- It issues the broker's server certificate (Section 12).
- It keeps the broker's credentials and access rules up to date.

**`connection` message.**

**Topic:** `openpiste/_system/authenticator/connection`
**QoS:** 1
**Retained:** Yes

```json
{
  "protocol": "OPP2", "version": "1.0", "seq": 1,
  "online": true,
  "software": "Example Authenticator",
  "sw_version": "1.0",
  "ca_fingerprint": "3f9a…",
  "provisioning_tiers": ["A", "B"]
}
```

| Field | Type | M/O | Description |
|-------|------|-----|-------------|
| `protocol`, `version`, `seq` | | M | As in every QoS 1 message (omitted in the LWT) |
| `online` | boolean | M | `true` — running; `false` — offline |
| `software`, `sw_version` | string | O | Name and version of the implementation |
| `ca_fingerprint` | string | M | SHA-256 of the DER encoding of the CA certificate, in lowercase hexadecimal. Absent only if there is no CA, in the open form (Section 7). |
| `provisioning_tiers` | array | O | Tiers it offers, as in Section 15 |

The Last Will is `{"online": false}`, QoS 1, retained, as for the other `connection`
messages (Level 2 Section 4.6).

**Detecting a second authenticator.** The access rule of Section 6 lets only the
authenticator's identity publish under `openpiste/_system/authenticator/`. An
authenticator that starts and finds another one online (a retained `online: true` that
it did not publish itself) SHOULD NOT answer requests, and SHOULD warn its operator.

**Slots.** An authenticator SHOULD prepare broker identities in advance, so that a grant
does not change the broker's configuration: for example `apparatus-01` … `apparatus-40`,
each with its access rule, loaded by the broker before the event. A grant issues a
certificate for a free slot. Only a revocation then changes the broker, and revocations
are rare and can wait. A revoked slot can be used again: the CRL lists serial numbers,
not names, so the old certificate stays revoked.

An authenticator that uses slots or other per-device identities MUST keep the mapping
between identity and `device_id`, with the time of the grant, show it to the operator,
and let the operator revoke by device. Broker logs show the identity, so the mapping is
also what the operator needs to read them.

An authenticator MAY instead give every component of a role the same identity (for
example the subject `apparatus` for every apparatus), with one fixed access rule per
role and no slots. This is simpler, and with the role-based rules of Section 6 no less
secure. But the broker then cannot tell components apart, and one connected component
cannot be cut off without disconnecting all of them.

How the authenticator names certificates is internal to it. Components MUST NOT
interpret the subject of their certificate (Section 12).

**Applying changes to the broker.** Some brokers re-read their credentials, access rules
and CRL without dropping clients (Mosquitto on Linux and macOS: `SIGHUP`); others have to
be restarted, which disconnects every component (Mosquitto on Windows). An authenticator
MUST cope with a broker that needs a restart: it SHOULD collect changes, and SHOULD NOT
restart the broker during an active bout, but tell the operator that the change waits.

For an urgent revocation, a broker may offer a way to remove an identity's rights at
runtime; the CRL then follows at the next restart. This is optional (Level 2 Section 2:
the protocol does not rely on one broker's features). *Example:* with Mosquitto's
dynamic-security plugin, `deleteClient` or `removeClientRole` removes the rights of a
client that authenticates with a certificate, and `deleteClient` also disconnects it.
`disableClient` does **not**: it only blocks password authentication, so a certificate
client reconnects at once with its full rights.

## 12. Component profile for Tier A

This section fixes what every authenticator delivers and what every Tier A component
supports, so that any component works with any authenticator.

- **Algorithms.** The component's key pair, the CSR, the CA and every certificate use
  ECDSA on the P-256 curve with SHA-256. An authenticator MUST accept such CSRs and MUST
  issue only such certificates.
- **`ca_cert`.** Exactly one self-signed CA certificate, PEM-encoded. No intermediate
  certificates. The broker's server certificate for Tier A components is signed directly
  by this CA.
- **Component certificates.** Not a CA (`basicConstraints` CA:FALSE), key usage that
  includes `digitalSignature`, and extended key usage `clientAuth` only.
- **The broker's server certificate.** Extended key usage `serverAuth`. Its
  `subjectAltName` MUST include the DNS name `openpiste.local` (Level 2 Section 4.2),
  and any name the deployment configures in local DNS. It MAY include IP addresses, but
  components SHOULD NOT rely on them: with DHCP, the broker's address can change.
- **Verifying the broker.** A component MUST verify the broker's certificate against
  `ca_cert`, MUST check that it carries `serverAuth`, and MUST check that it is issued
  for the broker's name: `openpiste.local`, or the name configured on the component. It
  checks the name whichever address it connected to, including a stored or configured
  IP address.
- **Finding the broker.** A component SHOULD keep the last address at which it reached
  the broker, also across a power-off, and try that address first. When it fails, the
  component looks the name up again. mDNS cannot be the only way: managed WiFi networks
  often filter multicast, so mDNS queries may not reach the broker.
- **The subject.** Components MUST NOT interpret the subject of their certificate
  (Section 11).
- **Connecting after the grant.** The component connects with its certificate to the same
  host it used for the request, on port 8883.

## 13. Broker requirements

Any broker can serve a deployment that does not use this document's access rules (Level 2
Section 4.1). To enforce them, a broker needs:

- TLS with client certificates, using the certificate's subject (common name) as the
  user name for the access rules;
- checking client certificates against a CRL;
- per-user write rules on topic patterns (Section 6);
- clients without credentials that may read everything and publish to exactly one topic
  (Section 5), on a listener that does not require a client certificate;
- preferably, applying changes to credentials, access rules and the CRL without
  disconnecting clients (Section 11).

Mosquitto 2.0 or later has all of these: `require_certificate`,
`use_identity_as_username`, `crlfile`, an ACL file, and `per_listener_settings`. It
re-reads its configuration on `SIGHUP`, except on Windows. The examples in this document
use Mosquitto; other brokers offer the same with their own settings.

## 14. The broker's lifetime

A CMS MAY start the broker for the deployment, as long as the broker does not depend on
the CMS:

- The broker, and with it the authenticator, SHOULD run as a separate process whose
  lifetime does not depend on the CMS. Stopping, restarting or crashing the CMS leaves
  the broker running.
- Before starting a broker, a CMS SHOULD check whether one is already running, on its
  own host and at the address the deployment uses. If one is running, the CMS connects
  to it as a client instead of starting another.
- A CMS SHOULD NOT stop a broker it finds running, and SHOULD NOT stop the broker it
  started when the CMS itself exits.

Otherwise, restarting a CMS that hangs would disconnect every piste, or start a second
broker next to the first one, so that components split between two brokers. With an
authenticator inside the CMS, it could also start a second authenticator with a new CA
(Section 2).

## 15. Capability signaling

A component or broker MAY advertise support for this document via an additional field
on its existing `connection` message (Level 2 Sections 8, 9) — e.g.
`"provisioning_tiers": ["A", "B"]`. The value `"open"` means the open form of Section 7: the
network is not authenticated. It is never combined with `"A"` or `"B"`. Absent, this means no support for this document;
implementations that predate it remain fully compliant at the access level Sections
4–6 describe as a baseline, without provisioning support. This document MUST NOT
be treated as a breaking requirement for existing deployments.

## 16. What this document does not specify

- How an operator authenticates to the authenticator to generate a ticket, or the
  ticket's own transport to the operator — entirely the authenticator's own concern.
- Per-piste or per-instance authorization scoping beyond the per-role model in Section 6
  — implementations MAY add finer scoping; this document does not require it.
- How a broker internally stores or manages credentials (a plugin, a config file, a
  database) — only the wire-level credential shape (client certificate, or MQTT
  username/password), the component profile (Section 12) and the Tier A exchange
  (Section 8) are normative.
- How a component gets onto the network. Which way fits depends on how a device can be
  reached. Common ones are USB from a computer (for example Web Serial from a browser
  page), Bluetooth, a QR code (for example Wi-Fi Easy Connect), a setup access point with a
  web page, copying the settings from a configured device, and Ethernet. WPS is best
  avoided: WPA3 networks do not support it, and many routers have it switched off.

## 17. Open questions

| Question | Issue |
|---|---|
| Level 1 publishing without authentication versus the access rules of Section 6 for the `efp1` topics | [#57](https://github.com/OpenPiste/protocols/issues/57) |
| Who may publish on the cloud broker, where the patterns of Section 6 do not apply | [#19](https://github.com/OpenPiste/protocols/issues/19) |

## 18. Revision history

| Date | Change |
|---|---|
| December 2026 | Approval by the operator without a ticket code, piste assignment in the response, denial reasons, `key_fingerprint` in the response, repeating a lost grant, and no revocation without asking when a `device_id` is provisioned again (Section 8); the open form for club networks (Section 7); other ways to control a component (Section 10); ways to get a component onto the network (Section 16) ([#42](https://github.com/OpenPiste/protocols/issues/42)). `code` in the request is now optional. |
| December 2026 | New document. Section 30 of Level 2 moved here (Sections 4–9, 15, 16), with: the authenticator as a separate role, one per deployment (Sections 2, 11); the `_` reservation and the `_system` topics (Section 3); credentials on a component (Section 10); CRL renewal (Section 8); slots (Section 11); the component profile, including verifying the broker by its name (Section 12, [#70](https://github.com/OpenPiste/protocols/issues/70)); broker requirements (Section 13); the broker's lifetime (Section 14) ([#67](https://github.com/OpenPiste/protocols/issues/67)). **Breaking for Tier A implementations:** the provisioning topics changed from `openpiste/_provision/request` and `openpiste/_provision/response/{device_id}` to `openpiste/_system/provision/request` and `openpiste/_system/authenticator/response/{device_id}`. |
| December 2026 | Section 10: a component does not depend on recognising a refused certificate, and sends a provisioning request over an anonymous connection when its own fails. |

---

*OpenPiste Protocol is released under the MIT licence.*
