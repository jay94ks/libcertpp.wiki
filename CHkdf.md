# CHkdf

`#include <certpp/crypto/hkdf.hpp>` --- `certpp::crypto`

HKDF (RFC 5869), the extract-then-expand key derivation function, over any hash `CHmac`
supports.

A concrete utility rather than one implementation of an `IKdf` family, for the same reason
`CRng` is: HKDF's two-step shape does not generalize to a password-based KDF like PBKDF2
(salt plus iteration count, no `info`) without an interface that fits neither well.
PBKDF2 has since arrived, as `CPbkdf2` (crypto/pbkdf2.hpp), and the interface still has
not -- the two share only "a static `derive()` taking spans", which is a shape rather than
an abstraction. **`CPbkdf2` is not a substitute for this class, nor this for it**: HKDF is
for input that already has full entropy and is deliberately cheap; PBKDF2 is for a
password and is deliberately not.

The two steps are separate on purpose, because RFC 5869 2 is explicit that they serve
different jobs and callers sometimes need only one:

- `extract()` turns a non-uniform secret -- a Diffie-Hellman shared secret, say, whose
  bytes are not uniformly distributed -- into a uniform pseudorandom key of the hash's
  output length. The salt is optional and *non-secret*; RFC 5869 3.1 recommends one
  anyway, since it pins the derivation to a context.
- `expand()` stretches that key to any length up to 255 * hashLen, separating uses by the
  `info` label.

`derive()` is the two together, which is what most callers want.

The `info` label is the part worth getting right. Two different uses of one shared secret
must pass different `info`, or they derive the same bytes -- which is how a protocol ends
up using one key in both directions and loses the guarantee that a reflected record cannot
be replayed back at its sender.

## Methods

### `static ERetCode extract( EHashers hasherType, const SReadOnlyByteSpan& salt, const SReadOnlyByteSpan& inputKey, const SByteSpan& out )`

HKDF-Extract (RFC 5869 2.2): `HMAC(salt, inputKey)`.

Note the argument order against HMAC's: the *salt* is the HMAC key and the input key
material is the message, which reads backwards until you remember that extract's job
is to condense the secret rather than to authenticate it.

- **`hasherType`** --- The hash to run HMAC over.
- **`salt`** --- Optional, non-secret; an empty span means a string of hashLen zero bytes, which is what RFC 5869 specifies for "not provided".
- **`inputKey`** --- The input keying material.
- **`out`** --- Exactly the hash's output length.

**Returns:** ERET_OK on success; ERET_NOTSUP if HMAC is not defined over hasherType.

### `static ERetCode expand( EHashers hasherType, const SReadOnlyByteSpan& pseudoKey, const SReadOnlyByteSpan& info, const SByteSpan& out )`

HKDF-Expand (RFC 5869 2.3).

`T(n) = HMAC(pseudoKey, T(n-1) || info || n)`, with the counter starting at 1 and each
block feeding the next -- so the blocks are chained, not independent, and a reader who
drops `T(n-1)` gets output that looks fine and matches nothing.

- **`hasherType`** --- The hash to run HMAC over.
- **`pseudoKey`** --- The pseudorandom key, normally extract()'s output; must be at least the hash's output length (RFC 5869 2.3).
- **`info`** --- Context/application label; may be empty. Distinct uses must pass distinct labels -- see this class's doc comment.
- **`out`** --- Receives the derived bytes; at most 255 * the hash's output length.

**Returns:** ERET_OK on success; ERET_BADREQ if out is too long or pseudoKey too short.

### `static ERetCode derive( EHashers hasherType, const SReadOnlyByteSpan& salt, const SReadOnlyByteSpan& inputKey, const SReadOnlyByteSpan& info, const SByteSpan& out )`

Extract then expand, which is HKDF as most callers mean it.

- **`hasherType`** --- The hash to run HMAC over.
- **`salt`** --- Optional, non-secret.
- **`inputKey`** --- The input keying material.
- **`info`** --- Context/application label.
- **`out`** --- Receives the derived bytes; at most 255 * the hash's output length.

**Returns:** ERET_OK on success.

### `static size_t maxExpandBytes(EHashers hasherType)`

The largest output expand() can produce for a hash: 255 * its output length.

- **`hasherType`** --- The hash algorithm.

**Returns:** The limit in bytes, or 0 if HMAC is not defined over hasherType.

## Example

Derives two independent directional keys from one shared secret. Mind the argument order -- the salt comes *before* the input keying material -- and give each use a different `info` label, or both directions derive the same bytes and a record can be replayed at its sender.

```cpp
// given: const SReadOnlyByteSpan& sharedSecret, const SReadOnlyByteSpan& salt
const uint8_t clientLabel[] = "certpp client write";
const uint8_t serverLabel[] = "certpp server write";
SReadOnlyByteSpan clientInfo(clientLabel, sizeof(clientLabel) - 1);
SReadOnlyByteSpan serverInfo(serverLabel, sizeof(serverLabel) - 1);

uint8_t clientKey[32];
uint8_t serverKey[32];
SByteSpan clientOut(clientKey, sizeof(clientKey));
SByteSpan serverOut(serverKey, sizeof(serverKey));

// One secret and one salt, two different info labels -- so two unrelated keys.
if (crypto::CHkdf::derive(
        crypto::EHASH_SHA256, salt, sharedSecret, clientInfo, clientOut) == ERET_OK &&
    crypto::CHkdf::derive(
        crypto::EHASH_SHA256, salt, sharedSecret, serverInfo, serverOut) == ERET_OK) {
    // ... key the two transport directions.
}

CSecure::zero(clientOut);
CSecure::zero(serverOut);
```

---

*Reference generated from [`certpp/crypto/hkdf.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/crypto/hkdf.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
