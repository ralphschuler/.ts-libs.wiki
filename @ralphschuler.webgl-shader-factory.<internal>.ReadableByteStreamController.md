# Interface: ReadableByteStreamController

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ReadableByteStreamController

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableByteStreamController)

## Table of contents

### Properties

- [byobRequest](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableByteStreamController#byobrequest)
- [desiredSize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableByteStreamController#desiredsize)

### Methods

- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableByteStreamController#close)
- [enqueue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableByteStreamController#enqueue)
- [error](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ReadableByteStreamController#error)

## Properties

### byobRequest

• `Readonly` **byobRequest**: ``null`` \| [`ReadableStreamBYOBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreambyobrequest)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableByteStreamController/byobRequest)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18468

___

### desiredSize

• `Readonly` **desiredSize**: ``null`` \| `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableByteStreamController/desiredSize)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18470

## Methods

### close

▸ **close**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableByteStreamController/close)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18472

___

### enqueue

▸ **enqueue**(`chunk`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableByteStreamController/enqueue)

#### Parameters

| Name | Type |
| :------ | :------ |
| `chunk` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18474

___

### error

▸ **error**(`e?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ReadableByteStreamController/error)

#### Parameters

| Name | Type |
| :------ | :------ |
| `e?` | `any` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18476
