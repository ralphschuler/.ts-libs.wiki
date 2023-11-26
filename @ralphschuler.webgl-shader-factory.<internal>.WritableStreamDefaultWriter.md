# Interface: WritableStreamDefaultWriter\<W\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).WritableStreamDefaultWriter

This Streams API interface is the object returned by WritableStream.getWriter() and once created locks the < writer to the WritableStream ensuring that no other streams can write to the underlying sink.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStreamDefaultWriter)

## Type parameters

| Name | Type |
| :------ | :------ |
| `W` | `any` |

## Table of contents

### Properties

- [closed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStreamDefaultWriter#closed)
- [desiredSize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStreamDefaultWriter#desiredsize)
- [ready](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStreamDefaultWriter#ready)

### Methods

- [abort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStreamDefaultWriter#abort)
- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStreamDefaultWriter#close)
- [releaseLock](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStreamDefaultWriter#releaselock)
- [write](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WritableStreamDefaultWriter#write)

## Properties

### closed

• `Readonly` **closed**: `Promise`\<`undefined`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStreamDefaultWriter/closed)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26064

___

### desiredSize

• `Readonly` **desiredSize**: ``null`` \| `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStreamDefaultWriter/desiredSize)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26066

___

### ready

• `Readonly` **ready**: `Promise`\<`undefined`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStreamDefaultWriter/ready)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26068

## Methods

### abort

▸ **abort**(`reason?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStreamDefaultWriter/abort)

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `any` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26070

___

### close

▸ **close**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStreamDefaultWriter/close)

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26072

___

### releaseLock

▸ **releaseLock**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStreamDefaultWriter/releaseLock)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26074

___

### write

▸ **write**(`chunk?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WritableStreamDefaultWriter/write)

#### Parameters

| Name | Type |
| :------ | :------ |
| `chunk?` | `W` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26076
