# Interface: ReadableStreamBYOBReader

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ReadableStreamBYOBReader

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStreamBYOBReader)

## Hierarchy

- [`ReadableStreamGenericReader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamGenericReader)

  ↳ **`ReadableStreamBYOBReader`**

## Table of contents

### Properties

- [closed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamBYOBReader#closed)

### Methods

- [cancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamBYOBReader#cancel)
- [read](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamBYOBReader#read)
- [releaseLock](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableStreamBYOBReader#releaselock)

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

▸ **read**\<`T`\>(`view`): `Promise`\<[`ReadableStreamReadResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamreadresult)\<`T`\>\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStreamBYOBReader/read)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `view` | `T` |

#### Returns

`Promise`\<[`ReadableStreamReadResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamreadresult)\<`T`\>\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18516

___

### releaseLock

▸ **releaseLock**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableStreamBYOBReader/releaseLock)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18518
