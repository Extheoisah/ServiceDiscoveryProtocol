# SeD-04: Network Infrastructure & Spam Mitigation

## 4.1 Transport Agnosticism

SeD isolates its structural syntax rules from the underlying transport pipe. While the default reference deployment executes over public, globally accessible Nostr Relays, any compliance infrastructure suite MAY transport these identical payloads across Alternative Distributed Systems:

* Formatted within a localized Distributed Hash Table (DHT).
* Transported directly inside a closed Federated Gossip Channel.

### 4.2 Relay-Level Spam Economics

To guarantee high availability and protect network nodes from massive Sybil-generation cascades (malicious bots broadcasting billions of fake capability signals), data relays hosting SeD schemas MUST configure at least one of the following admission rules:

* **Computational Sieve (Proof-of-Work):** Relays can require incoming `kind:30078` events to contain a specific difficulty hash prefix ([NIP-13 PoW](https://github.com/nostr-protocol/nips/blob/master/13.md)), forcing spammers to burn non-trivial hardware compute cycles.
* **Economic Sieve (Lightning micro-payments):** Specialized B2B discovery relays can require a small Lightning network payment (via an embedded `bolt11` or dynamic invoice payload) to host or renew a capability signal on their indexer for a given epoch.

### 4.3 Liveness Filtering

Every capability signal MUST carry a valid `expiration` tag. Client UI dashboards querying the discovery layer MUST run an internal validation sweep:

```bash
If (Current Time > Expiration Timestamp) Then
    Mark Node Offline or Filter from Active Routing Tables
End If

```

If a service provider fails to fire their heartbeat signal and allows the expiration boundary to lapse, it is dynamically hidden from routing tables without requiring explicit global state deletions.
