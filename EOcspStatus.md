# EOcspStatus

`#include <certpp/x509/ocsp.hpp>` --- `certpp::x509`

Enumeration representing OCSP status.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `EOCSP_OK` | `0` |  |
| `EOCSP_MALFORMED` | `1` |  |
| `EOCSP_INTERNAL` | `2` |  |
| `EOCSP_TRY_LATER` | `3` |  |
| `EOCSP_SIG_REQUIRED` | `5` |  |
| `EOCSP_UNAUTHORIZED` | `6` |  |

## Example

The top-level responseStatus, which answers for the *request* and is separate from any certificate's own status. A non-successful response has no room for anything else: build() encodes the single ENUMERATED and ignores the responder certificate, entries and producedAt.

```cpp
// given: const CCert& responderCert, const COcspRequest& request, COctet& out
COcspResponseBuilder builder;

if (request.certIds().empty()) {
    builder.status(EOCSP_MALFORMED);
} else if (request.certIds().size() > 16) {
    builder.status(EOCSP_UNAUTHORIZED);
} else {
    builder.status(EOCSP_TRY_LATER);
}

if (builder.build(responderCert, out) != ERET_OK) {
    return;
}
// out carries the status and nothing more -- a client must read status() before entries()
```

---

*Reference generated from [`certpp/x509/ocsp.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/x509/ocsp.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
