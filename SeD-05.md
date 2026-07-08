# SeD-05: Revocation Framework

In the event of a server breach where an active Operational Private Key (nsec) is compromised by an attacker, the system relies on an immediate authorization update, an IPK-signed revocation notice, and optional relay cleanup to isolate the key and scrub malicious data from the network.

## Step 1: DNS-Level Disavowal (NIP-05 Modification)

The service administrator immediately deletes the compromised OPK from the `nostr.json` map:  

```json
{
  "names": {
    "_": "hex_encoded_master_ipk_pubkey"
  }
}
```

The Result: The moment this file is updated, the compromised key is no longer authorized by the Service's domain. Any downstream client pulling a fake signal signed by that compromised key will query the domain, fail to find the key mapping, and drop the node as unverified.

## Step 2: IPK-Signed Revocation Notice

The service administrator SHOULD publish a revocation notice signed by the Master IPK. This gives clients a durable cryptographic record that the OPK was revoked, independent of relay deletion behavior.

```json
{
  "kind": 30080,
  "pubkey": "<Identity_Public_Key_IPK>",
  "tags": [
    ["protocol", "sed"],
    ["d", "revocation:<Compromised_OPK_Pubkey>"],
    ["p", "<Compromised_OPK_Pubkey>", "revoked_opk"],
    ["revoked_at", "1782691200"],
    ["reason", "operational_key_compromise"]
  ],
  "content": "Operational key revoked after suspected compromise.",
  "sig": "<Identity_Key_Signature>"
}
```

Clients MUST reject capability signals signed by an OPK if they discover a valid revocation notice for that OPK signed by the Service's IPK.

## Step 3: Protocol Scrubbing via NIP-09 Event Deletion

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

Upon receiving this event, compliant protocol relays SHOULD drop the target `kind:30078` capability signal from their indexes, scrubbing the attacker's footprint from the network. Clients MUST NOT treat successful NIP-09 deletion as the source of truth for revocation because relay support is not guaranteed and the compromised OPK may also be controlled by an attacker.
