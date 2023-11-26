# Interface: UnderlyingDefaultSource\<R\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).UnderlyingDefaultSource

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |

## Table of contents

### Properties

- [cancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingDefaultSource#cancel)
- [pull](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingDefaultSource#pull)
- [start](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingDefaultSource#start)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingDefaultSource#type)

## Properties

### cancel

• `Optional` **cancel**: [`UnderlyingSourceCancelCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.UnderlyingSourceCancelCallback)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1948

___

### pull

• `Optional` **pull**: (`controller`: [`ReadableStreamDefaultController`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamdefaultcontroller)\<`R`\>) => `void` \| [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`void`\>

#### Type declaration

▸ (`controller`): `void` \| [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`void`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `controller` | [`ReadableStreamDefaultController`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamdefaultcontroller)\<`R`\> |

##### Returns

`void` \| [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1949

___

### start

• `Optional` **start**: (`controller`: [`ReadableStreamDefaultController`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamdefaultcontroller)\<`R`\>) => `any`

#### Type declaration

▸ (`controller`): `any`

##### Parameters

| Name | Type |
| :------ | :------ |
| `controller` | [`ReadableStreamDefaultController`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#readablestreamdefaultcontroller)\<`R`\> |

##### Returns

`any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1950

___

### type

• `Optional` **type**: `undefined`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:1951
