# Interface: SubmitOptions

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[FormData](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData).SubmitOptions

## Hierarchy

- [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions)

  ↳ **`SubmitOptions`**

## Table of contents

### Properties

- [\_defaultAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#_defaultagent)
- [agent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#agent)
- [auth](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#auth)
- [createConnection](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#createconnection)
- [defaultPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#defaultport)
- [family](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#family)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#headers)
- [hints](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#hints)
- [host](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#host)
- [hostname](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#hostname)
- [insecureHTTPParser](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#insecurehttpparser)
- [joinDuplicateHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#joinduplicateheaders)
- [localAddress](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#localaddress)
- [localPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#localport)
- [lookup](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#lookup)
- [maxHeaderSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#maxheadersize)
- [method](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#method)
- [path](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#path)
- [port](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#port)
- [protocol](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#protocol)
- [setHost](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#sethost)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#signal)
- [socketPath](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#socketpath)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#timeout)
- [uniqueHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions#uniqueheaders)

## Properties

### \_defaultAgent

• `Optional` **\_defaultAgent**: [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[_defaultAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#_defaultagent)

#### Defined in

node_modules/@types/node/http.d.ts:198

___

### agent

• `Optional` **agent**: `boolean` \| [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[agent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#agent)

#### Defined in

node_modules/@types/node/http.d.ts:199

___

### auth

• `Optional` **auth**: ``null`` \| `string`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[auth](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#auth)

#### Defined in

node_modules/@types/node/http.d.ts:200

___

### createConnection

• `Optional` **createConnection**: (`options`: [`ClientRequestArgs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs), `oncreate`: (`err`: [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error), `socket`: [`Socket`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Socket)) => `void`) => [`Socket`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Socket)

#### Type declaration

▸ (`options`, `oncreate`): [`Socket`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Socket)

##### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`ClientRequestArgs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs) |
| `oncreate` | (`err`: [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error), `socket`: [`Socket`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Socket)) => `void` |

##### Returns

[`Socket`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Socket)

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[createConnection](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#createconnection)

#### Defined in

node_modules/@types/node/http.d.ts:202

___

### defaultPort

• `Optional` **defaultPort**: `string` \| `number`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[defaultPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#defaultport)

#### Defined in

node_modules/@types/node/http.d.ts:205

___

### family

• `Optional` **family**: `number`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[family](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#family)

#### Defined in

node_modules/@types/node/http.d.ts:206

___

### headers

• `Optional` **headers**: [`OutgoingHttpHeaders`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OutgoingHttpHeaders)

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#headers)

#### Defined in

node_modules/@types/node/http.d.ts:207

___

### hints

• `Optional` **hints**: `number`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[hints](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#hints)

#### Defined in

node_modules/@types/node/http.d.ts:208

___

### host

• `Optional` **host**: ``null`` \| `string`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[host](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#host)

#### Defined in

node_modules/@types/node/http.d.ts:209

___

### hostname

• `Optional` **hostname**: ``null`` \| `string`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[hostname](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#hostname)

#### Defined in

node_modules/@types/node/http.d.ts:210

___

### insecureHTTPParser

• `Optional` **insecureHTTPParser**: `boolean`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[insecureHTTPParser](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#insecurehttpparser)

#### Defined in

node_modules/@types/node/http.d.ts:211

___

### joinDuplicateHeaders

• `Optional` **joinDuplicateHeaders**: `boolean`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[joinDuplicateHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#joinduplicateheaders)

#### Defined in

node_modules/@types/node/http.d.ts:228

___

### localAddress

• `Optional` **localAddress**: `string`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[localAddress](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#localaddress)

#### Defined in

node_modules/@types/node/http.d.ts:212

___

### localPort

• `Optional` **localPort**: `number`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[localPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#localport)

#### Defined in

node_modules/@types/node/http.d.ts:213

___

### lookup

• `Optional` **lookup**: [`LookupFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#lookupfunction)

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[lookup](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#lookup)

#### Defined in

node_modules/@types/node/http.d.ts:214

___

### maxHeaderSize

• `Optional` **maxHeaderSize**: `number`

**`Default`**

```ts
16384
```

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[maxHeaderSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#maxheadersize)

#### Defined in

node_modules/@types/node/http.d.ts:218

___

### method

• `Optional` **method**: `string`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[method](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#method)

#### Defined in

node_modules/@types/node/http.d.ts:219

___

### path

• `Optional` **path**: ``null`` \| `string`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[path](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#path)

#### Defined in

node_modules/@types/node/http.d.ts:220

___

### port

• `Optional` **port**: ``null`` \| `string` \| `number`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[port](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#port)

#### Defined in

node_modules/@types/node/http.d.ts:221

___

### protocol

• `Optional` **protocol**: ``"http:"`` \| ``"https:"``

#### Overrides

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[protocol](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#protocol)

#### Defined in

node_modules/form-data/index.d.ts:60

___

### setHost

• `Optional` **setHost**: `boolean`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[setHost](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#sethost)

#### Defined in

node_modules/@types/node/http.d.ts:223

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#signal)

#### Defined in

node_modules/@types/node/http.d.ts:224

___

### socketPath

• `Optional` **socketPath**: `string`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[socketPath](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#socketpath)

#### Defined in

node_modules/@types/node/http.d.ts:225

___

### timeout

• `Optional` **timeout**: `number`

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#timeout)

#### Defined in

node_modules/@types/node/http.d.ts:226

___

### uniqueHeaders

• `Optional` **uniqueHeaders**: (`string` \| `string`[])[]

#### Inherited from

[RequestOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions).[uniqueHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#uniqueheaders)

#### Defined in

node_modules/@types/node/http.d.ts:227
