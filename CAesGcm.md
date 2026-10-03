# CAesGcm

`#include <certpp/crypto/aeads/aesgcm.hpp>` --- `certpp::crypto`

AES-GCM (NIST SP 800-38D), with AES-128/192/256 and a 96-bit IV.

One instance is a keyed context: construct it once per key -- in a transport, once per link
direction -- and call `seal()`/`open()` per record with only the IV changing. The key
schedule and the GHASH subkey are derived once, in `reset()`, and neither operation
allocates, so a per-record cost is the cipher and the hash and nothing else.

**`out` may alias `in`.** Both operations tolerate exact aliasing, which is what lets a
receiver decrypt a record where it already sits in its buffer. For `open()` that needs care
beyond the usual: the tag is computed over the *ciphertext*, so it is verified before a
single plaintext byte is written. A failed `open()` therefore leaves the buffer untouched
rather than half-overwritten with unauthenticated plaintext.

**An IV must never repeat under one key.** GCM is a counter mode, so a repeat reveals the
XOR of two plaintexts; far worse, it leaks enough to recover the GHASH subkey H, after
which tags can be forged at will for *every* message under that key. This is a sharper
cliff than most AEADs have, and SP 800-38D 8.3's limits (a deterministic construction, and
at most 2^32 invocations per key where the IV is random) exist because of it. The IV is the
caller's to manage; a counter is the usual answer.

**Only a 96-bit IV is accepted.** SP 800-38D allows any length, but anything other than 96
bits derives the initial counter block by running the IV through GHASH instead of using it
directly -- a second code path, with its own way to be subtly wrong, that no caller of this
library needs: IKEv2 (RFC 4106/5282), TLS and SSH all use exactly 96 bits, and 96 bits is
the length SP 800-38D 8.2 itself recommends.

Details of SP 800-38D 7.1 that are easy to get wrong and that a round-trip cannot see,
since each is self-consistent:

- the payload is encrypted from **counter block J0 + 1**, because J0 itself is spent on the
  tag's mask -- with a 96-bit IV, J0 = IV || 0^31 || 1, so the first payload block uses
  IV || 0^31 || 2;
- GHASH covers `A || pad(A) || C || pad(C) || [len(A)]_64 || [len(C)]_64`, where the two
  lengths are in **bits**, not bytes, and **big-endian**, not little-endian (which is what
  ChaCha20-Poly1305 uses in the same position);
- GHASH's field is bit-reflected, so a GF(2^128) multiply written to the usual
  polynomial-basis convention is self-consistent and not GHASH;
- the hash is over the ciphertext, not the plaintext (encrypt-then-MAC).

## Constants

- `static constexpr size_t KEY_BYTES_128 = 16` --- AES-128's key length in bytes.
- `static constexpr size_t KEY_BYTES_192 = 24` --- AES-192's key length in bytes.
- `static constexpr size_t KEY_BYTES_256 = 32` --- AES-256's key length in bytes.
- `static constexpr size_t IV_BYTES = 12` --- IV length in bytes (96 bits); see this class's note on why it is the only one.
- `static constexpr size_t BLOCK_BYTES = 16` --- The cipher's block length in bytes, which is also GHASH's.
- `static constexpr size_t TAG_BYTES = 16` --- The full authentication tag length in bytes, and the default.
- `static constexpr size_t MIN_TAG_BYTES = 12` --- The shortest tag accepted, in bytes (96 bits). SP 800-38D 5.2.1.2 permits 128, 120, 112, 104 and 96 bits -- which is every length from this to TAG_BYTES -- and nothing shorter outside the narrow, application-specific exceptions of its Appendix C. A truncated tag is the same tag with its tail dropped, so a shorter one is weaker by exactly the bits it gives up: the forgery probability per attempt rises to 2^-t.
- `static constexpr uint64_t MAX_PAYLOAD_BYTES = (uint64_t(1) << 36) - 32` --- The longest plaintext one invocation may cover, in bytes: SP 800-38D 5.2.1.1 caps the ciphertext at 2^39 - 256 bits, because beyond it the counter would wrap around and repeat keystream within a single message.

## Methods

### `CAesGcm()`

Constructs an unkeyed context; call reset() before use.

### `~CAesGcm()`

Destructor; clears the key schedule and the GHASH subkey.

### `CAesGcm(const CAesGcm&) = delete`

