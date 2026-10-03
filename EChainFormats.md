# EChainFormats

`#include <certpp/x509/chain.hpp>` --- `certpp::x509`

The container formats a `CCertCollection` can be read from and written to.

Both carry certificates; only one carries private keys safely. See `IChainFormat`.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `ECHAINFMT_UNKNOWN` | `0` | Not a recognised container format. |
| `ECHAINFMT_PEM` |  | Concatenated RFC 7468 PEM blocks. No password, no secrecy. |
| `ECHAINFMT_PFX` |  | PKCS#12/PFX (RFC 7292). Password-based encryption and integrity. |

## Example

Picks the container implementation for a buffer whose format is not known. The two are not interchangeable: ECHAINFMT_PEM has no password and no encryption, so needsPassword() returning false is a warning about what a private key in the collection would become, not a convenience.

```cpp
// given: const COctet& container, const COctet& password
EChainFormats which = IChainFormat::detect(container.toSpan());
if (which == ECHAINFMT_UNKNOWN) {
    return; // not a container shape this library recognizes
}

IChainFormatPtr format = IChainFormat::builtIn(which);
if (!format) {
    return; // a format this build does not implement
}

CCertCollection col;
if (format->load(container.toSpan(), password.toSpan(), col) != ERET_OK) {
    return; // malformed container, wrong password, or an algorithm not implemented
}
// load() appends, so loading a second container into col merges the two
```

---

*Reference generated from [`certpp/x509/chain.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/chain.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
