# Class: Response

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).Response

## Hierarchy

- [`Body`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body)

  ↳ **`Response`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#constructor)

### Properties

- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#body)
- [bodyUsed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#bodyused)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#headers)
- [ok](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#ok)
- [redirected](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#redirected)
- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#size)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#status)
- [statusText](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#statustext)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#timeout)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#type)
- [url](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#url)

### Methods

- [arrayBuffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#arraybuffer)
- [blob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#blob)
- [buffer](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#buffer)
- [clone](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#clone)
- [json](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#json)
- [text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#text)
- [textConverted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#textconverted)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#error)
- [redirect](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response#redirect)

## Constructors

### constructor

• **new Response**(`body?`, `init?`): [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Parameters

| Name | Type |
| :------ | :------ |
| `body?` | [`BodyInit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bodyinit) |
| `init?` | [`ResponseInit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ResponseInit) |

#### Returns

[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Overrides

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#constructor)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:159

## Properties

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

### headers

• **headers**: [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Headers)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:163

___

### ok

• **ok**: `boolean`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:164

___

### redirected

• **redirected**: `boolean`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:165

___

### size

• **size**: `number`

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#size)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:134

___

### status

• **status**: `number`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:166

___

### statusText

• **statusText**: `string`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:167

___

### timeout

• **timeout**: `number`

#### Inherited from

[Body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body).[timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Body#timeout)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:137

___

### type

• **type**: [`ResponseType`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#responsetype)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:168

___

### url

• **url**: `string`

#### Defined in

node_modules/@types/node-fetch/index.d.ts:169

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

▸ **clone**(): [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Returns

[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:162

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

___

### error

▸ **error**(): [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Returns

[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:160

___

### redirect

▸ **redirect**(`url`, `status`): [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `status` | `number` |

#### Returns

[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)

#### Defined in

node_modules/@types/node-fetch/index.d.ts:161
