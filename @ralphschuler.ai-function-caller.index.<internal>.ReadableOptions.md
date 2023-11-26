# Interface: ReadableOptions

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ReadableOptions

## Hierarchy

- **`ReadableOptions`**

  ↳ [`Options`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Options)

## Table of contents

### Properties

- [autoDestroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#autodestroy-1)
- [encoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#encoding-1)
- [highWaterMark](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#highwatermark-1)
- [objectMode](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#objectmode-1)

### Methods

- [destroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#destroy-1)
- [read](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableOptions#read-1)

## Properties

### autoDestroy

• `Optional` **autoDestroy**: `boolean`

#### Defined in

node_modules/form-data/index.d.ts:19

___

### encoding

• `Optional` **encoding**: `string`

#### Defined in

node_modules/form-data/index.d.ts:15

___

### highWaterMark

• `Optional` **highWaterMark**: `number`

#### Defined in

node_modules/form-data/index.d.ts:14

___

### objectMode

• `Optional` **objectMode**: `boolean`

#### Defined in

node_modules/form-data/index.d.ts:16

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

#### Defined in

node_modules/form-data/index.d.ts:17
