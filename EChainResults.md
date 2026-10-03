# EChainResults

`#include <certpp/x509/chain.hpp>` --- `certpp::x509`

How an attempt to order a collection into a chain ended.

These describe the *shape* of the linkage found, not whether the chain is trustworthy --
see `CCertCollection`'s own doc comment for why that distinction is the whole point of
this type.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `ECHAINRES_OK` | `0` | Reached a self-issued certificate held in the collection. |
| `ECHAINRES_PARTIAL` |  | Ran out of issuers before reaching a self-issued one. |
| `ECHAINRES_CYCLE` |  | The issuer links lead back to a certificate already seen. |
| `ECHAINRES_TOO_DEEP` |  | More links than `CCertCollection::MAX_DEPTH` allows. |
| `ECHAINRES_NOT_FOUND` |  | The certificate to start from is not in the collection. |

## Example

ECHAINRES_PARTIAL is the case worth writing code for: the walk ran out of issuers, and the output keeps what it found so the caller can go and fetch the missing one. Only ECHAINRES_OK means the walk reached a self-issued certificate held in the collection.

```cpp
// given: const CCertCollection& col, const CCert& leaf
TArray<size_t> chain;
EChainResults res = col.buildChainFor(leaf, chain);

if (res == ECHAINRES_PARTIAL) {
    SCertEntry topMost;
    if (chain.size() && col.at(chain[chain.size() - 1], topMost) == ERET_OK) {
        // topMost.cert.issuer() names the certificate still to be fetched
    }
    return;
}

if (res != ECHAINRES_OK) {
    return; // ECHAINRES_CYCLE or ECHAINRES_TOO_DEEP: the collection itself is the problem
}
// chain holds the issuers above leaf, nearest first -- leaf has no index in col
```

---

*Reference generated from [`certpp/x509/chain.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/chain.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
