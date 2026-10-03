# CPoly1305

`#include <certpp/crypto/poly1305.hpp>` --- `certpp::crypto`

Poly1305 (RFC 8439 2.5), the one-time authenticator ChaCha20-Poly1305 is built on.

**The key must never be reused.** This is not advice, it is the security model: Poly1305
is a *one-time* MAC, and two messages authenticated under one key let an attacker solve
for `r` and then forge tags at will. ChaCha20-Poly1305 satisfies that by deriving a fresh
key per nonce from the cipher itself (RFC 8439 2.6), which is why this class is rarely the
right thing to call directly -- reach for `ChaCha20Poly1305` unless you are implementing
something that already guarantees key uniqueness.

It is not a general-purpose MAC, and deliberately does not implement any shared MAC
interface alongside HMAC: HMAC is keyed and reusable, this is neither, and letting the two
be swapped behind one interface would make that catastrophic difference invisible at the
call site.

The construction is a polynomial evaluated modulo 2^130 - 5. The key splits into `r` (the
evaluation point, with 22 bits cleared -- the "clamping" in RFC 8439 2.5) and `s` (added
at the end). Each 16-byte message block is read little-endian with a 1 bit appended above
it, so a block of zeros still advances the accumulator and trailing zeros are not
ignorable.

## Constants

- `static constexpr size_t KEY_BYTES = 32` --- Key length in bytes: 16 for r, 16 for s.
- `static constexpr size_t TAG_BYTES = 16` --- Tag length in bytes.
- `static constexpr size_t BLOCK_BYTES = 16` --- Message block length in bytes.

## Methods

### `CPoly1305()`

Constructs an unkeyed instance; call reset() before pushing anything.

### `~CPoly1305()`

Destructor; clears the key and accumulator.

### `CPoly1305(const CPoly1305&) = delete`

### `CPoly1305& operator=(const CPoly1305&) = delete`

### `bool reset(const SReadOnlyByteSpan& key)`

Keys this instance and starts a fresh message.

- **`key`** --- Exactly KEY_BYTES; must not have been used for any other message.

**Returns:** true on success; false if the key is the wrong size.

### `size_t push(const SReadOnlyByteSpan& buf)`

Absorbs message bytes. May be called with any lengths; blocks are buffered internally.

- **`buf`** --- The data to authenticate.

**Returns:** The number of bytes absorbed; 0 if this instance is not keyed.

### `bool padToBlock()`

Pads the message to a 16-byte boundary with zeros, as RFC 8439 2.8's `pad16` does
between the AEAD's fields.

This exists because the AEAD's MAC input is four concatenated fields, two of which are
zero-padded to a block boundary -- and the padding is *not* equivalent to pushing the
zeros as message bytes once a partial block is already buffered, since it closes the
current block rather than extending it.

**Returns:** true on success.

### `bool finish(const SByteSpan& out)`

Finalizes and writes the tag. Unlike `IHasher::finish()` this consumes the state: the
instance must be re-keyed before another message.

- **`out`** --- Exactly TAG_BYTES.

**Returns:** true on success.

### `static bool compute( const SReadOnlyByteSpan& key, const SReadOnlyByteSpan& message, const SByteSpan& out )`

One-shot Poly1305.

- **`key`** --- Exactly KEY_BYTES; single-use.
- **`message`** --- The message.
- **`out`** --- Exactly TAG_BYTES.

**Returns:** true on success.

## Example

Authenticates one message under a key that must never be used again: two messages under one Poly1305 key let an attacker solve for r and forge at will. Reach for CChaCha20Poly1305 instead unless you already guarantee key uniqueness yourself.

```cpp
// given: const SReadOnlyByteSpan& aad, const SReadOnlyByteSpan& ciphertext
uint8_t key[crypto::CPoly1305::KEY_BYTES];
SByteSpan keySpan(key, sizeof(key));
if (crypto::CRng::fill(keySpan) != ERET_OK) {
    return;
}

crypto::CPoly1305 mac;
if (!mac.reset(keySpan)) {
    return;
}

// padToBlock() closes the current block with zeros rather than extending the message, which
// is what RFC 8439's pad16 between fields does -- pushing zero bytes is not the same thing.
mac.push(aad);
mac.padToBlock();
mac.push(ciphertext);
mac.padToBlock();

uint8_t tag[crypto::CPoly1305::TAG_BYTES];
if (!mac.finish(SByteSpan(tag, sizeof(tag)))) {
    return;
}

CSecure::zero(keySpan);
```

---

*Reference generated from [`certpp/crypto/poly1305.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/poly1305.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
