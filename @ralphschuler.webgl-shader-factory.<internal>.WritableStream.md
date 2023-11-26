# Interface: WritableStream\<W\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).WritableStream

This Streams API interface provides a standard abstraction for writing streaming data to a destination, known as a sink. This object comes with built-in backpressure and queuing.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStream)

## Type parameters

| Name | Type |
| :------ | :------ |
| `W` | `any` |

## Table of contents

### Properties

- [locked](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStream#locked)

### Methods

- [abort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStream#abort)
- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStream#close)
- [getWriter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStream#getwriter)

## Properties

### locked

• `Readonly` **locked**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStream/locked)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26026

## Methods

### abort

▸ **abort**(`reason?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStream/abort)

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `any` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26028

___

### close

▸ **close**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStream/close)

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26030

___

### getWriter

▸ **getWriter**(): [`WritableStreamDefaultWriter`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#writablestreamdefaultwriter)\<`W`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStream/getWriter)

#### Returns

[`WritableStreamDefaultWriter`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#writablestreamdefaultwriter)\<`W`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26032
