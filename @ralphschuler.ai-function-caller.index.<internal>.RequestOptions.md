# Interface: RequestOptions

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).RequestOptions

## Hierarchy

- [`ClientRequestArgs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs)

  ↳ **`RequestOptions`**

  ↳↳ [`SubmitOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FormData.SubmitOptions)

## Table of contents

### Properties

- [\_defaultAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#_defaultagent)
- [agent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#agent)
- [auth](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#auth)
- [createConnection](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#createconnection)
- [defaultPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#defaultport)
- [family](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#family)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#headers)
- [hints](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#hints)
- [host](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#host)
- [hostname](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#hostname)
- [insecureHTTPParser](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#insecurehttpparser)
- [joinDuplicateHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#joinduplicateheaders)
- [localAddress](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#localaddress)
- [localPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#localport)
- [lookup](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#lookup)
- [maxHeaderSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#maxheadersize)
- [method](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#method)
- [path](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#path)
- [port](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#port)
- [protocol](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#protocol)
- [setHost](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#sethost)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#signal)
- [socketPath](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#socketpath)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#timeout)
- [uniqueHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions#uniqueheaders)

## Properties

### \_defaultAgent

• `Optional` **\_defaultAgent**: [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[_defaultAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#_defaultagent)

#### Defined in

node_modules/@types/node/http.d.ts:198

___

### agent

• `Optional` **agent**: `boolean` \| [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[agent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#agent)

#### Defined in

node_modules/@types/node/http.d.ts:199

___

### auth

• `Optional` **auth**: ``null`` \| `string`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[auth](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#auth)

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

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[createConnection](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#createconnection)

#### Defined in

node_modules/@types/node/http.d.ts:202

___

### defaultPort

• `Optional` **defaultPort**: `string` \| `number`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[defaultPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#defaultport)

#### Defined in

node_modules/@types/node/http.d.ts:205

___

### family

• `Optional` **family**: `number`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[family](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#family)

#### Defined in

node_modules/@types/node/http.d.ts:206

___

### headers

• `Optional` **headers**: [`OutgoingHttpHeaders`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OutgoingHttpHeaders)

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#headers)

#### Defined in

node_modules/@types/node/http.d.ts:207

___

### hints

• `Optional` **hints**: `number`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[hints](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#hints)

#### Defined in

node_modules/@types/node/http.d.ts:208

___

### host

• `Optional` **host**: ``null`` \| `string`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[host](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#host)

#### Defined in

node_modules/@types/node/http.d.ts:209

___

### hostname

• `Optional` **hostname**: ``null`` \| `string`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[hostname](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#hostname)

#### Defined in

node_modules/@types/node/http.d.ts:210

___

### insecureHTTPParser

• `Optional` **insecureHTTPParser**: `boolean`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[insecureHTTPParser](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#insecurehttpparser)

#### Defined in

node_modules/@types/node/http.d.ts:211

___

### joinDuplicateHeaders

• `Optional` **joinDuplicateHeaders**: `boolean`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[joinDuplicateHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#joinduplicateheaders)

#### Defined in

node_modules/@types/node/http.d.ts:228

___

### localAddress

• `Optional` **localAddress**: `string`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[localAddress](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#localaddress)

#### Defined in

node_modules/@types/node/http.d.ts:212

___

### localPort

• `Optional` **localPort**: `number`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[localPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#localport)

#### Defined in

node_modules/@types/node/http.d.ts:213

___

### lookup

• `Optional` **lookup**: [`LookupFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#lookupfunction)

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[lookup](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#lookup)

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

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[maxHeaderSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#maxheadersize)

#### Defined in

node_modules/@types/node/http.d.ts:218

___

### method

• `Optional` **method**: `string`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[method](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#method)

#### Defined in

node_modules/@types/node/http.d.ts:219

___

### path

• `Optional` **path**: ``null`` \| `string`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[path](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#path)

#### Defined in

node_modules/@types/node/http.d.ts:220

___

### port

• `Optional` **port**: ``null`` \| `string` \| `number`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[port](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#port)

#### Defined in

node_modules/@types/node/http.d.ts:221

___

### protocol

• `Optional` **protocol**: ``null`` \| `string`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[protocol](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#protocol)

#### Defined in

node_modules/@types/node/http.d.ts:222

___

### setHost

• `Optional` **setHost**: `boolean`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[setHost](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#sethost)

#### Defined in

node_modules/@types/node/http.d.ts:223

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#signal)

#### Defined in

node_modules/@types/node/http.d.ts:224

___

### socketPath

• `Optional` **socketPath**: `string`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[socketPath](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#socketpath)

#### Defined in

node_modules/@types/node/http.d.ts:225

___

### timeout

• `Optional` **timeout**: `number`

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#timeout)

#### Defined in

node_modules/@types/node/http.d.ts:226

___

### uniqueHeaders

• `Optional` **uniqueHeaders**: (`string` \| `string`[])[]

#### Inherited from

[ClientRequestArgs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs).[uniqueHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#uniqueheaders)

#### Defined in

node_modules/@types/node/http.d.ts:227
