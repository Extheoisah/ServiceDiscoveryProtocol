# SeD-06: Local Client Evaluation & Trust Inversion

SeD enforces a decentralized validation model at the edges of the network. The responsibility of calculating risk is shifted entirely to the client application querying the data layer.

## Reference Graph Traversal Algorithm

When a client application launches a discovery look-up for an unknown target service node in an unfamiliar market, the local client engine MUST execute the following pipeline:

### Phase 1: Structural Cryptographic Vetting

1. Pull matching kind:30078 capability signals from the designated protocol relays.

2. Read the nip05 tag (e.g., `api@service.com`) embedded in the signal.  

3. Make an automated secure HTTPS query to [https://service.com/.well-known/nostr.json](https://service.com/.well-known/nostr.json).

4. Confirm that the key that signed the signal matches the domain record. If verification fails, abort immediately.

5. Identify the Master IPK (_) bound to that domain. This IPK is now used as the target for all reputation parsing.

### Phase 2: Web of Trust Distance Parsing

1. Read the hardcoded database of subjective services (known partners, vetted local legal entities, physically verified counterparties).

2. Fetch all historical attestation entries linking the those anchors to the target's master IPK.

3. Calculate Graph Distance (`N`):

* Map the shortest path from an Anchor Node to the target node.

* If `N = 1` (An anchor directly attests to the target), the target's verified facts are considered highly reliable.

* If `N = 2` (An anchor trusts Peer B; Peer B attests to the target), the information is processed with a proportional risk discount factor.

* If `N = infinity` (The target node is only verified by disconnected clusters containing no structural links to any of your anchor nodes), the target is isolated and flagged as an unverified identity, completely mitigating the impact of self-referential Sybil rings.
