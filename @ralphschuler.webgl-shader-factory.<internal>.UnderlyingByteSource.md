# Interface: UnderlyingByteSource

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).UnderlyingByteSource

## Table of contents

### Properties

- [autoAllocateChunkSize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingByteSource#autoallocatechunksize)
- [cancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingByteSource#cancel)
- [pull](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingByteSource#pull)
- [start](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingByteSource#start)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingByteSource#type)

## Properties

### autoAllocateChunkSize

• `Optional` **autoAllocateChunkSize**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1940

___

### cancel

• `Optional` **cancel**: [`UnderlyingSourceCancelCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingSourceCancelCallback)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1941

___

### pull

• `Optional` **pull**: (`controller`: [`ReadableByteStreamController`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablebytestreamcontroller)) => `void` \| [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`void`\>

#### Type declaration

▸ (`controller`): `void` \| [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`void`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `controller` | [`ReadableByteStreamController`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablebytestreamcontroller) |

##### Returns

`void` \| [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1942

___

### start

• `Optional` **start**: (`controller`: [`ReadableByteStreamController`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablebytestreamcontroller)) => `any`

#### Type declaration

▸ (`controller`): `any`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controller` | [`ReadableByteStreamController`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablebytestreamcontroller) |

##### Returns

`any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1943

___

### type

• **type**: ``"bytes"``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1944
