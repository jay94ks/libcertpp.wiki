# CBlake2sMac

`#include <certpp/crypto/blake2smac.hpp>` --- `certpp::crypto`

BLAKE2s in keyed mode (RFC 7693 2.9 and 3.3) -- BLAKE2's *native* MAC, which is what
WireGuard's `MAC()` is.

This is not HMAC-BLAKE2s. The key is absorbed as a single zero-padded first block and its
length is baked into the parameter block; there is no ipad/opad and no second pass, so one
pass over the message is the whole computation. For the generic RFC 2104 construction over
the same hash -- which is what WireGuard's HKDF uses, and what a protocol spelling out
"HMAC-BLAKE2s" means -- use `CHmac` with `EHASH_BLAKE2S` instead. The two produce completely
different tags from the same key and message, so picking the wrong one fails
interoperability rather than security, and fails it silently.

It is a separate class rather than a keyed constructor on `BLAKE2s` because `IHasher` has
nowhere to put a key: `reset()` takes no arguments, so a keyed `BLAKE2s` would either lose
its key on a polymorphic `reset()` or masquerade as a plain hash at every call site that
holds an `IHasherPtr`. `CPoly1305` is kept out of the hasher hierarchy for the same reason.

Unlike `CPoly1305`, the key may be reused across messages: this is a general-purpose keyed
hash, not a one-time authenticator.

The streaming shape mirrors `IHasher` and `CHmac` -- `reset()` to key it, `push()` as often
as needed, `finish()` for the tag -- and `finish()` is a query, so it may be called more
than once and absorption may continue afterwards.

**Compare tags with `verify()`, not `finish()` plus `memcmp`.** A comparison that stops at
the first differing byte leaks how long a prefix the attacker guessed, which is enough to
forge a tag a byte at a time. `verify()` goes through `CSecure::equalsMask`.

## Constants

- `static constexpr size_t BLOCK_BYTES = 64` --- The compression function's block size, which is also the key block's size.
- `static constexpr size_t MAX_KEY_BYTES = 32` --- The longest key RFC 7693 allows for BLAKE2s, the parameter block holding its length.
- `static constexpr size_t MAX_TAG_BYTES = 32` --- The longest tag BLAKE2s produces, and the default.

## Methods

### `CBlake2sMac()`

Constructs an unkeyed instance; call reset() before pushing anything.

### `~CBlake2sMac()`

Destructor; clears the state and the buffered key block.

### `CBlake2sMac(const CBlake2sMac&) = delete`

### `CBlake2sMac& operator=(const CBlake2sMac&) = delete`

### `bool reset(const SReadOnlyByteSpan& key, size_t tagBytes = MAX_TAG_BYTES)`

Keys this instance and starts a fresh message. May be called repeatedly.

- **`key`** --- The key; 0..MAX_KEY_BYTES bytes. An empty key is accepted and gives the unkeyed hash, which is `BLAKE2s` -- it is not a MAC, so pass one deliberately.
- **`tagBytes`** --- The tag length, 1..MAX_TAG_BYTES; it is bound into the parameter block, so a short tag is its own function and not a truncation of the long one.

**Returns:** true on success; false if the key or tag length is out of range.

### `size_t byteWidth() const`

**Returns:** The tag length in bytes; 0 before reset() has succeeded.

### `size_t push(const SReadOnlyByteSpan& buf)`

Absorbs message bytes.

- **`buf`** --- The data to authenticate.

**Returns:** The number of bytes absorbed; 0 if this instance is not keyed.

### `bool finish(const SByteSpan& out)`

Finalizes and writes the tag. Like `IHasher::finish()` this is a query -- it works on a
copy of the state, so it may be called more than once and absorption may continue.

- **`out`** --- At least byteWidth() bytes; exactly byteWidth() are written.

**Returns:** true on success.

### `static bool compute( const SReadOnlyByteSpan& key, const SReadOnlyByteSpan& message, const SByteSpan& out )`

One-shot keyed BLAKE2s.

- **`key`** --- The key; 0..MAX_KEY_BYTES bytes.
- **`message`** --- The message.
- **`out`** --- The tag buffer; its size picks the tag length, so it must be 1..MAX_TAG_BYTES bytes.

**Returns:** true on success.

### `static bool verify( const SReadOnlyByteSpan& key, const SReadOnlyByteSpan& message, const SReadOnlyByteSpan& tag )`

One-shot verification, comparing in time that depends only on the tag's length.

This is the entry point to use when checking a received tag; see this class's doc
comment for why a `memcmp` there is a forgery oracle.

- **`key`** --- The key; 0..MAX_KEY_BYTES bytes.
- **`message`** --- The message.
- **`tag`** --- The tag to check; its size is taken as the tag length the sender used, which must be 1..MAX_TAG_BYTES.

**Returns:** true if the tag matches.

## Example

Verifies a tag from BLAKE2s's *native* keyed mode, which is what WireGuard's MAC() is. This is not HMAC-BLAKE2s: for the generic RFC 2104 construction over the same hash use CHmac with EHASH_BLAKE2S, which produces a completely different tag from the same key and message.

```cpp
// given: const SReadOnlyByteSpan& key, const SReadOnlyByteSpan& message, const SReadOnlyByteSpan& receivedTag
if (!crypto::CBlake2sMac::verify(key, message, receivedTag)) {
    return; // constant-time -- never check a tag with memcmp
}

// A 16-byte tag is its own function, not the first 16 bytes of the 32-byte one: the length is
// bound into the parameter block.
crypto::CBlake2sMac mac;
if (!mac.reset(key, 16)) {
    return;
}

mac.push(message);

uint8_t tag[16];
if (!mac.finish(SByteSpan(tag, sizeof(tag)))) {
    return;
}
```

---

*Reference generated from [`certpp/crypto/blake2smac.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/blake2smac.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
