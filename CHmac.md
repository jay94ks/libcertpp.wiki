# CHmac

`#include <certpp/crypto/hmac.hpp>` --- `certpp::crypto`

HMAC (RFC 2104), keyed-hash message authentication over any of this library's fixed-output
hashers.

`H((K ^ opad) || H((K ^ ipad) || text))`, where the key is hashed down if it is longer than
the hash's block size and zero-padded up if shorter. Not an `IHasher`: HMAC is keyed, and
`IHasher::create()` has nowhere to put a key.

The streaming shape mirrors `IHasher` -- `reset()` to key it, `push()` as often as needed,
`finish()` for the tag -- and re-keying an existing instance reuses the underlying hasher
rather than allocating a new one, so a loop like HKDF's expand does not allocate per block.

**Compare tags with `verify()`, not `finish()` plus `memcmp`.** A MAC comparison that
stops at the first differing byte leaks how long a prefix the attacker guessed correctly,
which is enough to forge a tag a byte at a time. `verify()` goes through
`CSecure::equalsMask`.

SHAKE128/SHAKE256 are rejected: they are XOFs with a caller-chosen output length, and RFC
2104 is defined over a fixed-output hash. SHA3-256 and SHA3-512 are accepted, using their
sponge rate as the block size -- though for SHA-3, KMAC (SP 800-185) is the construction
NIST actually recommends, and HMAC-SHA3 exists here only for completeness.

BLAKE2s is accepted too, at its own 64-byte block -- but note that BLAKE2 has a *native*
keyed mode (`CBlake2sMac`, crypto/blake2smac.hpp) which is a different function from HMAC
over the same hash, and protocols differ about which one they mean. WireGuard, for one, uses
both: HMAC-BLAKE2s for its HKDF, the native keyed mode for its `MAC()`.

The block sizes live in this class rather than on `IHasher`, which exposes only
`byteWidth()`. That is a deliberate trade: adding the block size to `IHasher` would mean
changing its constructor and every one of its implementations, and HMAC is currently
the only thing that needs it. The cost is that a hasher added later is simply unsupported
here until someone extends `blockBytesOf()` -- which fails loudly at `reset()` rather than
silently computing a wrong tag. If a second consumer ever needs the block size, it should
move onto `IHasher` instead of being duplicated.

## Constants

- `static constexpr size_t MAX_BLOCK_BYTES = 136` --- The largest block size any supported hash uses: SHA3-256's 136-byte rate.

## Methods

### `CHmac()`

Constructs an unkeyed instance; call reset() before pushing anything.

### `~CHmac()`

Destructor; clears the padded key.

### `CHmac(const CHmac&) = delete`

### `CHmac& operator=(const CHmac&) = delete`

### `static size_t blockBytesOf(EHashers hasherType)`

The block size RFC 2104 uses for a given hash, in bytes.

- **`hasherType`** --- The hash algorithm.

**Returns:** 64 for MD4/MD5/SHA-1/SHA-224/SHA-256, BLAKE2s and both Streebog lengths, 128 for SHA-384/SHA-512, the sponge rate for SHA3-256 (136) and SHA3-512 (72), and 0 for anything HMAC is not defined over.

### `ERetCode reset(EHashers hasherType, const SReadOnlyByteSpan& key)`

Keys this instance and starts a fresh message. May be called repeatedly; the
underlying hasher is reused when the algorithm is unchanged.

- **`hasherType`** --- The hash to run HMAC over.
- **`key`** --- The key; any length, including empty.

**Returns:** ERET_OK on success; ERET_NOTSUP if HMAC is not defined over hasherType; another ERetCode on failure.

### `size_t byteWidth() const`

**Returns:** The tag length in bytes, which is the hash's own output length; 0 before reset() has succeeded.

### `size_t push(const SReadOnlyByteSpan& buf)`

Absorbs message bytes.

- **`buf`** --- The data to authenticate.

**Returns:** The number of bytes absorbed; 0 if this instance is not keyed.

### `bool finish(const SByteSpan& out)`

Finalizes and writes the tag.

Like `IHasher::finish()` this is a query -- it works on a copy of the state, so it may
be called more than once and absorption can continue afterwards.

- **`out`** --- Exactly byteWidth() bytes.

**Returns:** true on success.

### `static ERetCode compute( EHashers hasherType, const SReadOnlyByteSpan& key, const SReadOnlyByteSpan& message, const SByteSpan& out )`

One-shot HMAC.

- **`hasherType`** --- The hash to run HMAC over.
- **`key`** --- The key.
- **`message`** --- The message.
- **`out`** --- Exactly the hash's output length.

**Returns:** ERET_OK on success.

### `static bool verify( EHashers hasherType, const SReadOnlyByteSpan& key, const SReadOnlyByteSpan& message, const SReadOnlyByteSpan& tag )`

One-shot HMAC verification, comparing in time that depends only on the tag's length.

This is the entry point to use when checking a received tag; see this class's doc
comment for why a `memcmp` there is a forgery oracle.

- **`hasherType`** --- The hash to run HMAC over.
- **`key`** --- The key.
- **`message`** --- The message.
- **`tag`** --- The tag to check; may be shorter than the full output, in which case only that many leading bytes are compared (RFC 2104 4's truncation).

**Returns:** true if the tag matches.

## Example

Checks a received tag with verify(), which compares in time that depends only on the tag's length. finish() plus memcmp is a forgery oracle: it leaks how long a prefix the attacker guessed right, which is enough to build a valid tag one byte at a time.

```cpp
// given: const SReadOnlyByteSpan& key, const SReadOnlyByteSpan& message, const SReadOnlyByteSpan& receivedTag
if (!crypto::CHmac::verify(crypto::EHASH_SHA256, key, message, receivedTag)) {
    return; // forged, truncated to a length you did not expect, or the wrong key
}

// Producing a tag of our own: reset() keys it, push() per chunk, finish() for the tag.
crypto::CHmac hmac;
if (hmac.reset(crypto::EHASH_SHA256, key) != ERET_OK) {
    return; // ERET_NOTSUP for SHAKE128/SHAKE256, which RFC 2104 is not defined over
}

hmac.push(message);

uint8_t tag[crypto::CHmac::MAX_BLOCK_BYTES];
SByteSpan out(tag, hmac.byteWidth());
if (!hmac.finish(out)) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/hmac.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hmac.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
