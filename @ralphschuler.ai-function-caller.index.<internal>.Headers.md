# Class: Headers

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).Headers

## Implements

- [`Iterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable)\<[`string`, `string`]\>

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#constructor)

### Methods

- [[iterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#%5Biterator%5D)
- [append](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#append)
- [delete](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#delete)
- [entries](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#entries)
- [forEach](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#foreach)
- [get](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#get)
- [has](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#has)
- [keys](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#keys)
- [raw](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#raw)
- [set](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#set)
- [values](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers#values)

## Constructors

### constructor

• **new Headers**(`init?`): [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers)

#### Parameters

| Name | Type |
| :------ | :------ |
| `init?` | [`HeadersInit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headersinit) |

#### Returns

[`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:95

## Methods

### [iterator]

▸ **[iterator]**(): [`Iterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterator)\<[`string`, `string`], `any`, `undefined`\>

#### Returns

[`Iterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterator)\<[`string`, `string`], `any`, `undefined`\>

#### Implementation of

[Iterable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable).[[iterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable#%5Biterator%5D)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:108

___

### append

▸ **append**(`name`, `value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `value` | `string` |

#### Returns

`void`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:97

___

### delete

▸ **delete**(`name`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`void`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:98

___

### entries

▸ **entries**(): [`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<[`string`, `string`]\>

#### Returns

[`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<[`string`, `string`]\>

#### Defined in

node_modules/@types/node-fetch/index.d.ts:105

___

### forEach

▸ **forEach**(`callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | (`value`: `string`, `name`: `string`) => `void` |

#### Returns

`void`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:96

___

### get

▸ **get**(`name`): ``null`` \| `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

``null`` \| `string`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:99

___

### has

▸ **has**(`name`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:100

___

### keys

▸ **keys**(): [`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<`string`\>

#### Returns

[`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<`string`\>

#### Defined in

node_modules/@types/node-fetch/index.d.ts:106

___

### raw

▸ **raw**(): `Object`

#### Returns

`Object`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:101

___

### set

▸ **set**(`name`, `value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `value` | `string` |

#### Returns

`void`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:102

___

### values

▸ **values**(): [`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<`string`\>

#### Returns

[`IterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IterableIterator)\<`string`\>

#### Defined in

node_modules/@types/node-fetch/index.d.ts:107
