# Interface: ReadableStreamDefaultReader\<R\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ReadableStreamDefaultReader

## Type parameters

| Name | Type |
| :------ | :------ |
| `R` | `any` |

## Hierarchy

- [`ReadableStreamGenericReader`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamGenericReader)

  ↳ **`ReadableStreamDefaultReader`**

## Table of contents

### Properties

- [closed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamDefaultReader#closed-2)

### Methods

- [cancel](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamDefaultReader#cancel-2)
- [read](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamDefaultReader#read-2)
- [releaseLock](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStreamDefaultReader#releaselock-2)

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

▸ **read**(): `Promise`\<[`ReadableStreamDefaultReadResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#readablestreamdefaultreadresult)\<`R`\>\>

#### Returns

`Promise`\<[`ReadableStreamDefaultReadResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#readablestreamdefaultreadresult)\<`R`\>\>

#### Defined in

node_modules/@types/node/stream/web.d.ts:163

___

### releaseLock

▸ **releaseLock**(): `void`

#### Returns

`void`

#### Defined in

node_modules/@types/node/stream/web.d.ts:164
