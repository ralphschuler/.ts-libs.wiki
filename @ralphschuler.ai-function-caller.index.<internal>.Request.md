# Class: Request

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).Request

## Hierarchy

- [`Body`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body)

  ↳ **`Request`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#constructor)

### Properties

- [agent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#agent)
- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#body)
- [bodyUsed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#bodyused)
- [compress](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#compress)
- [context](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#context)
- [counter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#counter)
- [follow](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#follow)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#headers)
- [hostname](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#hostname)
- [method](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#method)
- [port](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#port)
- [protocol](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#protocol)
- [redirect](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#redirect)
- [referrer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#referrer)
- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#size)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#timeout)
- [url](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#url)

### Methods

- [arrayBuffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#arraybuffer)
- [blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#blob)
- [buffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#buffer)
- [clone](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#clone)
- [json](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#json)
- [text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#text)
- [textConverted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request#textconverted)

## Constructors

### constructor

• **new Request**(`input`, `init?`): [`Request`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request)

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | [`RequestInfo`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#requestinfo) |
| `init?` | [`RequestInit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestInit) |

#### Returns

[`Request`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request)

#### Overrides

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#constructor)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:9

## Properties

### agent

• `Optional` **agent**: `boolean` \| [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent) \| (`parsedUrl`: [`URL`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.URL)) => `undefined` \| `boolean` \| [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:19

___

### body

• **body**: [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#body)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:130

___

### bodyUsed

• **bodyUsed**: `boolean`

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[bodyUsed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#bodyused)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:131

___

### compress

• **compress**: `boolean`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:20

___

### context

• **context**: [`RequestContext`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#requestcontext)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:11

___

### counter

• **counter**: `number`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:21

___

### follow

• **follow**: `number`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:22

___

### headers

• **headers**: [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:12

___

### hostname

• **hostname**: `string`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:23

___

### method

• **method**: `string`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:13

___

### port

• `Optional` **port**: `number`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:24

___

### protocol

• **protocol**: `string`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:25

___

### redirect

• **redirect**: [`RequestRedirect`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#requestredirect)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:14

___

### referrer

• **referrer**: `string`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:15

___

### size

• **size**: `number`

#### Overrides

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#size)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:26

___

### timeout

• **timeout**: `number`

#### Overrides

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#timeout)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:27

___

### url

• **url**: `string`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:16

## Methods

### arrayBuffer

▸ **arrayBuffer**(): `Promise`\<`ArrayBuffer`\>

#### Returns

`Promise`\<`ArrayBuffer`\>

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[arrayBuffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#arraybuffer)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:128

___

### blob

▸ **blob**(): `Promise`\<[`Blob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob)\>

#### Returns

`Promise`\<[`Blob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Blob)\>

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#blob)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:129

___

### buffer

▸ **buffer**(): `Promise`\<[`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\>

#### Returns

`Promise`\<[`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\>

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[buffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#buffer)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:132

___

### clone

▸ **clone**(): [`Request`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request)

#### Returns

[`Request`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Request)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:10

___

### json

▸ **json**(): `Promise`\<`any`\>

#### Returns

`Promise`\<`any`\>

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[json](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#json)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:133

___

### text

▸ **text**(): `Promise`\<`string`\>

#### Returns

`Promise`\<`string`\>

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#text)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:135

___

### textConverted

▸ **textConverted**(): `Promise`\<`string`\>

#### Returns

`Promise`\<`string`\>

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[textConverted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#textconverted)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:136
