# SeD-01: Identity Architecture

To ensure sovereign operations and long-term reputation preservation under routine maintenance or security compromises, SeD separates a Service's permanent entity identity from its live operational infrastructure.

## 1.0 Key Framework

Every Service MUST maintain two distinct cryptographic keypairs using the `secp256k1` curve:

1. **Master Identity Key (Identity Public Key - IPK):** A highly secured keypair representing the permanent public identity of the service. All historical reputation, peer attestations, and external evaluations attach permanently to this key.
2. **Operational Key (Operational Public Key - OPK):** A short-lived, hot keypair utilized by automated server environments to sign live capability signals and heartbeat events.

### IPK vs. OPK

1. The Identity Public Key (IPK) — This is the Master public key. It is the primary Nostr npub representing the Service. It should be secured with the same protection as a private key. If the IPK gets compromised, the Service's identity is at risk of losing its attestations and credibility. Its role is to collect peer-to-peer Attestations. When another service reviews or vouches for a Service, they target this master IPK.
2. The Operational Public Key (OPK) — This is the hot or operational public key. This is a separate, secondary Nostr npub generated specifically for an automated server or API node. It signs the automated Capability Signals and liveness heartbeats sent to the relays every few days.

## 1.1 Identity Verification via NIP-05

Instead of embedding cryptographic permission tokens inside network events, identity verification is offloaded to a service's secure real-world domain using a standard [Nostr NIP-05](https://github.com/nostr-protocol/nips/blob/master/05.md) configuration.

Every service provider MUST host a static JSON file on their official web domain at exactly this location: `https://<domain.com>/.well-known/nostr.json`. The file maps the human-readable brand identifier to the active public keys:

```json
{
  "names": {
    "_": "hex_encoded_master_ipk_pubkey",
    "api": "hex_encoded_hot_unified_opk_pubkey"
  }
}
```

- The root identifier (`_`) MUST point to the Master IPK representing the service (or corporate entity).

- Active API endpoints (api) map to the operational keys (OPKs) handling active network messaging.

## 1.2 OPK Authorization Rules

In this version of SeD, NIP-05 is the canonical authorization mechanism between the IPK and the OPK. A capability signal signed by an OPK is valid only if the OPK is currently listed in the service's `nostr.json` record.

Clients MUST apply the following rules:

1. Read the `nip05` tag from the capability signal, such as `api@service.com`.
2. Fetch `https://service.com/.well-known/nostr.json`.
3. Confirm that the NIP-05 name referenced by the signal maps to the public key that signed the signal.
4. Read the root `_` entry from the same NIP-05 record and treat it as the Service's IPK.
5. Reject the capability signal if the OPK is absent, mismatched, expired, or bound to a different IPK than expected.

The OPK MUST NOT be treated as the Service's durable reputation identity. It is only an authorized signer for short-lived operational state.

## 1.3 OPK Rotation

Services MAY rotate OPKs at any time by updating their NIP-05 record.

To rotate an OPK:

1. Generate a new OPK.
2. Update `nostr.json` so the active API name maps to the new OPK.
3. Publish new capability signals signed by the new OPK.
4. Allow old capability signals to expire through their `expiration` tags.

Clients MUST re-check NIP-05 before trusting a capability signal. A previously valid OPK becomes unauthorized as soon as it no longer matches the current NIP-05 record.

## 1.4 Revocation

In the event of a server breach where an active Operational Private Key (nsec) is compromised by an attacker, the service should follow [SeD-05](./SeD-05.md) for revocation.
