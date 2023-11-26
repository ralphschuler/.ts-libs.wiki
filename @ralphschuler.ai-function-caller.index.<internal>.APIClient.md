# Class: APIClient

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).APIClient

## Hierarchy

- **`APIClient`**

  ↳ [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI)

  ↳ [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#constructor)

### Properties

- [baseURL](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#baseurl)
- [calculateContentLength](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#calculatecontentlength)
- [calculateDefaultRetryTimeoutMillis](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#calculatedefaultretrytimeoutmillis)
- [fetch](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#fetch)
- [getUserAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#getuseragent)
- [httpAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#httpagent)
- [idempotencyHeader](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#idempotencyheader)
- [makeRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#makerequest)
- [maxRetries](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#maxretries)
- [methodRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#methodrequest)
- [retryRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#retryrequest)
- [shouldRetry](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#shouldretry)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#timeout)

### Methods

- [authHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#authheaders)
- [buildRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#buildrequest)
- [buildURL](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#buildurl)
- [defaultHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#defaultheaders)
- [defaultIdempotencyKey](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#defaultidempotencykey)
- [defaultQuery](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#defaultquery)
- [delete](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#delete)
- [fetchWithTimeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#fetchwithtimeout)
- [get](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#get)
- [getAPIList](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#getapilist)
- [getRequestClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#getrequestclient)
- [makeStatusError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#makestatuserror)
- [parseHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#parseheaders)
- [patch](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#patch)
- [post](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#post)
- [prepareRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#preparerequest)
- [put](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#put)
- [request](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#request)
- [requestAPIList](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#requestapilist)
- [stringifyQuery](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#stringifyquery)
- [validateHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#validateheaders)

## Constructors

### constructor

• **new APIClient**(`«destructured»`): [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient)

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Object` |
| › `baseURL` | `string` |
| › `fetch` | `undefined` \| [`Fetch`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#fetch) |
| › `httpAgent` | `undefined` \| [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent) |
| › `maxRetries?` | `number` |
| › `timeout` | `undefined` \| `number` |

#### Returns

[`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient)

#### Defined in

node_modules/openai/core.d.ts:68

## Properties

### baseURL

• **baseURL**: `string`

#### Defined in

node_modules/openai/core.d.ts:62

___

### calculateContentLength

• `Private` **calculateContentLength**: `any`

#### Defined in

node_modules/openai/core.d.ts:99

___

### calculateDefaultRetryTimeoutMillis

• `Private` **calculateDefaultRetryTimeoutMillis**: `any`

#### Defined in

node_modules/openai/core.d.ts:126

___

### fetch

• `Private` **fetch**: `any`

#### Defined in

node_modules/openai/core.d.ts:66

___

### getUserAgent

• `Private` **getUserAgent**: `any`

#### Defined in

node_modules/openai/core.d.ts:127

___

### httpAgent

• **httpAgent**: `undefined` \| [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Defined in

node_modules/openai/core.d.ts:65

___

### idempotencyHeader

• `Protected` `Optional` **idempotencyHeader**: `string`

#### Defined in

node_modules/openai/core.d.ts:67

___

### makeRequest

• `Private` **makeRequest**: `any`

#### Defined in

node_modules/openai/core.d.ts:118

___

### maxRetries

• **maxRetries**: `number`

#### Defined in

node_modules/openai/core.d.ts:63

___

### methodRequest

• `Private` **methodRequest**: `any`

#### Defined in

node_modules/openai/core.d.ts:97

___

### retryRequest

• `Private` **retryRequest**: `any`

#### Defined in

node_modules/openai/core.d.ts:125

___

### shouldRetry

• `Private` **shouldRetry**: `any`

#### Defined in

node_modules/openai/core.d.ts:124

___

### timeout

• **timeout**: `number`

#### Defined in

node_modules/openai/core.d.ts:64

## Methods

### authHeaders

▸ **authHeaders**(`opts`): [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

#### Parameters

| Name | Type |
| :------ | :------ |
| `opts` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

#### Defined in

node_modules/openai/core.d.ts:76

___

### buildRequest

▸ **buildRequest**\<`Req`\>(`options`): `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Req` | extends `Object` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<`Req`\> |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `req` | [`RequestInit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestInit) |
| `timeout` | `number` |
| `url` | `string` |

#### Defined in

node_modules/openai/core.d.ts:100

___

### buildURL

▸ **buildURL**\<`Req`\>(`path`, `query`): `string`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Req` | extends [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |
| `query` | `undefined` \| ``null`` \| `Req` |

#### Returns

`string`

#### Defined in

node_modules/openai/core.d.ts:120

___

### defaultHeaders

▸ **defaultHeaders**(`opts`): [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

Override this to add your own default headers, for example:

 {
   ...super.defaultHeaders(),
   Authorization: 'Bearer 123',
 }

#### Parameters

| Name | Type |
| :------ | :------ |
| `opts` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

#### Defined in

node_modules/openai/core.d.ts:85

___

### defaultIdempotencyKey

▸ **defaultIdempotencyKey**(): `string`

#### Returns

`string`

#### Defined in

node_modules/openai/core.d.ts:91

___

### defaultQuery

▸ **defaultQuery**(): `undefined` \| [`DefaultQuery`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#defaultquery)

#### Returns

`undefined` \| [`DefaultQuery`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#defaultquery)

#### Defined in

node_modules/openai/core.d.ts:86

___

### delete

▸ **delete**\<`Req`, `Rsp`\>(`path`, `opts?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Req` | extends `Object` |
| `Rsp` | `Rsp` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |
| `opts?` | [`PromiseOrValue`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#promiseorvalue)\<[`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<`Req`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Defined in

node_modules/openai/core.d.ts:96

___

### fetchWithTimeout

▸ **fetchWithTimeout**(`url`, `init`, `ms`, `controller`): `Promise`\<[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | [`RequestInfo`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#requestinfo) |
| `init` | `undefined` \| [`RequestInit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestInit) |
| `ms` | `number` |
| `controller` | [`AbortController`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortcontroller) |

#### Returns

`Promise`\<[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)\>

#### Defined in

node_modules/openai/core.d.ts:122

___

### get

▸ **get**\<`Req`, `Rsp`\>(`path`, `opts?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Req` | extends `Object` |
| `Rsp` | `Rsp` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |
| `opts?` | [`PromiseOrValue`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#promiseorvalue)\<[`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<`Req`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Defined in

node_modules/openai/core.d.ts:92

___

### getAPIList

▸ **getAPIList**\<`Item`, `PageClass`\>(`path`, `Page`, `opts?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<`PageClass`, `Item`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Item` | `Item` |
| `PageClass` | extends [`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\> = [`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |
| `Page` | (...`args`: `any`[]) => `PageClass` |
| `opts?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<`any`\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<`PageClass`, `Item`\>

#### Defined in

node_modules/openai/core.d.ts:98

___

### getRequestClient

▸ **getRequestClient**(): [`RequestClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#requestclient)

#### Returns

[`RequestClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#requestclient)

#### Defined in

node_modules/openai/core.d.ts:123

___

### makeStatusError

▸ **makeStatusError**(`status`, `error`, `message`, `headers`): [`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `status` | `undefined` \| `number` |
| `error` | `undefined` \| [`Object`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#object) |
| `message` | `undefined` \| `string` |
| `headers` | `undefined` \| [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers) |

#### Returns

[`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

#### Defined in

node_modules/openai/core.d.ts:116

___

### parseHeaders

▸ **parseHeaders**(`headers`): [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `headers` | `undefined` \| ``null`` \| [`HeadersInit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headersinit) |

#### Returns

[`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `string`\>

#### Defined in

node_modules/openai/core.d.ts:115

___

### patch

▸ **patch**\<`Req`, `Rsp`\>(`path`, `opts?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Req` | extends `Object` |
| `Rsp` | `Rsp` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |
| `opts?` | [`PromiseOrValue`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#promiseorvalue)\<[`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<`Req`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Defined in

node_modules/openai/core.d.ts:94

___

### post

▸ **post**\<`Req`, `Rsp`\>(`path`, `opts?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Req` | extends `Object` |
| `Rsp` | `Rsp` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |
| `opts?` | [`PromiseOrValue`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#promiseorvalue)\<[`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<`Req`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Defined in

node_modules/openai/core.d.ts:93

___

### prepareRequest

▸ **prepareRequest**(`request`, `«destructured»`): `Promise`\<`void`\>

Used as a callback for mutating the given `RequestInit` object.

This is useful for cases where you want to add certain headers based off of
the request properties, e.g. `method` or `url`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `request` | [`RequestInit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RequestInit) |
| `«destructured»` | `Object` |
| › `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |
| › `url` | `string` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/openai/core.d.ts:111

___

### put

▸ **put**\<`Req`, `Rsp`\>(`path`, `opts?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Req` | extends `Object` |
| `Rsp` | `Rsp` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |
| `opts?` | [`PromiseOrValue`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#promiseorvalue)\<[`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<`Req`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Defined in

node_modules/openai/core.d.ts:95

___

### request

▸ **request**\<`Req`, `Rsp`\>(`options`, `remainingRetries?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Req` | extends `Object` |
| `Rsp` | `Rsp` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`PromiseOrValue`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#promiseorvalue)\<[`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<`Req`\>\> |
| `remainingRetries?` | ``null`` \| `number` |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`Rsp`\>

#### Defined in

node_modules/openai/core.d.ts:117

___

### requestAPIList

▸ **requestAPIList**\<`Item`, `PageClass`\>(`Page`, `options`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<`PageClass`, `Item`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Item` | `unknown` |
| `PageClass` | extends [`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\> = [`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `Page` | (...`args`: [client: APIClient, response: Response, body: unknown, options: FinalRequestOptions\<Readable \| Record\<string, unknown\>\>]) => `PageClass` |
| `options` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<`PageClass`, `Item`\>

#### Defined in

node_modules/openai/core.d.ts:119

___

### stringifyQuery

▸ **stringifyQuery**(`query`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `query` | [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\> |

#### Returns

`string`

#### Defined in

node_modules/openai/core.d.ts:121

___

### validateHeaders

▸ **validateHeaders**(`headers`, `customHeaders`): `void`

Override this to add your own headers validation:

#### Parameters

| Name | Type |
| :------ | :------ |
| `headers` | [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers) |
| `customHeaders` | [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers) |

#### Returns

`void`

#### Defined in

node_modules/openai/core.d.ts:90
