# SeD-03: Evidence-Based Attestation & Web of Trust (WoT)

To circumvent systemic gaming, collusion rings, and artificial metric inflation, SeD completely rejects numeric scoring algorithms, star ratings, and global reputation weights. It enforces an **Evidence-Based Attestation Model** where clients download raw historical peer interactions and interpret the trust vector locally.

## 3.1 Interaction Typology

Attestations are categorized into distinct operational verticals. Every attestation MUST declare the scope of interaction using the `type` tag:

* `type:liquidity` – Fiat/Bitcoin on-and-off ramps, cash-in/cash-out, float provisioning.
* `type:settlement` – Wholesale clearing across jurisdictions, multi-currency balance squaring.
* `type:integration` – Core software performance, API uptime, webhook correctness.
* `type:custody` – Joint multi-signature escrow, short-term holding patterns.

## 3.2 Standardization of Fact Tiers

To preserve corporate transaction privacy and mask business-sensitive volume figures from automated network scrapers, transaction parameters are structured into coarse buckets:

### Volume Buckets

* `tier_1`: Retail / Micro (< $500 USD equivalent)
* `tier_2`: Mid-Market ($500 – $5,000 USD equivalent)
* `tier_3`: Commercial ($5,000 – $50,000 USD equivalent)
* `tier_4`: Enterprise (> $50,000 USD equivalent)

### Compliance & Performance Indicators

* `sla_compliance: target_met` – Interaction successfully concluded within agreed operational limits.
* `sla_compliance: target_missed` – Counterparty failed to fulfill structural API or settlement SLAs.

## 3.3 Target Anchoring & Update Semantics

Attestations MUST target the service’s Master IPK, not their transient operational keys.

Attestations represent the attester's current public posture toward a subject for a specific interaction type. To make updates deterministic, SeD attestations MUST use parameterized replaceable events in the application-specific Nostr range. The current attestation event kind is `30079`.

Each attestation MUST include a deterministic `d` tag in the following format:

```text
attestation:<subject_ipk>:<type>
```

This creates one active attestation per `attester IPK + subject IPK + interaction type`. When the same attester publishes a newer event with the same `d` tag, clients MUST treat the newer event as replacing the older posture.

## 3.4 Event Structure

Attestations are current-state relationship records. Clients MAY archive older versions for audit purposes, but trust evaluation MUST use the latest valid attestation for each `attester + subject + type` tuple.

```json
{
  "id": "a84d2b1e...",
  "pubkey": "<service_A_identity_public_key>",
  "created_at": 1782695000,
  "kind": 30079,
  "tags": [
    ["protocol", "sed"],
    ["d", "attestation:<service_B_identity_public_key>:liquidity"],
    ["p", "<service_B_identity_public_key>", "subject"],
    ["type", "liquidity"],
    ["relationship_start", "1688040000"],
    ["last_active", "1782691200"],
    ["verified_rail", "m-pesa"],
    ["highest_volume_tier", "tier_3"],
    ["sla_compliance", "target_met"]
  ],
  "content": "",
  "sig": "<service_A_Signature>"
}

```

## 3.5 Negative Signals and Dispute Framework

* **Attestation Updates:** If a long-term business relationship changes, a counterparty updates their public posture by publishing a new `kind:30079` attestation with the same `d` tag. The newest valid event replaces the older posture for client evaluation.
* **Malicious Behavior Disputes:** If an actor commits flat-out fraud, any participant MAY issue an explicit dispute tag: `["dispute", "malicious_actor"]`. This flag warns downstream graph parsers to isolate the target node immediately pending external verification.

Clients MUST treat disputes from their own anchor nodes as higher priority than positive indirect attestations. Disputes from disconnected or unknown nodes SHOULD be displayed as unverified claims rather than automatically trusted.

## 3.6 Private Attestations

For enterprises forbidden by compliance or competitive constraints from broadcasting their corporate relationships publicly, attestations MAY be encrypted.

* **Mechanism:** The attesting node utilizes asymmetric shared secret computation ([NIP-44](https://github.com/nostr-protocol/nips/blob/master/44.md) authenticated encryption) based on a Diffie-Hellman key exchange.
* **Implementation:** The event's `content` payload becomes an unreadable encrypted cipher, while the target tags (`p`) can be restricted or blinded. Only members belonging to a pre-shared private keyspace (a consortium network of specific service providers) can decrypt and evaluate these edges in their local Web of Trust calculations.