### `CAesGcm& operator=(const CAesGcm&) = delete`

### `bool reset(const SReadOnlyByteSpan& key)`

Keys this context, expanding the key schedule and deriving the GHASH subkey. May be
called again to re-key.

- **`key`** --- Exactly KEY_BYTES_128, KEY_BYTES_192 or KEY_BYTES_256 bytes.

**Returns:** true on success; false if the key is not one of those three lengths, in which case the context is left unkeyed.

### `bool keyed() const`

**Returns:** true if this context holds a key.

### `size_t keyBytes() const`

**Returns:** The length in bytes of the key this context holds, or 0 if it is unkeyed.

### `bool seal( const SReadOnlyByteSpan& iv, const SReadOnlyByteSpan& aad, const SReadOnlyByteSpan& in, const SByteSpan& out, const SByteSpan& tag ) const`

Encrypts and authenticates.

- **`iv`** --- Exactly IV_BYTES; must not repeat under this key.
- **`aad`** --- Additional data to authenticate but not encrypt; may be empty.
- **`in`** --- The plaintext; may be empty, and at most MAX_PAYLOAD_BYTES long.
- **`out`** --- Receives the ciphertext; exactly in.size bytes, and may alias in.
- **`tag`** --- Receives the tag; between MIN_TAG_BYTES and TAG_BYTES bytes, and normally TAG_BYTES.

**Returns:** true on success; false on a size mismatch or if the context is unkeyed.

### `bool open( const SReadOnlyByteSpan& iv, const SReadOnlyByteSpan& aad, const SReadOnlyByteSpan& in, const SReadOnlyByteSpan& tag, const SByteSpan& out ) const`

Verifies and decrypts.

The tag is checked first, in time that depends only on its length, and the plaintext is
written only if it matches -- so a false return leaves `out` untouched even when it
aliases `in`. Comparing the tag with `memcmp` instead would leak how much of a forged
tag was correct, which is enough to construct one byte by byte.

The caller must decide the tag length rather than infer it from the record, and pass a
`tag` of exactly that length: letting an attacker choose it would let them pick the
shortest one accepted, which is a forgery probability they control.

- **`iv`** --- Exactly IV_BYTES.
- **`aad`** --- The additional data the sender authenticated; may be empty.
- **`in`** --- The ciphertext.
- **`tag`** --- The tag to verify, between MIN_TAG_BYTES and TAG_BYTES bytes.
- **`out`** --- Receives the plaintext; exactly in.size bytes, and may alias in.

**Returns:** true if the tag verified and the plaintext was written; false otherwise, with out left unmodified.

### `bool deriveSubkey(const SByteSpan& out) const`

Copies out the GHASH subkey H = E_K(0^128) (SP 800-38D 7.1 step 1).

Exposed because the GCM specification publishes H for each of its test cases, and it is
the one intermediate value that tells a reader whether a mismatch is in the block
cipher or in the hash. A caller using the AEAD has no reason to need it -- and should
treat it as key material if it takes it, since H is what an IV repeat leaks and what
forging a tag requires.

- **`out`** --- Exactly BLOCK_BYTES.

**Returns:** true on success; false if out is the wrong size or the context is unkeyed.

## Example

Keys one context per key and seals a record in place. Watch the argument order: seal() takes (iv, aad, in, out, tag) while open() takes (iv, aad, in, tag, out) -- the tag and the output trade places, and both calls compile either way round.

```cpp
// given: const SReadOnlyByteSpan& key, const SReadOnlyByteSpan& aad, const SByteSpan& record
crypto::CAesGcm gcm;
if (!gcm.reset(key)) {
    return; // the key must be 16, 24 or 32 bytes
}

uint8_t iv[crypto::CAesGcm::IV_BYTES];
SByteSpan ivSpan(iv, sizeof(iv));
if (crypto::CRng::fill(ivSpan) != ERET_OK) {
    return;
}

uint8_t tag[crypto::CAesGcm::TAG_BYTES];
SByteSpan tagSpan(tag, sizeof(tag));

// out may alias in exactly, which is what lets a record be encrypted where it already sits.
if (!gcm.seal(ivSpan, aad, record, record, tagSpan)) {
    return;
}

// record now holds the ciphertext; send iv, record and tag together.
```

---

*Reference generated from [`certpp/crypto/aeads/aesgcm.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/aeads/aesgcm.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
