# Tahweel · تحويل

**Secure offline peer-to-peer payments for unstable networks.**

A protocol that lets two phones complete a verifiable, non-repudiable transaction *fully offline*, then reconciles with the server when any party reconnects. Designed for Gaza. Built on standard cryptography, identity-bound accounts, and a Laravel + Flutter stack.

> Concept whitepaper · v0.1

---

## Contents

1. [Executive Summary](#1-executive-summary)
2. [The Problem](#2-the-problem)
3. [The Solution](#3-the-solution)
4. [System Architecture](#4-system-architecture)
5. [Transaction Flow](#5-transaction-flow)
6. [Token Lifecycle](#6-token-lifecycle)
7. [Security Model](#7-security-model)
8. [Sync & Reconciliation](#8-sync--reconciliation)
9. [Technology Stack](#9-technology-stack)
10. [Roadmap](#10-roadmap)
11. [Honest Limits](#11-honest-limits)
12. [Next Steps](#12-next-steps)

---

## 1. Executive Summary

**Payments that don't stop when the network does.**

Tahweel is an offline-capable digital payment system. The server issues cryptographically signed value tokens while devices are online; those tokens can then be transferred peer-to-peer with no network at all, using two QR scans between phones. When any party reconnects, the server reconciles the transfers, retires the spent tokens, and issues fresh ones to the new owner.

| Step | What happens |
|------|--------------|
| **1. Issue** | Server mints Ed25519-signed tokens backed by deposits, delivered to the user's device while online. |
| **2. Transfer offline** | Sender and receiver exchange two QR codes. Both phones hold a transfer record co-signed by both parties. |
| **3. Sync** | When any party reconnects, the server validates the transfer, retires spent tokens, and issues fresh ones. |

**At a glance**

- **Target environment:** Gaza — frequent and prolonged internet outages, cash scarcity, limited banking access.
- **Trust model:** Identity-bound accounts (phone + national ID). Cryptographic proof of transfers makes double-spending detectable and attributable.
- **Cryptography:** Ed25519 signatures throughout. Server public key bundled in the app for fully offline verification.
- **Stack:** PHP / Laravel backend with libsodium · Flutter mobile client with hardware-backed key storage.

---

## 2. The Problem

**Payment systems assume the internet works. In Gaza, it often doesn't.**

Cash is scarce. ATMs are unreliable. Banks are unreachable for days at a time. Mobile data and Wi-Fi blink in and out — so every "modern" payment app fails the moment the network drops. The result: people fall back to cash they don't have, or to trust that doesn't scale beyond familiar circles.

| | |
|---|---|
| **Network outages** | Payment apps freeze. Card terminals time out. Merchants lose the sales they could have made. |
| **Cash shortages** | Physical currency is hoarded, damaged, or simply unavailable at the moment of transaction. |
| **No trustless option** | Existing offline workarounds rely on IOUs or memory — they don't scale past familiar circles. |

**Why this needs solving**

- A modern economy can't pause every time connectivity drops. Merchants, families, and aid distribution all depend on payments that keep moving.
- Existing wallets degrade to *unavailable* — they don't degrade to *still works, just slower to settle*. Tahweel is built around that gap.
- Trust in Gaza is real but bounded. A cryptographic protocol generalizes it: anyone can transact with anyone, with proof.

---

## 3. The Solution

**Server-signed digital tokens. Two phones. One QR exchange.**

When users are online, the server issues signed digital cash tokens to their phone. Those tokens can be transferred peer-to-peer without any network — a QR-based handshake produces a transfer record signed by both parties. When anyone reconnects, the server reconciles and re-issues fresh tokens to the new owner.

### How it works, end to end

1. **Online onboarding (one-time).** User registers with phone and national ID. The Flutter app generates an Ed25519 keypair; the public key is bound to the user's identity in the Laravel backend.
2. **Token issuance (online).** Against a backed balance, the server mints signed token notes and delivers them to the device. The user's phone now holds spendable digital cash.
3. **Offline transfer (no network).** Receiver shows a QR with the request. Sender signs and shows a QR back. Receiver verifies, counter-signs, and both store the fully-signed record. Done in seconds.
4. **Reconciliation (whenever online).** Any client that reconnects uploads its transfer log. The server validates signatures, retires spent tokens, mints fresh ones for the new owner, and flags any double-spend with cryptographic proof.

---

## 4. System Architecture

**A simple three-layer model.**

Laravel handles identity, token issuance, and reconciliation. Flutter handles key custody, QR exchange, and a local ledger. The two only talk when there's a network — and only when it makes sense to.

```mermaid
flowchart LR
  subgraph Server["Laravel Backend"]
    direction TB
    KYC["KYC and Identity"]
    Mint["Token Issuer<br/>Ed25519 server key"]
    Recon["Reconciliation<br/>Double-spend Detector"]
    Ledger[("Authoritative Ledger<br/>PostgreSQL / MySQL")]
    KYC --> Ledger
    Mint --> Ledger
    Recon --> Ledger
  end

  subgraph A["User A — Flutter"]
    direction TB
    KeyA["Secure Keystore<br/>Ed25519 private key"]
    TokA[("Local Tokens<br/>Transfer Log")]
    QRA["QR Engine<br/>sign / scan / verify"]
  end

  subgraph B["User B — Flutter"]
    direction TB
    KeyB["Secure Keystore<br/>Ed25519 private key"]
    TokB[("Local Tokens<br/>Transfer Log")]
    QRB["QR Engine<br/>sign / scan / verify"]
  end

  Server <-- "online: issue / sync" --> A
  Server <-- "online: issue / sync" --> B
  A <== "offline QR handshake" ==> B
```

*Figure 1 — The server is the only authority; clients are autonomous between sync events.*

---

## 5. Transaction Flow

**Offline transfer in two QR scans.**

No network. No middleman. Two phones and a verifiable, non-repudiable record on each side.

```mermaid
sequenceDiagram
  autonumber
  participant B as Receiver (B)
  participant A as Sender (A)
  Note over A,B: Both phones offline

  B->>B: Build payment request<br/>{to: pubkey_B, amount, nonce, ts}
  B-->>A: Show QR #1 (request)
  A->>A: Scan, select input tokens<br/>verify server signatures locally
  A->>A: Sign transfer<br/>sig_A = Ed25519(transfer)
  A-->>B: Show QR #2 (signed transfer)
  B->>B: Verify sig_A and server sigs<br/>check token IDs not in seen-spent list
  B->>B: Counter-sign acknowledgment<br/>sig_B = Ed25519(transfer + sig_A)
  Note over A,B: Both store the fully-signed record
```

### QR payloads

**QR #1 — Request (B → A)**

```json
{
  "to": "<pubkey_B>",
  "amount_cents": 5000,
  "nonce": "...",
  "ts": 1736000000
}
```

**QR #2 — Signed Transfer (A → B)**

```json
{
  "transfer_id": "uuid",
  "from": "<A>",
  "to": "<B>",
  "amount_cents": 5000,
  "inputs": ["tok1", "tok2"],
  "change_cents": 200,
  "nonce_B": "...",
  "ts": "...",
  "sig_A": "<Ed25519>"
}
```

---

## 6. Token Lifecycle

**From mint to retirement.**

Each token is a self-contained signed note. It moves through a small, predictable state machine — and expires if it sits too long without sync, forcing periodic reconciliation.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Issued: server mints<br/>(online deposit)
  Issued --> InWallet: delivered to owner
  InWallet --> Transferred: included in signed transfer (offline)
  Transferred --> Reconciled: server validates on sync
  Reconciled --> Retired: spent flag set in ledger
  Retired --> [*]
  InWallet --> Expired: TTL passes without re-sync
  Expired --> [*]
  Transferred --> Flagged: server detects double-spend
  Flagged --> [*]
```

### Token structure

```json
{
  "id": "uuid",
  "amount_cents": 5000,
  "owner_pubkey": "<A>",
  "issued_at": 1736000000,
  "expires_at": 1738592000,
  "server_sig": "<Ed25519 over the above>"
}
```

Every receiver can verify a token completely offline: the server's public key is bundled in the Flutter app at install time. A valid `server_sig` means the token was minted by the legitimate authority. The token's ownership is then transferred by chaining new signed transfer records on top of it.

---

## 7. Security Model

**Honest by default. Cryptographically accountable when not.**

Pure-software offline payments can't *prevent* double-spending — but they can *detect* and *prove* it. Tahweel combines cryptographic proof with KYC-backed recourse and tight offline caps.

| Property | Guarantee |
|----------|-----------|
| **Hardware-backed keys** | Ed25519 private keys live in Android Keystore or iOS Secure Enclave. Biometric unlock required to sign a transfer. |
| **Verifiable tokens** | Every token carries a server Ed25519 signature. Receivers verify offline with the built-in server public key. |
| **Co-signed receipts** | Both sender and receiver sign every transfer. Either side holds non-repudiable proof of exactly what happened. |
| **Offline caps & TTL** | Hard ceilings on unsynced outbound value, plus token expiry. Together they bound the exposure of any offline window. |
| **KYC accountability** | Identity-bound accounts mean cryptographic proof of double-spend translates to actual recourse — civil, social, or legal. |
| **Replay defense** | Token IDs are single-use. The ledger is the final word — any attempt to re-submit a spent token is rejected and flagged. |

---

## 8. Sync & Reconciliation

**When the network returns, the books settle.**

When any party reconnects, the server reconciles. If a token appears in two different transfers, the cryptographic record makes attribution unambiguous.

```mermaid
sequenceDiagram
  autonumber
  participant C as Client (any party)
  participant S as Laravel Server
  participant L as Ledger

  C->>S: POST /sync · upload signed transfers
  S->>S: Verify Ed25519 signatures<br/>sig_A, sig_B, server-sig on inputs
  S->>L: Look up each input token

  alt all inputs unspent
    L-->>S: clean
    S->>L: Mark tokens spent · record transfer
    S->>S: Mint fresh tokens for receiver
    S-->>C: 200 OK · new tokens + receipts
  else any input already spent
    L-->>S: conflict (double-spend)
    S->>S: Freeze sender account<br/>store sig_A as cryptographic proof
    S->>L: Credit honest receiver(s) by valid signed receipts
    S-->>C: 200 OK · resolution + new tokens
  end
```

*Figure 2 — Conflict resolution is fully cryptographic. Honest receivers are made whole on a first-validated basis.*

---

## 9. Technology Stack

**Boring, proven, deployable.**

Nothing exotic. Every component has battle-tested libraries on both ends, with no specialized hardware required.

### Flutter Client

- Dart + Flutter · Material 3
- `cryptography` / `pinenacl` for Ed25519
- `flutter_secure_storage` · `local_auth`
- `mobile_scanner` · `qr_flutter`
- `drift` or `sqflite` for local ledger
- Optional NFC / BLE peer transports later

### Laravel Backend

- Laravel 11 · PHP 8.3
- `paragonie/sodium_compat` / libsodium
- PostgreSQL or MySQL · Redis for nonce / idempotency
- Sanctum for device-bound API tokens
- Queues for async issuance and alerting
- Audit log + admin dashboard

Both sides rely only on standard, audited cryptographic primitives (Ed25519, SHA-256). Nothing depends on a secure element, a SIM applet, or specialized payment terminals — the system is deployable on any modern Android or iOS phone.

---

## 10. Roadmap

**From prototype to street-ready.**

Five phases, building outward from the cryptographic core to a deployable consumer system.

1. **Core protocol.** Keypair generation, server token issuance, signed QR transfer, local ledger, and sync endpoint. Verified end-to-end on a single test pair of devices.
2. **Double-spend resolution.** Detection logic, account-freeze workflow, dispute UI, admin tools, and a tamper-evident audit log on the server.
3. **Onboarding and KYC.** Phone and ID verification, device binding, agent network for cash-in and cash-out at trusted points.
4. **Closed pilot.** Limited deployment with a small merchant cluster. Measure offline success rate, sync latency, dispute frequency, and abuse signals.
5. **Hardening and scale.** NFC tap, BLE peer-to-peer, agent dashboards, banking and regulatory partnerships, and operational playbooks for incident response.

---

## 11. Honest Limits

**What this design does *not* do.**

Stated up front, because the caveats shape the rest of the system.

- **It can't prevent double-spending offline.** Without a hardware secure element, no software-only system can. Tahweel's answer: detect on sync, prove cryptographically, freeze the sender, and credit the honest receiver — all backed by KYC.
- **A rooted phone could exfiltrate its own key.** An attacker could clone their wallet across devices to attempt double-spending. The offline cap bounds the damage; KYC binds the identity; the post-sync ledger settles accounts.
- **It assumes occasional connectivity.** Tokens have a TTL. If every device in a region is offline for months, expired tokens stop being accepted. The system is designed for *intermittent* outages, not permanent isolation.
- **It is not a cryptocurrency.** There's no blockchain, no mining, no decentralized consensus. The server is the source of truth — which is precisely what makes Tahweel auditable, regulable, and bankable.

---

## 12. Next Steps

**Payments that don't stop when the network does.**

Tahweel is a buildable, deployable concept — cryptographic guarantees on the wire, dependable boring tech underneath, and a clear path from prototype to pilot. Designed in Gaza, for Gaza, and for anywhere the lights flicker.

### For partners

If you're a bank, NGO, telecom, or local cooperative interested in providing the deposit backing or the cash-in / cash-out network — we'd like to talk.

### For builders

If you're a developer, designer, or cryptographer interested in working on the protocol, the client, or the server — the project is open to collaboration.

---
|  |  |
|---|---|
| **Project** | Tahweel · تحويل |
| **Contact** | arwa.t.khudair@gmail.com |
| **Document** | Whitepaper v0.1 |
