# EUniversalTags

`#include <certpp/asn1/tag.hpp>` --- `certpp::asn1`

Represents the different universal ASN.1 tags.

## Enumerators

| Enumerator | Value | Meaning |
| --- | --- | --- |
| `EAUTAG_INVALID` | `0xFF` | Invalid tag. |
| `EAUTAG_EOC` | `0` | End Of Contents. |
| `EAUTAG_BOOLEAN` | `1` | Boolean. |
| `EAUTAG_INTEGER` | `2` | Integer. |
| `EAUTAG_STRING_BIT` | `3` | Bit String. |
| `EAUTAG_STRING_OCTET` | `4` | Octet String. |
| `EAUTAG_NULL` | `5` | Null. |
| `EAUTAG_OBJ_ID` | `6` | Object Identifier. |
| `EAUTAG_OBJ_DESC` | `7` | Object Descriptor. |
| `EAUTAG_EXTERNAL` | `8` | External. |
| `EAUTAG_INSTANCE_OF` | `8` | Instance Of. |
| `EAUTAG_REAL` | `9` | Real. |
| `EAUTAG_ENUMERATED` | `10` | Enumerated. |
| `EAUTAG_EMBEDDED` | `11` | Embedded. |
| `EAUTAG_STRING_UTF8` | `12` | UTF8 String. |
| `EAUTAG_OID_REL` | `13` | Relative Object Identifier. |
| `EAUTAG_TIME` | `14` | Time. |
| `EAUTAG_SEQ` | `16` | Sequence. |
| `EAUTAG_SEQ_OF` | `16` | Sequence Of. |
| `EAUTAG_SET` | `17` | Set. |
| `EAUTAG_SET_OF` | `17` | Set Of. |
| `EAUTAG_STRING_N` | `18` | Numeric String. |
| `EAUTAG_STRING_P` | `19` | Printable String. |
| `EAUTAG_STRING_T61` | `20` | T61 String. |
| `EAUTAG_STRING_TELETEX` | `20` | Teletex String. |
| `EAUTAG_STRING_VIDEOTEX` | `21` | Videotex String. |
| `EAUTAG_STRING_IA5` | `22` | IA5 String. |
| `EAUTAG_TIME_UTC` | `23` | UTC Time. |
| `EAUTAG_TIME_GENERAL` | `24` | Generalized Time. |
| `EAUTAG_STRING_GRAPHI` | `25` | Graphic String. |
| `EAUTAG_STRING_ISO646` | `26` | ISO646 String. |
| `EAUTAG_STRING_VISIBLE` | `26` | Visible String. |
| `EAUTAG_STRING_GENERAL` | `27` | General String. |
| `EAUTAG_STRING_UNIVERSAL` | `28` | Universal String. |
| `EAUTAG_STRING_UCS` | `29` | Unrestricted Character String. |
| `EAUTAG_STRING_BMP` | `30` | BMP String. |
| `EAUTAG_DATE` | `31` | Date. |
| `EAUTAG_TIMEOFDAY` | `32` | Time Of Day. |
| `EAUTAG_DATETIME` | `33` | Date Time. |
| `EAUTAG_DURATION` | `34` | Duration. |
| `EAUTAG_OBJ_ID_IRI` | `35` | Object Identifier IRI. |
| `EAUTAG_OBJ_ID_RELIRI` | `36` | Relative Object Identifier IRI. |
| `EAUTAG_MAX` | `37` | Maximum tag value. |

## Example

Picks the string type a name is written as. The kind selects which character set gets validated, so a text containing anything outside PrintableString's restricted set is refused rather than written under a tag that lies about it -- fall back to UTF8String on that refusal.

```cpp
// given: const IStreamPtr& out, const CWideString& text
CWriter writer(out, EAENC_DER);

if (writer.writeString(EAUTAG_STRING_P, text)) {
    return;
}

if (!writer.writeString(EAUTAG_STRING_UTF8, text)) {
    return;
}
```

---

*Reference generated from [`certpp/asn1/tag.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/asn1/tag.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
