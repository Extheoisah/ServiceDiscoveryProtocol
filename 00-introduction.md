# Service Discovery (SeD) Protocol Specification

---

SeD is a peer discovery and reputation framework layered on top of the Nostr protocol. It enables Services to advertise regional liquidity and verify counterparty reliability via a factual Web of Trust (WoT).
*"Services"* in this context can refer to any enitity that can provide a form of API service to a client. These may include regional payment providers, liquidity desks, mining pools, and Bitcoin-native fintechs.

SeD strictly decouples the **discovery layer** from the **transactional/settlement layer**. It dictates how information is broadcasted and evaluated without facilitating any asset transfers directly.

## 1. Motivation (The Problem)

The expansion of Bitcoin-native financial services and cross-border payment platforms across emerging markets—particularly within fragmented regions like Africa—is severely limited by a dual friction: **Infrastructure Opacity** and the **Trust Deficit**.

### 1.1 The Cross-Border Discovery Bottleneck

When an operational service provider in one jurisdiction intends to expand its corridor into a new jurisdiction, it requires reliable local infrastructure to execute programmatic on-ramps and off-ramps on behalf of its clients. Currently, discovering counterparties on the ground relies entirely on manual internet searches, fragmented Telegram/WhatsApp alpha groups, or word-of-mouth. This approach is highly inefficient, offering low visibility to high-quality local liquidity providers and resulting in a "hit-or-miss" business development lifecycle.

### 1.2 The Vetting and Operations Dilemma

In many target markets, an official corporate entity capable of providing a seamless, regulated, full-stack API on/off-ramp does not exist. Instead, the market relies on a web of discrete, local liquidity providers who control localized access points.
To discover, aggregate, and vet these providers, an expanding service is forced to send personnel physically to the target country to inspect local operations, interview directors, and manually establish trust. This requirement completely prevents software-driven scale.

### 1.3 The Solution Principle

The Service Discovery (SeD) protocol resolves these challenges by introducing an open, decentralized capability signaling layer combined with a factual, evidence-based peer-to-peer attestation system. It establishes a business circular economy for service providers by migrating trust computation from centralized authorities to local client-side verification engines.

---

This is the first draft.

- [SeD-01: Identity Architechture](./SeD-01.md)
- [SeD-02: Capability Signaling Protocol](./SeD-02.md)
- [SeD-03: Evidence-Based Attestation & Web of Trust (WoT)](./SeD-03.md)
- [SeD-04: Network Infrastructure and Spam Mitigation](./SeD-04.md)
- [SeD-05: Revocation Framework](./SeD-05.md)
- [SeD-06: Local Client Evaluation & Trust Inversion](./SeD-06.md)
