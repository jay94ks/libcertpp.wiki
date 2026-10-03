# SRrsig

`#include <certpp/dnssec/records.hpp>` --- `certpp::dnssec`

An RRSIG record's RDATA (RFC 4034 3.1).

The signature covers the RDATA up to but not including the signature field, followed by
the RRset in canonical form. `toSignedPrefix()` produces that first part;
assembling the canonical RRset is the caller's job, since it needs the records themselves
and this library does not model DNS RRsets.

## Fields

- `uint16_t typeCovered` --- The RR type this signature covers.
- `EDnsAlgorithms algorithm` --- The signing algorithm.
- `uint8_t labels` --- The number of labels in the signed name, excluding the root and any wildcard.
- `uint32_t originalTtl` --- The original TTL of the covered RRset.
- `uint32_t expiration` --- Signature expiration, as seconds since the Unix epoch.
- `uint32_t inception` --- Signature inception, as seconds since the Unix epoch.
- `uint16_t keyTag` --- The key tag of the DNSKEY that made this signature.
- `CString signerName` --- The signer's name, in presentation format.
- `CBuffer signature` --- The signature, in the encoding its algorithm defines.

## Methods

### `SRrsig()`

Constructs an empty record.

### `bool fromRdata(const SReadOnlyByteSpan& rdata)`

Parses RRSIG RDATA.

- **`rdata`** --- The RDATA: the eighteen fixed octets, the signer's name in wire format, then the signature.

**Returns:** True on success, false if the RDATA is too short or the signer's name is malformed.

### `bool toRdata(TArray<uint8_t>& out) const`

Serialises this record back to RRSIG RDATA.

- **`out`** --- Receives the RDATA; cleared first.

**Returns:** True on success, false if the signer's name is malformed or the signature is empty.

### `bool toSignedPrefix(TArray<uint8_t>& out) const`

Serialises everything the signature covers from this record -- the RDATA with the
signature field omitted (RFC 4034 3.1.8.1).

This is the first thing fed to the hash when signing or verifying; the canonical
RRset follows it.

- **`out`** --- Receives the prefix; cleared first.

**Returns:** True on success, false if the signer's name is malformed.

## Example

Parses RRSIG RDATA, checks its validity window, and assembles the data the signature covers. toSignedPrefix() writes the eighteen fixed octets followed by the signer's name in canonical wire form -- the RDATA with the signature field omitted -- and the canonical RRset, which this library does not model, is appended to it by the caller.

```cpp
// given: const SReadOnlyByteSpan& rdata, const SReadOnlyByteSpan& canonicalRrset, uint32_t nowUnixSeconds
SRrsig sig;
if (!sig.fromRdata(rdata)) {
    return;                     // too short, or a malformed signer's name
}

if (nowUnixSeconds < sig.inception || nowUnixSeconds > sig.expiration) {
    return;                     // outside the signature's validity window
}

TArray<uint8_t> signedData;
if (!sig.toSignedPrefix(signedData)) {
    return;
}

const size_t prefixBytes = signedData.size();
if (!signedData.resize(prefixBytes + canonicalRrset.size)) {
    return;
}

std::memcpy(signedData.begin() + prefixBytes, canonicalRrset.data, canonicalRrset.size);

// signedData is now what the hash runs over. sig.signature is still in RRSIG's own
// encoding, so it goes through CDnssecKeys::signatureToNative() before verify().
```

---

*Reference generated from [`certpp/dnssec/records.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/dnssec/records.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
