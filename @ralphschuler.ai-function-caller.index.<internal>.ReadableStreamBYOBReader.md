# Interface: ReadableStreamBYOBReader

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ReadableStreamBYOBReader

## Hierarchy

- [`ReadableStreamGenericReader`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamGenericReader)

  ↳ **`ReadableStreamBYOBReader`**

## Table of contents

### Properties

- [closed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBReader#closed-2)

### Methods

- [cancel](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBReader#cancel-2)
- [read](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBReader#read-2)
- [releaseLock](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamBYOBReader#releaselock-2)

## Properties

### closed

• `Readonly` **closed**: `Promise`\<`undefined`\>

#### Inherited from

[ReadableStreamGenericReader](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamGenericReader).[closed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamGenericReader#closed)

#### Defined in

node_modules/@types/node/stream/web.d.ts:65

## Methods

### cancel

▸ **cancel**(`reason?`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `any` |

#### Returns

`Promise`\<`void`\>

#### Inherited from

[ReadableStreamGenericReader](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamGenericReader).[cancel](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamGenericReader#cancel)

#### Defined in

node_modules/@types/node/stream/web.d.ts:66

___

### read

▸ **read**\<`T`\>(`view`): `Promise`\<[`ReadableStreamReadResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#readablestreamreadresult)\<`T`\>\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`ArrayBufferView`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ArrayBufferView) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `view` | `T` |

#### Returns

`Promise`\<[`ReadableStreamReadResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#readablestreamreadresult)\<`T`\>\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:167

___

### releaseLock

▸ **releaseLock**(): `void`

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream/web.d.ts:168
