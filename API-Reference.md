# API Reference

One page per public class, struct and enum, generated from the headers at commit `0834b29` (v1.0.1).

The headers carry the Javadoc these pages are built from, so a header and a page that disagree means the page is stale --- trust the header. Each page links to the one it came from.

## `certpp` --- the top-level headers

| Name | Kind | Header |
| --- | --- | --- |
| [CDistinguishedName](CDistinguishedName) | class | `certpp/name.hpp` |
| [CName](CName) | class | `certpp/name.hpp` |
| [IStringEncoding](IStringEncoding) | class | `certpp/string.hpp` |
| [TAsciiEncoding](TAsciiEncoding) | class | `certpp/string.hpp` |
| [TString](TString) | class | `certpp/string.hpp` |
| [TStringConverter](TStringConverter) | class | `certpp/string.hpp` |
| [TStringFunctions](TStringFunctions) | class | `certpp/string.hpp` |
| [TUtf8Encoding](TUtf8Encoding) | class | `certpp/string.hpp` |
| [SDateTime](SDateTime) | struct | `certpp/time.hpp` |
| [STimeSpan](STimeSpan) | struct | `certpp/time.hpp` |
| [SVersion](SVersion) | struct | `certpp/version.hpp` |

## `certpp/io/` --- namespace `certpp`

| Name | Kind | Header |
| --- | --- | --- |
| [CBuffer](CBuffer) | class | `certpp/io/buffer.hpp` |
| [COctet](COctet) | class | `certpp/io/octet.hpp` |
| [IStream](IStream) | class | `certpp/io/stream.hpp` |
| [TArray](TArray) | class | `certpp/io/array.hpp` |
| [ESeekMode](ESeekMode) | enum | `certpp/io/stream.hpp` |
| [EStreamCapability](EStreamCapability) | enum | `certpp/io/stream.hpp` |
| [TReadOnlySpan](TReadOnlySpan) | struct | `certpp/io/span.hpp` |
| [TSpan](TSpan) | struct | `certpp/io/span.hpp` |

## `certpp/utils/` --- namespace `certpp`

| Name | Kind | Header |
| --- | --- | --- |
| [CBase64](CBase64) | class | `certpp/utils/base64.hpp` |
| [CBigNum](CBigNum) | class | `certpp/utils/bignum.hpp` |
| [CDjb](CDjb) | class | `certpp/utils/djb.hpp` |
| [CGf2m](CGf2m) | class | `certpp/utils/gf2m.hpp` |
| [CHex](CHex) | class | `certpp/utils/hex.hpp` |
| [CMontgomery](CMontgomery) | class | `certpp/utils/montgomery.hpp` |
| [CSecure](CSecure) | class | `certpp/utils/secure.hpp` |
| [EBase64Mode](EBase64Mode) | enum | `certpp/utils/base64.hpp` |
| [EGf2mKnownField](EGf2mKnownField) | enum | `certpp/utils/gf2m.hpp` |
| [SGf2mField](SGf2mField) | struct | `certpp/utils/gf2m.hpp` |
| [SignedBig](SignedBig) | struct | `certpp/utils/bignum.hpp` |

## `certpp::asn1`

| Name | Kind | Header |
| --- | --- | --- |
| [CDecoder](CDecoder) | class | `certpp/asn1/decoder.hpp` |
| [CDer](CDer) | class | `certpp/asn1/der.hpp` |
| [CEncoder](CEncoder) | class | `certpp/asn1/encoder.hpp` |
| [CReader](CReader) | class | `certpp/asn1/reader.hpp` |
| [CTag](CTag) | class | `certpp/asn1/tag.hpp` |
| [CWriter](CWriter) | class | `certpp/asn1/writer.hpp` |
| [EDecoderStatus](EDecoderStatus) | enum | `certpp/asn1/decoder.hpp` |
| [EEncodingRule](EEncodingRule) | enum | `certpp/asn1/decoder.hpp` |
| [ETagClass](ETagClass) | enum | `certpp/asn1/tag.hpp` |
| [EUniversalTags](EUniversalTags) | enum | `certpp/asn1/tag.hpp` |

## `certpp::crypto`

