# SeD-05: Revocation Framework

In the event of a server breach where an active Operational Private Key (nsec) is compromised by an attacker, the system relies on an immediate, double-layered protocol firewall to isolate the key and scrub malicious data from the network.

## Step 1: DNS-Level Disavowal (NIP-05 Modification)

The service administrator immediately deletes the compromised OPK from the `nostr.json` map:  

```json
{
  "names": {
    "_": "hex_encoded_master_ipk_pubkey"
    // The compromised entry has been deleted entirely
  }
}
```

The Result: The moment this file is updated, the compromised key is dead to the network. Any downstream client pulling a fake signal signed by that compromised key will query the domain, fail to find the key mapping, and instantly drop the node as unverified.  

## Step 2: Protocol Scrubbing via NIP-09 Event Deletion

To clean up any malicious or stale capability signals already sitting on the Nostr relays, the service administrator uses the operational key itself to sign and broadcast a [NIP-09 kind:5](https://github.com/nostr-protocol/nips/blob/master/09.md) deletion request:  

```json
{
  "kind": 5,
  "pubkey": "<Compromised_OPK_Pubkey>",
  "tags": [
    ["a", "30078:<Compromised_OPK_Pubkey>:capability-signal"]
  ],
  "content": "Security breach containment. Purging compromised operational states.",
  "sig": "<Signature>"
}
```

Upon receiving this event, compliant protocol relays MUST immediately drop the target `kind:30078` capability signal from their indexes, scrubbing the attacker's footprint from the network.
