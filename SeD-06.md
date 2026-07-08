# SeD-06: Local Client Evaluation & Trust Inversion

SeD enforces a decentralized validation model at the edges of the network. The responsibility of calculating risk is shifted entirely to the client application querying the data layer.

## Reference Graph Traversal Algorithm

When a client application launches a discovery look-up for an unknown target service node in an unfamiliar market, the local client engine MUST execute the following pipeline:

### Phase 1: Structural Verification

Structural verification answers: "Is this capability signal valid protocol data?"

1. Pull matching `kind:30078` capability signals from the designated protocol relays.

2. Verify the event signature against the event `pubkey`.

3. Confirm that the `expiration` tag exists and has not lapsed.

4. Read the `nip05` tag (e.g., `api@service.com`) embedded in the signal.

5. Make an automated secure HTTPS query to [https://service.com/.well-known/nostr.json](https://service.com/.well-known/nostr.json).

6. Confirm that the key that signed the signal matches the OPK listed in the domain record. If verification fails, abort immediately.

7. Identify the Master IPK (`_`) bound to that domain. This IPK is now used as the target for all reputation parsing.

### Phase 2: Trust Evaluation

Trust evaluation answers: "Do my trusted references provide enough evidence to use this provider?"

1. Read the client's local anchor set. Anchors are subjective trusted services, such as known partners, vetted local legal entities, or physically verified counterparties.

2. Fetch current `kind:30079` attestation events that target the candidate Service's IPK.

3. For each `attester + subject + type` tuple, keep only the newest valid attestation according to the deterministic `d` tag defined in [SeD-03](./SeD-03.md).

4. Filter attestations by relevance to the requested corridor, rail, currency, interaction type, freshness, and capacity tier.

5. Calculate graph distance (`N`) from the client's anchors to the candidate IPK:

* If `N = 1` (an anchor directly attests to the target), the attested facts are considered highly reliable.

* If `N = 2` (an anchor attests to Peer B, and Peer B attests to the target), the information MAY be used with a proportional risk discount.

* If `N > 2`, the information SHOULD be treated as informational unless the client explicitly allows deeper trust paths.

* If `N = infinity` (the target node is only verified by disconnected clusters containing no structural links to the client's anchor nodes), the target is isolated and flagged as an unverified identity, mitigating the impact of self-referential Sybil rings.

### Phase 3: Conflict and Freshness Handling

Clients MUST apply the following minimum rules:

* Expired capability signals MUST be rejected before trust evaluation begins.

* Stale attestations SHOULD be ignored or heavily discounted. Clients MAY define freshness windows per interaction type.

* A dispute from a direct anchor SHOULD override positive indirect attestations until externally resolved.

* Conflicting attestations from equal-distance anchors SHOULD be surfaced to the user instead of collapsed into a single numeric score.

* Private or encrypted attestations MAY contribute to trust only when the client can decrypt and authenticate them.

* Disconnected positive clusters MUST NOT make a target trusted by themselves.
