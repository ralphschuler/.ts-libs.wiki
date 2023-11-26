# Interface: ClientRequestArgs

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ClientRequestArgs

## Hierarchy

- **`ClientRequestArgs`**

  ↳ [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestOptions)

## Table of contents

### Properties

- [\_defaultAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#_defaultagent)
- [agent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#agent)
- [auth](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#auth)
- [createConnection](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#createconnection)
- [defaultPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#defaultport)
- [family](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#family)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#headers)
- [hints](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#hints)
- [host](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#host)
- [hostname](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#hostname)
- [insecureHTTPParser](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#insecurehttpparser)
- [joinDuplicateHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#joinduplicateheaders)
- [localAddress](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#localaddress)
- [localPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#localport)
- [lookup](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#lookup)
- [maxHeaderSize](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#maxheadersize)
- [method](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#method)
- [path](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#path)
- [port](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#port)
- [protocol](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#protocol)
- [setHost](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#sethost)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#signal)
- [socketPath](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#socketpath)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#timeout)
- [uniqueHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientRequestArgs#uniqueheaders)

## Properties

### \_defaultAgent

• `Optional` **\_defaultAgent**: [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Defined in

node_modules/@types/node/http.d.ts:198

___

### agent

• `Optional` **agent**: `boolean` \| [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Defined in

node_modules/@types/node/http.d.ts:199

___

### auth

• `Optional` **auth**: ``null`` \| `string`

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

#### Defined in

node_modules/@types/node/http.d.ts:202

___

### defaultPort

• `Optional` **defaultPort**: `string` \| `number`

#### Defined in

node_modules/@types/node/http.d.ts:205

___

### family

• `Optional` **family**: `number`

#### Defined in

node_modules/@types/node/http.d.ts:206

___

### headers

• `Optional` **headers**: [`OutgoingHttpHeaders`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OutgoingHttpHeaders)

#### Defined in

node_modules/@types/node/http.d.ts:207

___

### hints

• `Optional` **hints**: `number`

#### Defined in

node_modules/@types/node/http.d.ts:208

___

### host

• `Optional` **host**: ``null`` \| `string`

#### Defined in

node_modules/@types/node/http.d.ts:209

___

### hostname

• `Optional` **hostname**: ``null`` \| `string`

#### Defined in

node_modules/@types/node/http.d.ts:210

___

### insecureHTTPParser

• `Optional` **insecureHTTPParser**: `boolean`

#### Defined in

node_modules/@types/node/http.d.ts:211

___

### joinDuplicateHeaders

• `Optional` **joinDuplicateHeaders**: `boolean`

#### Defined in

node_modules/@types/node/http.d.ts:228

___

### localAddress

• `Optional` **localAddress**: `string`

#### Defined in

node_modules/@types/node/http.d.ts:212

___

### localPort

• `Optional` **localPort**: `number`

#### Defined in

node_modules/@types/node/http.d.ts:213

___

### lookup

• `Optional` **lookup**: [`LookupFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#lookupfunction)

#### Defined in

node_modules/@types/node/http.d.ts:214

___

### maxHeaderSize

• `Optional` **maxHeaderSize**: `number`

**`Default`**

```ts
16384
```

#### Defined in

node_modules/@types/node/http.d.ts:218

___

### method

• `Optional` **method**: `string`

#### Defined in

node_modules/@types/node/http.d.ts:219

___

### path

• `Optional` **path**: ``null`` \| `string`

#### Defined in

node_modules/@types/node/http.d.ts:220

___

### port

• `Optional` **port**: ``null`` \| `string` \| `number`

#### Defined in

node_modules/@types/node/http.d.ts:221

___

### protocol

• `Optional` **protocol**: ``null`` \| `string`

#### Defined in

node_modules/@types/node/http.d.ts:222

___

### setHost

• `Optional` **setHost**: `boolean`

#### Defined in

node_modules/@types/node/http.d.ts:223

___

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

#### Defined in

node_modules/@types/node/http.d.ts:224

___

### socketPath

• `Optional` **socketPath**: `string`

#### Defined in

node_modules/@types/node/http.d.ts:225

___

### timeout

• `Optional` **timeout**: `number`

#### Defined in

node_modules/@types/node/http.d.ts:226

___

### uniqueHeaders

• `Optional` **uniqueHeaders**: (`string` \| `string`[])[]

#### Defined in

node_modules/@types/node/http.d.ts:227