| Name | Kind | Header |
| --- | --- | --- |
| [AES](AES) | class | `certpp/crypto/syms/aes.hpp` |
| [BLAKE2s](BLAKE2s) | class | `certpp/crypto/hashers/blake2s.hpp` |
| [CAesGcm](CAesGcm) | class | `certpp/crypto/aeads/aesgcm.hpp` |
| [CBlake2sMac](CBlake2sMac) | class | `certpp/crypto/blake2smac.hpp` |
| [CChaCha20Poly1305](CChaCha20Poly1305) | class | `certpp/crypto/aeads/chacha20poly1305.hpp` |
| [CEc2Curve](CEc2Curve) | class | `certpp/crypto/ec2curve.hpp` |
| [CEcCurve](CEcCurve) | class | `certpp/crypto/eccurve.hpp` |
| [CEcdsa](CEcdsa) | class | `certpp/crypto/asyms/ecdsa.hpp` |
| [CEcdsa2](CEcdsa2) | class | `certpp/crypto/asyms/ecdsa2.hpp` |
| [CGost3410](CGost3410) | class | `certpp/crypto/asyms/gost3410.hpp` |
| [CHkdf](CHkdf) | class | `certpp/crypto/hkdf.hpp` |
| [CHmac](CHmac) | class | `certpp/crypto/hmac.hpp` |
| [CMlDsa](CMlDsa) | class | `certpp/crypto/asyms/mldsa.hpp` |
| [CMlKem](CMlKem) | class | `certpp/crypto/kems/mlkem.hpp` |
| [CMlKemSampler](CMlKemSampler) | class | `certpp/crypto/kems/mlkem.hpp` |
| [CPbkdf2](CPbkdf2) | class | `certpp/crypto/pbkdf2.hpp` |
| [CPoly1305](CPoly1305) | class | `certpp/crypto/poly1305.hpp` |
| [CRng](CRng) | class | `certpp/crypto/rng.hpp` |
| [CSipHash](CSipHash) | class | `certpp/crypto/siphash.hpp` |
| [CXChaCha20Poly1305](CXChaCha20Poly1305) | class | `certpp/crypto/aeads/xchacha20poly1305.hpp` |
| [ChaCha20](ChaCha20) | class | `certpp/crypto/syms/chacha20.hpp` |
| [DES](DES) | class | `certpp/crypto/syms/des.hpp` |
| [DSA](DSA) | class | `certpp/crypto/asyms/dsa.hpp` |
| [Ed25519](Ed25519) | class | `certpp/crypto/asyms/ed25519.hpp` |
| [Ed448](Ed448) | class | `certpp/crypto/asyms/ed448.hpp` |
| [IAsymmetric](IAsymmetric) | class | `certpp/crypto/asym.hpp` |
| [IAsymmetricContext](IAsymmetricContext) | class | `certpp/crypto/asym.hpp` |
| [IAsymmetricKeyBase](IAsymmetricKeyBase) | class | `certpp/crypto/keys.hpp` |
| [IAsymmetricTransformer](IAsymmetricTransformer) | class | `certpp/crypto/asym.hpp` |
| [IHasher](IHasher) | class | `certpp/crypto/hasher.hpp` |
| [IKem](IKem) | class | `certpp/crypto/kem.hpp` |
| [IKemContext](IKemContext) | class | `certpp/crypto/kem.hpp` |
| [IKemKeyBase](IKemKeyBase) | class | `certpp/crypto/keys.hpp` |
| [IKemPrivateKey](IKemPrivateKey) | class | `certpp/crypto/keys.hpp` |
| [IKemPublicKey](IKemPublicKey) | class | `certpp/crypto/keys.hpp` |
| [IKeyBase](IKeyBase) | class | `certpp/crypto/keys.hpp` |
| [IPrivateKey](IPrivateKey) | class | `certpp/crypto/keys.hpp` |
| [IPublicKey](IPublicKey) | class | `certpp/crypto/keys.hpp` |
| [ISymmetric](ISymmetric) | class | `certpp/crypto/sym.hpp` |
| [ISymmetricContext](ISymmetricContext) | class | `certpp/crypto/sym.hpp` |
| [ISymmetricKey](ISymmetricKey) | class | `certpp/crypto/keys.hpp` |
| [ISymmetricTransformer](ISymmetricTransformer) | class | `certpp/crypto/sym.hpp` |
| [ITransformer](ITransformer) | class | `certpp/crypto/transform.hpp` |
| [MD4](MD4) | class | `certpp/crypto/hashers/md4.hpp` |
| [MD5](MD5) | class | `certpp/crypto/hashers/md5.hpp` |
| [MLKEM](MLKEM) | class | `certpp/crypto/kems/mlkem.hpp` |
| [RSA](RSA) | class | `certpp/crypto/asyms/rsa.hpp` |
| [SHA1](SHA1) | class | `certpp/crypto/hashers/sha1.hpp` |
| [SHA224](SHA224) | class | `certpp/crypto/hashers/sha224.hpp` |
| [SHA256](SHA256) | class | `certpp/crypto/hashers/sha256.hpp` |
| [SHA384](SHA384) | class | `certpp/crypto/hashers/sha384.hpp` |
| [SHA3_256](SHA3_256) | class | `certpp/crypto/hashers/sha3_256.hpp` |
| [SHA3_512](SHA3_512) | class | `certpp/crypto/hashers/sha3_512.hpp` |
| [SHA512](SHA512) | class | `certpp/crypto/hashers/sha512.hpp` |
| [SHAKE128](SHAKE128) | class | `certpp/crypto/hashers/shake128.hpp` |
| [SHAKE256](SHAKE256) | class | `certpp/crypto/hashers/shake256.hpp` |
| [Streebog256](Streebog256) | class | `certpp/crypto/hashers/streebog256.hpp` |
| [Streebog512](Streebog512) | class | `certpp/crypto/hashers/streebog512.hpp` |
| [TripleDES](TripleDES) | class | `certpp/crypto/syms/des3.hpp` |
| [X25519](X25519) | class | `certpp/crypto/asyms/x25519.hpp` |
| [EAsymmetrics](EAsymmetrics) | enum | `certpp/crypto/keys.hpp` |
| [EEc2KnownCurves](EEc2KnownCurves) | enum | `certpp/crypto/ec2curve.hpp` |
| [EEcKnownCurves](EEcKnownCurves) | enum | `certpp/crypto/eccurve.hpp` |
| [EHashers](EHashers) | enum | `certpp/crypto/hasher.hpp` |
| [EKems](EKems) | enum | `certpp/crypto/keys.hpp` |
| [ESymPaddings](ESymPaddings) | enum | `certpp/crypto/sym.hpp` |
| [ESymmetrics](ESymmetrics) | enum | `certpp/crypto/keys.hpp` |
| [SEc2Point](SEc2Point) | struct | `certpp/crypto/ec2curve.hpp` |
| [SEcPoint](SEcPoint) | struct | `certpp/crypto/eccurve.hpp` |
| [SKemKeyPair](SKemKeyPair) | struct | `certpp/crypto/keys.hpp` |
| [SKeyPair](SKeyPair) | struct | `certpp/crypto/keys.hpp` |
| [SKeySizeSpec](SKeySizeSpec) | struct | `certpp/crypto/keys.hpp` |
| [SMlKemParams](SMlKemParams) | struct | `certpp/crypto/kems/mlkem.hpp` |
| [SMlKemPoly](SMlKemPoly) | struct | `certpp/crypto/kems/mlkem.hpp` |

