# Troubleshooting

Failures people actually hit with libcertpp, and what each one means. Ordered
roughly by how often it comes up.

## `LNK2019: unresolved external symbol "certpp::..."`

You are linking a shared build without telling the headers so. `CERTPP_API`
expands to `__declspec(dllimport)` only when `__SHARED_LIBCERTPP__` is defined
in the consuming translation unit; without it the headers declare a plain
symbol and the linker looks for a name the import library does not contain.

Define `__SHARED_LIBCERTPP__=1`, or link the CMake target `certpp::certpp`,
which does it for you. See [Integration Guide](Integration-Guide#linking-against-it).

If the macro *is* defined and one specific symbol still will not resolve, that
declaration is missing `CERTPP_API` in the header and is genuinely absent from
the DLL's export table. That is a library bug — it happened to
`GetLibraryVersion()`, which was unlinkable for every shared-library consumer
until a translation unit outside the project tried to call it. Please report it
with the exact symbol.

## `_ITERATOR_DEBUG_LEVEL` or `RuntimeLibrary` mismatch at link time

A static certpp built with one MSVC runtime, linked into a consumer built with
another — typically a Release install into a Debug consumer. Rebuild one of
them to match. This is an MSVC rule rather than anything specific to this
library.

## `importDer()` returned `ERET_OK` but `publicKey()` is null

Working as documented. A certificate whose signature or key algorithm this
library cannot resolve still parses: the structure was valid, and the
certificate is genuinely there. What you get is `keyAlgo()`/`signAlgo()`
holding the OID's own dotted-decimal text instead of a name, and no usable
key.

Check `publicKey()` before using it. If you need to know in advance, compare
`keyAlgo()` against the names this library resolves; a dotted-decimal string is
the signal that it did not.

## `verifyBy()` fails on a chain my browser accepts

Most often: you verified against the wrong certificate. `verifyBy()` takes the
**issuer**, and a CA that has re-keyed has two certificates with one subject
name and two different keys, so matching by name alone picks the wrong one.
Use the leaf's AuthorityKeyIdentifier against the candidate's
SubjectKeyIdentifier — `CCertCollection::findIssuerOf()` already prefers that
over a bare name match.

Second most often: the chain your browser accepts includes an intermediate it
fetched or cached that you do not have. An incomplete collection reports
`ECHAINRES_PARTIAL` and **keeps what it found**, which tells you which issuer
to go and fetch.

Note also what `verifyBy()` does *not* do: it is one signature check. A
`verifyBy()` that succeeds says nothing about validity dates,
`basicConstraints`, key usage, name constraints, revocation, or whether the
root is one you trust. If a certificate your browser *rejects* passes
`verifyBy()`, that is expected, not a bug.

## My signature is the wrong length, or verification fails on data I just signed

An output `SByteSpan` is narrowed by the callee. After `sign()`, the real
length is `signature.size`, not the `sizeof` of the buffer you passed in:

```cpp
uint8_t buf[512];
SByteSpan signature(buf, sizeof(buf));
ctx->sign(digest, signature);

// Right: the narrowed size.
ctx->verify(digest, SReadOnlyByteSpan(signature.data, signature.size));

// Wrong: sizeof(buf) includes whatever was already on the stack.
ctx->verify(digest, SReadOnlyByteSpan(buf, sizeof(buf)));
```

An ECDSA signature is DER, so its length varies between signatures over the
same key. `sizeOfSign()` is an upper bound for sizing the buffer, never the
length of a particular signature.

## Ed25519/Ed448/ML-DSA verify my signatures but nobody else's

You hashed the message before passing it in. For those schemes the `digest`
parameter carries the **message**: they hash internally, and hashing first
means you signed a digest of a digest. It round-trips perfectly against
itself, which is why this survives testing.

`ctx->sizeOfDigest() == 0` is the signal, and
`CCert::signsMessageDirectly(algorithm)` is the predicate — use it rather than
writing your own, because this is a rule that four places inside the library
have to agree about and a site that gets it wrong fails silently rather than
loudly.

## `generateKeyPair()` returns an error for a size that looks right

It is strict about the size in bits, and the number is not always the one in
the algorithm's name. **Ed448 wants 456, not 448.** ML-KEM's 512/768/1024 and
ML-DSA's 44/65/87 are parameter-set *names*, not scalable sizes — pass the one
the enumerator you chose implies.

## An AEAD `open()` always fails

Check the argument order. `seal()` and `open()` do not take their arguments in
the same order:

```cpp
seal(nonce, aad, in, out, tag);    // tag last
open(nonce, aad, in, tag, out);    // tag before out
```

Both compile either way round, because both parameters are spans. Read the
header for the one you are calling.

If the order is right, the other candidates are a different key (`reset(key)`
is once per key, not once per record), a different nonce, or AAD that differs
by a byte. On failure `open()` writes no plaintext and leaves your buffer
holding the ciphertext it arrived as.

## Two plaintexts came out XORed together

A repeated nonce under one key. ChaCha20-Poly1305's and AES-GCM's nonces are
96 bits, which is too short to choose at random — use a counter. If you need
random nonces, `CXChaCha20Poly1305`'s are 192 bits, which is long enough.

## `importPem()` / the PEM format returns `ERET_NOTSUP`

The file contains a password-encrypted private key block — either an
`ENCRYPTED PRIVATE KEY` label or RFC 1421's `Proc-Type: 4,ENCRYPTED` header.
PEM has no decryption in this library, and the password argument is ignored
outright rather than accepted and checked. Decrypt it elsewhere first, or load
the certificates from a file that does not carry the key.

`ERET_BADREQ` from the same call means something different: the container
itself is malformed — a missing `-----END`, a body that is not base64, or a
`CERTIFICATE` block that is not a well-formed certificate.

## A DNSSEC digest or key tag disagrees with the published one

Almost always canonicalization. The owner name has to be lowercased and carry
the trailing root label before it is hashed; `CDnsName::toWire()` does that for
you, and doing it by hand produces a digest that is self-consistently wrong.

The other candidate is byte order. A DNSKEY's flags are a 16-bit big-endian
field, so 257 is `0x01 0x01` — a value that reads the same both ways and hides
the bug. Test with 256.

## `cmake` or `ctest` fails oddly under a POSIX shell on Windows

Use PowerShell. A Git Bash / MSYS shell rewrites `/`-prefixed arguments as
paths, which mangles MSVC's own flags before the compiler ever sees them.

## A test fails after I changed something unrelated

Run the whole suite rather than the one test: this library's components are
layered, and a change to `CBigNum`, `CGf2m` or a hasher surfaces in the
algorithms built on them rather than in its own test. `ctest -C Debug
--output-on-failure -j 8` from the build directory.

If a test fails and you cannot see why, the fastest diagnosis in this codebase
has repeatedly been a negative control: break the invariant you think the test
covers, confirm the test fails, and restore it. A test that passes against
deliberately broken code was not testing what you thought.
