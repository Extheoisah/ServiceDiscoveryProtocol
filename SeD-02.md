# SeD-02: Capability Signaling Protocol

Capability signals inform the network of a provider's operational presence, available financial rails, and programmatic access endpoints.

## 2.1 Transport Primitive

Signals MUST be formatted as Nostr **Parameterized Replaceable Events** [(`kind:30078`)](https://github.com/nostr-protocol/nips/blob/master/78.md). Using a unique application identifier string guarantees that relays only store a provider’s *most recent operational state*, eliminating historical data bloat.

Capability signals MUST be signed by the Service's currently authorized OPK. Clients MUST verify that OPK through the NIP-05 authorization flow defined in [SeD-01](./SeD-01.md) before using any advertised capability data.

## 2.2 Standardized Tag Schema

Every capability event MUST populate the following tag array. Unrecognized tags MUST be ignored by older clients to preserve forward compatibility.

| Tag Key | Arity | Definition | Example Value |
| --- | --- | --- | --- |
| `["protocol", "sed"]` | Exactly 1 | Identifies the payload as part of the Service Discovery Protocol layer. | `["protocol", "sed"]` |
| `["d", "<string>"]` | Exactly 1 | The unique identifier string making the event replaceable – `"capability-signal"`. | `["d", "capability-signal"]` |
| `["nip05", "<string>"]` | Exactly 1 | The human-readable identifier that clients must query to verify this key's legitimacy. | `["nip05", "api@service.com"]` |
| `["region", "<ISO-2>"]` | 1 or More | ISO 3166-1 alpha-2 country code where the service guarantees execution. | `["region", "NG"]` |
| `["currency", "<ISO-3>"]` | 1 or More | ISO 4217 fiat currency code or standard ticker for digital assets. | `["currency", "NGN"]` |
| `["rail", "<string>"]` | 1 or More | The payment infrastructure used for localized distribution. | `["rail", "bank"]` |
| `["capacity_tier", "X"]` | Exactly 1 | The maximum transaction tier the service currently can absorb safely. | `["capacity_tier", "tier_3"]` |
| `["expiration", "<unix>"]` | Exactly 1 | The expiration UNIX timestamp (TTL) for this signal. Max 7 days out. | `["expiration", "1783313600"]` |
| `["endpoint", "<url>", "<port>"]` | Exactly 1 | The absolute network interface address for off-chain API execution. | `["endpoint", "https://api.service.com", "443"]` |

## 2.3 Complete Signal Payload Example

```json
{
  "id": "7f09a32c...",
  "pubkey": "<Operational_Public_Key_OPK>",
  "created_at": 1782691200,
  "kind": 30078,
  "tags": [
    ["protocol", "sed"],
    ["d", "capability-signal"],
    ["nip05", "api@service.com"],
    ["region", "TZ"],
    ["currency", "TZS"],
    ["rail", "m-pesa"],
    ["rail", "bank_transfer"],
    ["capacity_tier", "tier_3"],
    ["expiration", "1783313600"],
    ["endpoint", "https://api.tando.co", "443"]
  ],
  "content": "Operational SLA window: 06:00 to 22:00 EAT.",
  "sig": "<Operational_Signature>"
}

```

The signal intentionally does not include a delegation tag in this version of the protocol. The OPK is authorized by the Service's NIP-05 record, while reputation and attestations are resolved against the IPK found in the same record.