## `certpp::x509`

| Name | Kind | Header |
| --- | --- | --- |
| [CAccessDescription](CAccessDescription) | class | `certpp/x509/access.hpp` |
| [CAiaExtension](CAiaExtension) | class | `certpp/x509/exts/aia.hpp` |
| [CAiaExtensionBuilder](CAiaExtensionBuilder) | class | `certpp/x509/exts/aia.hpp` |
| [CAkiExtension](CAkiExtension) | class | `certpp/x509/exts/aki.hpp` |
| [CAkiExtensionBuilder](CAkiExtensionBuilder) | class | `certpp/x509/exts/aki.hpp` |
| [CBasicConstraintsExtension](CBasicConstraintsExtension) | class | `certpp/x509/exts/bc.hpp` |
| [CBasicConstraintsExtensionBuilder](CBasicConstraintsExtensionBuilder) | class | `certpp/x509/exts/bc.hpp` |
| [CCdpExtension](CCdpExtension) | class | `certpp/x509/exts/cdp.hpp` |
| [CCdpExtensionBuilder](CCdpExtensionBuilder) | class | `certpp/x509/exts/cdp.hpp` |
| [CCert](CCert) | class | `certpp/x509/cert.hpp` |
| [CCertBuilder](CCertBuilder) | class | `certpp/x509/cert.hpp` |
| [CCertCollection](CCertCollection) | class | `certpp/x509/chain.hpp` |
| [CCertRequest](CCertRequest) | class | `certpp/x509/csr.hpp` |
| [CCertRequestBuilder](CCertRequestBuilder) | class | `certpp/x509/csr.hpp` |
| [CCrlReader](CCrlReader) | class | `certpp/x509/crl.hpp` |
| [CCrlRevokationInfo](CCrlRevokationInfo) | class | `certpp/x509/crl.hpp` |
| [CCrlWriter](CCrlWriter) | class | `certpp/x509/crl.hpp` |
| [CDistributionPoint](CDistributionPoint) | class | `certpp/x509/access.hpp` |
| [CEkuExtension](CEkuExtension) | class | `certpp/x509/exts/eku.hpp` |
| [CEkuExtensionBuilder](CEkuExtensionBuilder) | class | `certpp/x509/exts/eku.hpp` |
| [CGeneralName](CGeneralName) | class | `certpp/x509/generalname.hpp` |
| [CGeneralSubtree](CGeneralSubtree) | class | `certpp/x509/generalname.hpp` |
| [CKeyUsagesExtension](CKeyUsagesExtension) | class | `certpp/x509/exts/ku.hpp` |
| [CKeyUsagesExtensionBuilder](CKeyUsagesExtensionBuilder) | class | `certpp/x509/exts/ku.hpp` |
| [CNameConstraintsExtension](CNameConstraintsExtension) | class | `certpp/x509/exts/nc.hpp` |
| [CNameConstraintsExtensionBuilder](CNameConstraintsExtensionBuilder) | class | `certpp/x509/exts/nc.hpp` |
| [COcspCertId](COcspCertId) | class | `certpp/x509/ocsp.hpp` |
| [COcspEntry](COcspEntry) | class | `certpp/x509/ocsp.hpp` |
| [COcspRequest](COcspRequest) | class | `certpp/x509/ocsp.hpp` |
| [COcspRequestBuilder](COcspRequestBuilder) | class | `certpp/x509/ocsp.hpp` |
| [COcspResponse](COcspResponse) | class | `certpp/x509/ocsp.hpp` |
| [COcspResponseBuilder](COcspResponseBuilder) | class | `certpp/x509/ocsp.hpp` |
| [CPemChainFormat](CPemChainFormat) | class | `certpp/x509/chain/pem.hpp` |
| [CPfxFormat](CPfxFormat) | class | `certpp/x509/chain/pfx.hpp` |
| [CPoliciesExtension](CPoliciesExtension) | class | `certpp/x509/exts/cp.hpp` |
| [CPoliciesExtensionBuilder](CPoliciesExtensionBuilder) | class | `certpp/x509/exts/cp.hpp` |
| [CPolicyInformation](CPolicyInformation) | class | `certpp/x509/policy.hpp` |
| [CSanExtension](CSanExtension) | class | `certpp/x509/exts/san.hpp` |
| [CSanExtensionBuilder](CSanExtensionBuilder) | class | `certpp/x509/exts/san.hpp` |
| [CSkiExtension](CSkiExtension) | class | `certpp/x509/exts/ski.hpp` |
| [CSkiExtensionBuilder](CSkiExtensionBuilder) | class | `certpp/x509/exts/ski.hpp` |
| [IChainFormat](IChainFormat) | class | `certpp/x509/chain.hpp` |
| [IExtension](IExtension) | class | `certpp/x509/ext.hpp` |
| [IExtensionBuilder](IExtensionBuilder) | class | `certpp/x509/ext.hpp` |
| [ECertFormat](ECertFormat) | enum | `certpp/x509/cert.hpp` |
| [EChainFormats](EChainFormats) | enum | `certpp/x509/chain.hpp` |
| [EChainResults](EChainResults) | enum | `certpp/x509/chain.hpp` |
| [EOcspEntryStatus](EOcspEntryStatus) | enum | `certpp/x509/ocsp.hpp` |
| [EOcspStatus](EOcspStatus) | enum | `certpp/x509/ocsp.hpp` |
| [SCertEntry](SCertEntry) | struct | `certpp/x509/chain.hpp` |
| [SCertRequestAttribute](SCertRequestAttribute) | struct | `certpp/x509/csr.hpp` |
| [SRsaPssParams](SRsaPssParams) | struct | `certpp/x509/cert.hpp` |

## `certpp::dnssec`

| Name | Kind | Header |
| --- | --- | --- |
| [CDnsName](CDnsName) | class | `certpp/dnssec/name.hpp` |
| [CDnssecKeys](CDnssecKeys) | class | `certpp/dnssec/keys.hpp` |
| [EDnsAlgorithms](EDnsAlgorithms) | enum | `certpp/dnssec/records.hpp` |
| [EDnsDigests](EDnsDigests) | enum | `certpp/dnssec/records.hpp` |
| [SDnskey](SDnskey) | struct | `certpp/dnssec/records.hpp` |
| [SDsRecord](SDsRecord) | struct | `certpp/dnssec/records.hpp` |
| [SRrsig](SRrsig) | struct | `certpp/dnssec/records.hpp` |

