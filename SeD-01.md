# SeD-01: Identity Architecture

To ensure sovereign operations and long-term reputation preservation under routine maintenance or security compromises, SeD forces a strict separation between a Service’s permanent entity identity and its live operational infrastructure.

## 1.0 Key Framework

Every Service MUST maintain two distinct cryptographic keypairs using the `secp256k1` curve:

1. **Master Identity Key (Identity Public Key - IPK):** A highly secured keypair representing the permanent public identity of the business. All historical reputation, peer attestations, and external evaluations attach permanently to this key.
2. **Operational Key (Operational Public Key - OPK):** A short-lived, hot keypair utilized by automated server environments to sign live capability signals and heartbeat events.

### IPK vs. OPK

1. The Identity Public Key (IPK) — This is the Master public key. It is the primary Nostr npub representing the business entity. It should be secured with the same protection as a private key. If the IPK gets compromised, the Service' identity is at risk of losing its attestations and credibility. Its role is to collect peer-to-peer Attestations. When another service reviews or vouches for a Service, they target this master IPK.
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

## 1.2 Revocation

In the event of a server breach where an active Operational Private Key (nsec) is compromised by an attacker, the service should follow [SeD-05](./SeD-05.md) for a revocation event.
