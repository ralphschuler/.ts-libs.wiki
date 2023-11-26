# Interface: Options

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).Options

## Hierarchy

- [`ReadableOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions)

  ↳ **`Options`**

## Table of contents

### Properties

- [autoDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#autodestroy)
- [dataSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#datasize)
- [encoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#encoding)
- [highWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#highwatermark)
- [maxDataSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#maxdatasize)
- [objectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#objectmode)
- [pauseStreams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#pausestreams)
- [readable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#readable)
- [writable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#writable)

### Methods

- [destroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#destroy)
- [read](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options#read)

## Properties

### autoDestroy

• `Optional` **autoDestroy**: `boolean`

#### Inherited from

[ReadableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions).[autoDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#autodestroy-1)

#### Defined in

node_modules/form-data/index.d.ts:19

___

### dataSize

• `Optional` **dataSize**: `number`

#### Defined in

node_modules/form-data/index.d.ts:25

___

### encoding

• `Optional` **encoding**: `string`

#### Inherited from

[ReadableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions).[encoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#encoding-1)

#### Defined in

node_modules/form-data/index.d.ts:15

___

### highWaterMark

• `Optional` **highWaterMark**: `number`

#### Inherited from

[ReadableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions).[highWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#highwatermark-1)

#### Defined in

node_modules/form-data/index.d.ts:14

___

### maxDataSize

• `Optional` **maxDataSize**: `number`

#### Defined in

node_modules/form-data/index.d.ts:26

___

### objectMode

• `Optional` **objectMode**: `boolean`

#### Inherited from

[ReadableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions).[objectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#objectmode-1)

#### Defined in

node_modules/form-data/index.d.ts:16

___

### pauseStreams

• `Optional` **pauseStreams**: `boolean`

#### Defined in

node_modules/form-data/index.d.ts:27

___

### readable

• `Optional` **readable**: `boolean`

#### Defined in

node_modules/form-data/index.d.ts:24

___

### writable

• `Optional` **writable**: `boolean`

#### Defined in

node_modules/form-data/index.d.ts:23

## Methods

### destroy

▸ **destroy**(`this`, `error`, `callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) |
| `error` | ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error) |
| `callback` | (`error`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`void`

#### Inherited from

[ReadableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions).[destroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#destroy-1)

#### Defined in

node_modules/form-data/index.d.ts:18

___

### read

▸ **read**(`this`, `size`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `this` | [`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) |
| `size` | `number` |

#### Returns

`void`

#### Inherited from

[ReadableOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions).[read](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#read-1)

#### Defined in

node_modules/form-data/index.d.ts:17
