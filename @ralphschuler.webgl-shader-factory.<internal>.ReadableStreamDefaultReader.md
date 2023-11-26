# Interface: ReadableStreamDefaultReader\<R\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ReadableStreamDefaultReader

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStreamDefaultReader)

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |

## Hierarchy

- [`ReadableStreamGenericReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamGenericReader)

  ↳ **`ReadableStreamDefaultReader`**

## Table of contents

### Properties

- [closed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamDefaultReader#closed)

### Methods

- [cancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamDefaultReader#cancel)
- [read](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamDefaultReader#read)
- [releaseLock](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamDefaultReader#releaselock)

## Properties

### closed

• `Readonly` **closed**: `Promise`\<`undefined`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStreamBYOBReader/closed)

#### Inherited from

[ReadableStreamGenericReader](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamGenericReader).[closed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamGenericReader#closed)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18573

## Methods

### cancel

▸ **cancel**(`reason?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStreamBYOBReader/cancel)

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `any` |

#### Returns

`Promise`\<`void`\>

#### Inherited from

[ReadableStreamGenericReader](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamGenericReader).[cancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamGenericReader#cancel)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18575

___

### read

▸ **read**(): `Promise`\<[`ReadableStreamReadResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamreadresult)\<`R`\>\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStreamDefaultReader/read)

#### Returns

`Promise`\<[`ReadableStreamReadResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamreadresult)\<`R`\>\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18561

___

### releaseLock

▸ **releaseLock**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStreamDefaultReader/releaseLock)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18563
