# Class: Body

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).Body

## Hierarchy

- **`Body`**

  ↳ [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

  ↳ [`Request`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#constructor)

### Properties

- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#body)
- [bodyUsed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#bodyused)
- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#size)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#timeout)

### Methods

- [arrayBuffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#arraybuffer)
- [blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#blob)
- [buffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#buffer)
- [json](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#json)
- [text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#text)
- [textConverted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#textconverted)

## Constructors

### constructor

• **new Body**(`body?`, `opts?`): [`Body`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body)

#### Parameters

| Name | Type |
| :------ | :------ |
| `body?` | `any` |
| `opts?` | `Object` |
| `opts.size?` | `number` |
| `opts.timeout?` | `number` |

#### Returns

[`Body`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:127

## Properties

### body

• **body**: [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:130

___

### bodyUsed

• **bodyUsed**: `boolean`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:131

___

### size

• **size**: `number`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:134

___

### timeout

• **timeout**: `number`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:137

## Methods

### arrayBuffer

▸ **arrayBuffer**(): `Promise`\<`ArrayBuffer`\>

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Defined in

node_modules/@types/node-fetch/index.d.ts:128

___

### blob

▸ **blob**(): `Promise`\<[`Blob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob)\>

#### Returns

`Promise`\<[`Blob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob)\>

#### Defined in

node_modules/@types/node-fetch/index.d.ts:129

___

### buffer

▸ **buffer**(): `Promise`\<[`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\>

#### Returns

`Promise`\<[`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\>

#### Defined in

node_modules/@types/node-fetch/index.d.ts:132

___

### json

▸ **json**(): `Promise`\<`any`\>

#### Returns

`Promise`\<`any`\>

#### Defined in

node_modules/@types/node-fetch/index.d.ts:133

___

### text

▸ **text**(): `Promise`\<`string`\>

#### Returns

`Promise`\<`string`\>

#### Defined in

node_modules/@types/node-fetch/index.d.ts:135

___

### textConverted

▸ **textConverted**(): `Promise`\<`string`\>

#### Returns

`Promise`\<`string`\>

#### Defined in

node_modules/@types/node-fetch/index.d.ts:136
