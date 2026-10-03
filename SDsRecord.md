# SDsRecord

`#include <certpp/dnssec/records.hpp>` --- `certpp::dnssec`

A DS record's RDATA (RFC 4034 5.1): the key tag and algorithm of the DNSKEY it points at,
the digest algorithm, and the digest itself.

## Fields

- `uint16_t keyTag` --- The key tag of the DNSKEY this record points at.
- `EDnsAlgorithms algorithm` --- The algorithm of the DNSKEY this record points at.
- `EDnsDigests digestType` --- The algorithm the digest was computed with.
- `CBuffer digest` --- The digest itself.

## Methods

### `SDsRecord()`

Constructs an empty record.

### `bool fromRdata(const SReadOnlyByteSpan& rdata)`

Parses DS RDATA.

- **`rdata`** --- The RDATA; at least four octets, followed by the digest.

**Returns:** True on success, false if the RDATA is too short or the digest length does not match the digest algorithm.

### `bool toRdata(TArray<uint8_t>& out) const`

Serialises this record back to DS RDATA.

- **`out`** --- Receives the RDATA; cleared first.

**Returns:** True on success, false if the digest is empty.

### `static bool fromDnskey( const CString& owner, const SDnskey& key, EDnsDigests digestType, SDsRecord& out )`

Builds the DS record for a DNSKEY (RFC 4034 5.1.4).

The digest is taken over the key's canonical owner name followed by its DNSKEY RDATA,
which is why the owner name has to be passed in: it is not part of the RDATA, and a
digest computed without it -- or over an unfolded name -- disagrees with every
published DS.

- **`owner`** --- The DNSKEY's owner name, in presentation format.
- **`key`** --- The DNSKEY.
- **`digestType`** --- The digest algorithm to use.
- **`out`** --- Receives the DS record.

**Returns:** True on success, false if the owner name or key is malformed, or the digest algorithm is one this library has no hash for.

### `bool matches(const CString& owner, const SDnskey& key) const`

Reports whether this DS record vouches for a given DNSKEY, recomputing the digest and
comparing it in constant time.

- **`owner`** --- The DNSKEY's owner name, in presentation format.
- **`key`** --- The DNSKEY to check.

**Returns:** True if the key tag, algorithm, digest algorithm and digest all agree.

## Example

Checks a DS record published by the parent zone against the DNSKEY it should vouch for, then builds the DS the child zone would submit. matches() recomputes the digest and compares it in constant time, so never pull .digest out and memcmp it; the owner name has to be passed in because the digest covers the canonical owner name followed by the DNSKEY RDATA, and the RDATA alone does not carry it.

```cpp
// given: const CString& owner, const SDnskey& key, const SReadOnlyByteSpan& dsRdata
SDsRecord published;
if (!published.fromRdata(dsRdata)) {
    return false;               // too short, or a digest length its digest type disallows
}

if (!published.matches(owner, key)) {
    return false;               // key tag, algorithm, digest type or digest disagrees
}

SDsRecord mine;
if (!SDsRecord::fromDnskey(owner, key, EDNSDIG_SHA256, mine)) {
    return false;
}

TArray<uint8_t> rdata;
if (!mine.toRdata(rdata)) {
    return false;
}

return true;                    // rdata holds the DS RDATA to hand to the parent zone
```

---

*Reference generated from [`certpp/dnssec/records.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/dnssec/records.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
