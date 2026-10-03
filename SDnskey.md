# SDnskey

`#include <certpp/dnssec/records.hpp>` --- `certpp::dnssec`

A DNSKEY record's RDATA (RFC 4034 2.1): sixteen bits of flags, a protocol octet, an
algorithm octet, and the public key in an encoding the algorithm decides.

The public key here is kept in its **DNS** encoding, not converted to a
`crypto::IPublicKey`. That conversion is `CDnssecKeys`' job, and it is kept separate
because the two directions fail for different reasons: RDATA can be well-formed and still
hold a key this library has no algorithm for, and the key tag and the DS digest are both
computed over the raw RDATA regardless of whether the key inside it can be parsed.

## Constants

- `static constexpr uint8_t PROTOCOL_DNSSEC = 3` --- The value RFC 4034 2.1.2 requires in the protocol field.
- `static constexpr uint16_t FLAG_ZONE_KEY = 0x0100` --- Flags bit 7, "Zone Key" (RFC 4034 2.1.1).
- `static constexpr uint16_t FLAG_REVOKED = 0x0080` --- Flags bit 8, "Revoked" (RFC 5011 2.1).
- `static constexpr uint16_t FLAG_SECURE_ENTRY_POINT = 0x0001` --- Flags bit 15, "Secure Entry Point" (RFC 4034 2.1.1, RFC 3757).

## Fields

- `uint16_t flags` --- The flags field, whose individual bits the accessors below name.
- `uint8_t protocol` --- The protocol field, which RFC 4034 2.1.2 fixes at 3; any other value is invalid.
- `EDnsAlgorithms algorithm` --- The algorithm the public key belongs to.
- `CBuffer publicKey` --- The public key, in the DNS encoding its algorithm defines.

## Methods

### `SDnskey()`

Constructs an empty record with the protocol field already set to 3.

### `inline bool isZoneKey() const`

Reports whether the Zone Key flag is set, i.e. whether this key signs zone data at all.

**Returns:** True if the flag is set.

### `inline bool isRevoked() const`

Reports whether the Revoked flag is set (RFC 5011).

**Returns:** True if the flag is set.

### `inline bool isSecureEntryPoint() const`

Reports whether the Secure Entry Point flag is set, which conventionally marks a
key-signing key.

**Returns:** True if the flag is set.

### `bool fromRdata(const SReadOnlyByteSpan& rdata)`

Parses DNSKEY RDATA.

- **`rdata`** --- The RDATA; at least four octets, followed by the public key.

**Returns:** True on success, false if the RDATA is too short or the protocol field is not 3.

### `bool toRdata(TArray<uint8_t>& out) const`

Serialises this record back to DNSKEY RDATA.

- **`out`** --- Receives the RDATA; cleared first.

**Returns:** True on success, false if the public key is empty.

### `bool keyTag(uint16_t& out) const`

Computes this key's key tag (RFC 4034 Appendix B).

The tag is a checksum over the whole RDATA, not an identifier stored anywhere, so it
is derived here rather than held as a field -- holding it would let it disagree with
the key it names.

- **`out`** --- Receives the key tag.

**Returns:** True on success, false if the record cannot be serialised.

## Example

Parses DNSKEY RDATA and derives the key tag an RRSIG refers to it by. The key tag is a checksum over the whole RDATA rather than a stored field, so it is computed on demand and can never disagree with the key it names; the public key stays in its DNS encoding until CDnssecKeys converts it.

```cpp
// given: const SReadOnlyByteSpan& rdata
SDnskey key;
if (!key.fromRdata(rdata)) {
    return;                     // too short, or a protocol field that is not 3
}

if (!key.isZoneKey() || key.isRevoked()) {
    return;                     // not a key that signs zone data (RFC 4034, RFC 5011)
}

uint16_t tag = 0;
if (!key.keyTag(tag)) {
    return;
}

// The flags field is 16 bits big-endian. 257 -- a zone key that is also a secure entry
// point, i.e. the conventional KSK -- is 0x0101 and reads the same either way round, so it
// is 256 that catches a byte-swapped field.
const bool keySigningKey = key.isSecureEntryPoint();

TArray<uint8_t> reencoded;
if (!key.toRdata(reencoded)) {
    return;
}
```

---

*Reference generated from [`certpp/dnssec/records.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/dnssec/records.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
