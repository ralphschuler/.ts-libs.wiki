# Interface: SubtleCrypto

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SubtleCrypto

This Web Crypto API interface provides a number of low-level cryptographic functions. It is accessed via the Crypto.subtle properties available in a window context (via Window.crypto).
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto)

## Table of contents

### Methods

- [decrypt](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#decrypt)
- [deriveBits](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#derivebits)
- [deriveKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#derivekey)
- [digest](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#digest)
- [encrypt](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#encrypt)
- [exportKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#exportkey)
- [generateKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#generatekey)
- [importKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#importkey)
- [sign](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#sign)
- [unwrapKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#unwrapkey)
- [verify](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#verify)
- [wrapKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SubtleCrypto#wrapkey)

## Methods

### decrypt

▸ **decrypt**(`algorithm`, `key`, `data`): `Promise`\<`ArrayBuffer`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/decrypt)

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`AesCbcParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesCbcParams) \| [`AesCtrParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesCtrParams) \| [`AesGcmParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesGcmParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`RsaOaepParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaOaepParams) |
| `key` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |
| `data` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21836

___

### deriveBits

▸ **deriveBits**(`algorithm`, `baseKey`, `length`): `Promise`\<`ArrayBuffer`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/deriveBits)

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`EcdhKeyDeriveParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EcdhKeyDeriveParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`HkdfParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HkdfParams) \| [`Pbkdf2Params`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Pbkdf2Params) |
| `baseKey` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |
| `length` | `number` |

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21838

___

### deriveKey

▸ **deriveKey**(`algorithm`, `baseKey`, `derivedKeyType`, `extractable`, `keyUsages`): `Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/deriveKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`EcdhKeyDeriveParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EcdhKeyDeriveParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`HkdfParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HkdfParams) \| [`Pbkdf2Params`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Pbkdf2Params) |
| `baseKey` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |
| `derivedKeyType` | [`AesDerivedKeyParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesDerivedKeyParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`HkdfParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HkdfParams) \| [`HmacImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HmacImportParams) \| [`Pbkdf2Params`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Pbkdf2Params) |
| `extractable` | `boolean` |
| `keyUsages` | [`KeyUsage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyusage)[] |

#### Returns

`Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21840

___

### digest

▸ **digest**(`algorithm`, `data`): `Promise`\<`ArrayBuffer`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/digest)

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) |
| `data` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21842

___

### encrypt

▸ **encrypt**(`algorithm`, `key`, `data`): `Promise`\<`ArrayBuffer`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/encrypt)

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`AesCbcParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesCbcParams) \| [`AesCtrParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesCtrParams) \| [`AesGcmParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesGcmParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`RsaOaepParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaOaepParams) |
| `key` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |
| `data` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21844

___

### exportKey

▸ **exportKey**(`format`, `key`): `Promise`\<[`JsonWebKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.JsonWebKey)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/exportKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `format` | ``"jwk"`` |
| `key` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |

#### Returns

`Promise`\<[`JsonWebKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.JsonWebKey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21846

▸ **exportKey**(`format`, `key`): `Promise`\<`ArrayBuffer`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `format` | ``"raw"`` \| ``"pkcs8"`` \| ``"spki"`` |
| `key` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21847

▸ **exportKey**(`format`, `key`): `Promise`\<`ArrayBuffer` \| [`JsonWebKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.JsonWebKey)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `format` | [`KeyFormat`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyformat) |
| `key` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |

#### Returns

`Promise`\<`ArrayBuffer` \| [`JsonWebKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.JsonWebKey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21848

___

### generateKey

▸ **generateKey**(`algorithm`, `extractable`, `keyUsages`): `Promise`\<[`CryptoKeyPair`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CryptoKeyPair)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/generateKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | ``"Ed25519"`` |
| `extractable` | `boolean` |
| `keyUsages` | readonly (``"sign"`` \| ``"verify"``)[] |

#### Returns

`Promise`\<[`CryptoKeyPair`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CryptoKeyPair)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21850

▸ **generateKey**(`algorithm`, `extractable`, `keyUsages`): `Promise`\<[`CryptoKeyPair`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CryptoKeyPair)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`EcKeyGenParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EcKeyGenParams) \| [`RsaHashedKeyGenParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaHashedKeyGenParams) |
| `extractable` | `boolean` |
| `keyUsages` | readonly [`KeyUsage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyusage)[] |

#### Returns

`Promise`\<[`CryptoKeyPair`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CryptoKeyPair)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21851

▸ **generateKey**(`algorithm`, `extractable`, `keyUsages`): `Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`AesKeyGenParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesKeyGenParams) \| [`HmacKeyGenParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HmacKeyGenParams) \| [`Pbkdf2Params`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Pbkdf2Params) |
| `extractable` | `boolean` |
| `keyUsages` | readonly [`KeyUsage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyusage)[] |

#### Returns

`Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21852

▸ **generateKey**(`algorithm`, `extractable`, `keyUsages`): `Promise`\<[`CryptoKeyPair`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CryptoKeyPair) \| [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) |
| `extractable` | `boolean` |
| `keyUsages` | [`KeyUsage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyusage)[] |

#### Returns

`Promise`\<[`CryptoKeyPair`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CryptoKeyPair) \| [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21853

___

### importKey

▸ **importKey**(`format`, `keyData`, `algorithm`, `extractable`, `keyUsages`): `Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/importKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `format` | ``"jwk"`` |
| `keyData` | [`JsonWebKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.JsonWebKey) |
| `algorithm` | [`AesKeyAlgorithm`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesKeyAlgorithm) \| [`EcKeyImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EcKeyImportParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`HmacImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HmacImportParams) \| [`RsaHashedImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaHashedImportParams) |
| `extractable` | `boolean` |
| `keyUsages` | readonly [`KeyUsage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyusage)[] |

#### Returns

`Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21855

▸ **importKey**(`format`, `keyData`, `algorithm`, `extractable`, `keyUsages`): `Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `format` | ``"raw"`` \| ``"pkcs8"`` \| ``"spki"`` |
| `keyData` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |
| `algorithm` | [`AesKeyAlgorithm`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesKeyAlgorithm) \| [`EcKeyImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EcKeyImportParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`HmacImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HmacImportParams) \| [`RsaHashedImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaHashedImportParams) |
| `extractable` | `boolean` |
| `keyUsages` | [`KeyUsage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyusage)[] |

#### Returns

`Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21856

___

### sign

▸ **sign**(`algorithm`, `key`, `data`): `Promise`\<`ArrayBuffer`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/sign)

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`EcdsaParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EcdsaParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`RsaPssParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaPssParams) |
| `key` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |
| `data` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21858

___

### unwrapKey

▸ **unwrapKey**(`format`, `wrappedKey`, `unwrappingKey`, `unwrapAlgorithm`, `unwrappedKeyAlgorithm`, `extractable`, `keyUsages`): `Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/unwrapKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `format` | [`KeyFormat`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyformat) |
| `wrappedKey` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |
| `unwrappingKey` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |
| `unwrapAlgorithm` | [`AesCbcParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesCbcParams) \| [`AesCtrParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesCtrParams) \| [`AesGcmParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesGcmParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`RsaOaepParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaOaepParams) |
| `unwrappedKeyAlgorithm` | [`AesKeyAlgorithm`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesKeyAlgorithm) \| [`EcKeyImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EcKeyImportParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`HmacImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HmacImportParams) \| [`RsaHashedImportParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaHashedImportParams) |
| `extractable` | `boolean` |
| `keyUsages` | [`KeyUsage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyusage)[] |

#### Returns

`Promise`\<[`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21860

___

### verify

▸ **verify**(`algorithm`, `key`, `signature`, `data`): `Promise`\<`boolean`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/verify)

#### Parameters

| Name | Type |
| :------ | :------ |
| `algorithm` | [`EcdsaParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EcdsaParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`RsaPssParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaPssParams) |
| `key` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |
| `signature` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |
| `data` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`Promise`\<`boolean`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21862

___

### wrapKey

▸ **wrapKey**(`format`, `key`, `wrappingKey`, `wrapAlgorithm`): `Promise`\<`ArrayBuffer`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SubtleCrypto/wrapKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `format` | [`KeyFormat`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyformat) |
| `key` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |
| `wrappingKey` | [`CryptoKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cryptokey) |
| `wrapAlgorithm` | [`AesCbcParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesCbcParams) \| [`AesCtrParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesCtrParams) \| [`AesGcmParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AesGcmParams) \| [`AlgorithmIdentifier`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#algorithmidentifier) \| [`RsaOaepParams`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RsaOaepParams) |

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21864
