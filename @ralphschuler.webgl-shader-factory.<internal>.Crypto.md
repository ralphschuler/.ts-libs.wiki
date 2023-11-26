# Interface: Crypto

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Crypto

Basic cryptography features available in the current context. It allows access to a cryptographically strong random number generator and to cryptographic primitives.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Crypto)

## Table of contents

### Properties

- [subtle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Crypto#subtle)

### Methods

- [getRandomValues](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Crypto#getrandomvalues)
- [randomUUID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Crypto#randomuuid)

## Properties

### subtle

• `Readonly` **subtle**: [`SubtleCrypto`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#subtlecrypto)

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Crypto/subtle)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5853

## Methods

### getRandomValues

▸ **getRandomValues**\<`T`\>(`array`): `T`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Crypto/getRandomValues)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``null`` \| [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `array` | `T` |

#### Returns

`T`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5855

___

### randomUUID

▸ **randomUUID**(): \`$\{string}-$\{string}-$\{string}-$\{string}-$\{string}\`

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Crypto/randomUUID)

#### Returns

\`$\{string}-$\{string}-$\{string}-$\{string}-$\{string}\`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5861
