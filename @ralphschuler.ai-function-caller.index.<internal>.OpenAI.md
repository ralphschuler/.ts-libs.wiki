# Class: OpenAI

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).OpenAI

API Client for interfacing with the OpenAI API.

## Hierarchy

- [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient)

  ↳ **`OpenAI`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#constructor-1)

### Properties

- [\_options](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#_options-1)
- [apiKey](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#apikey-1)
- [audio](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#audio-2)
- [baseURL](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#baseurl-1)
- [beta](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#beta-2)
- [chat](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#chat-2)
- [completions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#completions-2)
- [edits](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#edits-2)
- [embeddings](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#embeddings-2)
- [files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#files-2)
- [fineTunes](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#finetunes-2)
- [fineTuning](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#finetuning-2)
- [httpAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#httpagent-1)
- [idempotencyHeader](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#idempotencyheader-1)
- [images](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#images-2)
- [maxRetries](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#maxretries-1)
- [models](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#models-2)
- [moderations](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#moderations-2)
- [organization](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#organization-1)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#timeout-1)
- [APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#apiconnectionerror-1)
- [APIConnectionTimeoutError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#apiconnectiontimeouterror-1)
- [APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#apierror-1)
- [APIUserAbortError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#apiuseraborterror-1)
- [AuthenticationError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#authenticationerror-1)
- [BadRequestError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#badrequesterror-1)
- [ConflictError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#conflicterror-1)
- [InternalServerError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#internalservererror-1)
- [NotFoundError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#notfounderror-1)
- [OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#openai-1)
- [OpenAIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#openaierror-1)
- [PermissionDeniedError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#permissiondeniederror-1)
- [RateLimitError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#ratelimiterror-1)
- [UnprocessableEntityError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#unprocessableentityerror-1)

### Methods

- [authHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#authheaders-1)
- [buildRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#buildrequest-1)
- [buildURL](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#buildurl-1)
- [defaultHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#defaultheaders-1)
- [defaultIdempotencyKey](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#defaultidempotencykey-1)
- [defaultQuery](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#defaultquery-1)
- [delete](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#delete-1)
- [fetchWithTimeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#fetchwithtimeout-1)
- [get](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#get-1)
- [getAPIList](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#getapilist-1)
- [getRequestClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#getrequestclient-1)
- [makeStatusError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#makestatuserror-1)
- [parseHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#parseheaders-1)
- [patch](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#patch-1)
- [post](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#post-1)
- [prepareRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#preparerequest-1)
- [put](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#put-1)
- [request](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#request-1)
- [requestAPIList](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestapilist-1)
- [stringifyQuery](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#stringifyquery-1)
- [validateHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#validateheaders-1)

## Constructors

### constructor

• **new OpenAI**(`«destructured»?`): [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI)

API Client for interfacing with the OpenAI API.

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [`ClientOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ClientOptions) |

#### Returns

[`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI)

#### Overrides

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#constructor)

#### Defined in

node_modules/openai/index.d.ts:88

## Properties

### \_options

• `Private` **\_options**: `any`

#### Defined in

node_modules/openai/index.d.ts:73

___

### apiKey

• **apiKey**: `string`

#### Defined in

node_modules/openai/index.d.ts:71

___

### audio

• **audio**: [`Audio`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio)

#### Defined in

node_modules/openai/index.d.ts:95

___

### baseURL

• **baseURL**: `string`

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[baseURL](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#baseurl)

#### Defined in

node_modules/openai/core.d.ts:62

___

### beta

• **beta**: [`Beta`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta)

#### Defined in

node_modules/openai/index.d.ts:100

___

### chat

• **chat**: [`Chat`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat)

#### Defined in

node_modules/openai/index.d.ts:90

___

### completions

• **completions**: [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions)

#### Defined in

node_modules/openai/index.d.ts:89

___

### edits

• **edits**: [`Edits`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits)

#### Defined in

node_modules/openai/index.d.ts:91

___

### embeddings

• **embeddings**: [`Embeddings`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings)

#### Defined in

node_modules/openai/index.d.ts:92

___

### files

• **files**: [`Files`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files)

#### Defined in

node_modules/openai/index.d.ts:93

___

### fineTunes

• **fineTunes**: [`FineTunes`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes)

#### Defined in

node_modules/openai/index.d.ts:99

___

### fineTuning

• **fineTuning**: [`FineTuning`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning)

#### Defined in

node_modules/openai/index.d.ts:98

___

### httpAgent

• **httpAgent**: `undefined` \| [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[httpAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#httpagent)

#### Defined in

node_modules/openai/core.d.ts:65

___

### idempotencyHeader

• `Protected` `Optional` **idempotencyHeader**: `string`

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[idempotencyHeader](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#idempotencyheader)

#### Defined in

node_modules/openai/core.d.ts:67

___

### images

• **images**: [`Images`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Images)

#### Defined in

node_modules/openai/index.d.ts:94

___

### maxRetries

• **maxRetries**: `number`

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[maxRetries](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#maxretries)

#### Defined in

node_modules/openai/core.d.ts:63

___

### models

• **models**: [`Models`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models)

#### Defined in

node_modules/openai/index.d.ts:97

___

### moderations

• **moderations**: [`Moderations`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations)

#### Defined in

node_modules/openai/index.d.ts:96

___

### organization

• **organization**: ``null`` \| `string`

#### Defined in

node_modules/openai/index.d.ts:72

___

### timeout

• **timeout**: `number`

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#timeout)

#### Defined in

node_modules/openai/core.d.ts:64

___

### APIConnectionError

▪ `Static` **APIConnectionError**: typeof [`APIConnectionError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError)

#### Defined in

node_modules/openai/index.d.ts:107

___

### APIConnectionTimeoutError

▪ `Static` **APIConnectionTimeoutError**: typeof [`APIConnectionTimeoutError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError)

#### Defined in

node_modules/openai/index.d.ts:108

___

### APIError

▪ `Static` **APIError**: typeof [`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

#### Defined in

node_modules/openai/index.d.ts:106

___

### APIUserAbortError

▪ `Static` **APIUserAbortError**: typeof [`APIUserAbortError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIUserAbortError)

#### Defined in

node_modules/openai/index.d.ts:109

___

### AuthenticationError

▪ `Static` **AuthenticationError**: typeof [`AuthenticationError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AuthenticationError)

#### Defined in

node_modules/openai/index.d.ts:114

___

### BadRequestError

▪ `Static` **BadRequestError**: typeof [`BadRequestError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BadRequestError)

#### Defined in

node_modules/openai/index.d.ts:113

___

### ConflictError

▪ `Static` **ConflictError**: typeof [`ConflictError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ConflictError)

#### Defined in

node_modules/openai/index.d.ts:111

___

### InternalServerError

▪ `Static` **InternalServerError**: typeof [`InternalServerError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.InternalServerError)

#### Defined in

node_modules/openai/index.d.ts:115

___

### NotFoundError

▪ `Static` **NotFoundError**: typeof [`NotFoundError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.NotFoundError)

#### Defined in

node_modules/openai/index.d.ts:110

___

### OpenAI

▪ `Static` **OpenAI**: typeof [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI)

#### Defined in

node_modules/openai/index.d.ts:104

___

### OpenAIError

▪ `Static` **OpenAIError**: typeof [`OpenAIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError)

#### Defined in

node_modules/openai/index.d.ts:105

___

### PermissionDeniedError

▪ `Static` **PermissionDeniedError**: typeof [`PermissionDeniedError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PermissionDeniedError)

#### Defined in

node_modules/openai/index.d.ts:116

___

### RateLimitError

▪ `Static` **RateLimitError**: typeof [`RateLimitError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RateLimitError)

#### Defined in

node_modules/openai/index.d.ts:112

___

### UnprocessableEntityError

▪ `Static` **UnprocessableEntityError**: typeof [`UnprocessableEntityError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError)

#### Defined in

node_modules/openai/index.d.ts:117

## Methods

### authHeaders

▸ **authHeaders**(`opts`): [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

#### Parameters

| Name | Type |
| :------ | :------ |
| `opts` | [`FinalRequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#finalrequestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

#### Overrides

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[authHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#authheaders)

#### Defined in

node_modules/openai/index.d.ts:103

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[buildRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#buildrequest)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[buildURL](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#buildurl)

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

#### Overrides

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[defaultHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#defaultheaders)

#### Defined in

node_modules/openai/index.d.ts:102

___

### defaultIdempotencyKey

▸ **defaultIdempotencyKey**(): `string`

#### Returns

`string`

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[defaultIdempotencyKey](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#defaultidempotencykey)

#### Defined in

node_modules/openai/core.d.ts:91

___

### defaultQuery

▸ **defaultQuery**(): `undefined` \| [`DefaultQuery`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#defaultquery)

#### Returns

`undefined` \| [`DefaultQuery`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#defaultquery)

#### Overrides

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[defaultQuery](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#defaultquery)

#### Defined in

node_modules/openai/index.d.ts:101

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[delete](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#delete)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[fetchWithTimeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#fetchwithtimeout)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[get](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#get)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[getAPIList](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#getapilist)

#### Defined in

node_modules/openai/core.d.ts:98

___

### getRequestClient

▸ **getRequestClient**(): [`RequestClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#requestclient)

#### Returns

[`RequestClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#requestclient)

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[getRequestClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#getrequestclient)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[makeStatusError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#makestatuserror)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[parseHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#parseheaders)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[patch](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#patch)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[post](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#post)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[prepareRequest](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#preparerequest)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[put](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#put)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[request](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#request)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[requestAPIList](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#requestapilist)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[stringifyQuery](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#stringifyquery)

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

#### Inherited from

[APIClient](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient).[validateHeaders](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient#validateheaders)

#### Defined in

node_modules/openai/core.d.ts:90
