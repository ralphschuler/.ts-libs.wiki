# Class: APIError

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).APIError

## Hierarchy

- [`OpenAIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError)

  ↳ **`APIError`**

  ↳↳ [`APIConnectionError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError)

  ↳↳ [`APIUserAbortError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIUserAbortError)

  ↳↳ [`NotFoundError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.NotFoundError)

  ↳↳ [`ConflictError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ConflictError)

  ↳↳ [`RateLimitError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RateLimitError)

  ↳↳ [`BadRequestError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BadRequestError)

  ↳↳ [`AuthenticationError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AuthenticationError)

  ↳↳ [`InternalServerError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.InternalServerError)

  ↳↳ [`PermissionDeniedError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PermissionDeniedError)

  ↳↳ [`UnprocessableEntityError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#constructor)

### Properties

- [cause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#cause)
- [code](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#code)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#error)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#headers)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#message)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#name)
- [param](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#param)
- [stack](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#stack)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#status)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#type)
- [makeMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#makemessage)
- [prepareStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#preparestacktrace)
- [stackTraceLimit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#capturestacktrace)
- [generate](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#generate)

## Constructors

### constructor

• **new APIError**(`status`, `error`, `message`, `headers`): [`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `status` | `undefined` \| `number` |
| `error` | `undefined` \| [`Object`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#object) |
| `message` | `undefined` \| `string` |
| `headers` | `undefined` \| [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers) |

#### Returns

[`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

#### Overrides

[OpenAIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#constructor)

#### Defined in

node_modules/openai/error.d.ts:11

## Properties

### cause

• `Optional` **cause**: `unknown`

#### Inherited from

[OpenAIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError).[cause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#cause)

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:24

___

### code

• `Readonly` **code**: `undefined` \| ``null`` \| `string`

#### Defined in

node_modules/openai/error.d.ts:8

___

### error

• `Readonly` **error**: `undefined` \| [`Object`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#object)

#### Defined in

node_modules/openai/error.d.ts:7

___

### headers

• `Readonly` **headers**: `undefined` \| [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

#### Defined in

node_modules/openai/error.d.ts:6

___

### message

• **message**: `string`

#### Inherited from

[OpenAIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError).[message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#message)

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1076

___

### name

• **name**: `string`

#### Inherited from

[OpenAIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError).[name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#name)

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1075

___

### param

• `Readonly` **param**: `undefined` \| ``null`` \| `string`

#### Defined in

node_modules/openai/error.d.ts:9

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

[OpenAIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError).[stack](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#stack)

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1077

___

### status

• `Readonly` **status**: `undefined` \| `number`

#### Defined in

node_modules/openai/error.d.ts:5

___

### type

• `Readonly` **type**: `undefined` \| `string`

#### Defined in

node_modules/openai/error.d.ts:10

___

### makeMessage

▪ `Private` `Static` **makeMessage**: `any`

#### Defined in

node_modules/openai/error.d.ts:12

___

### prepareStackTrace

▪ `Static` `Optional` **prepareStackTrace**: (`err`: [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error), `stackTraces`: [`CallSite`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CallSite)[]) => `any`

#### Type declaration

▸ (`err`, `stackTraces`): `any`

Optional override for formatting stack traces

##### Parameters

| Name | Type |
| :------ | :------ |
| `err` | [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error) |
| `stackTraces` | [`CallSite`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CallSite)[] |

##### Returns

`any`

**`See`**

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Inherited from

[OpenAIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError).[prepareStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#preparestacktrace)

#### Defined in

node_modules/@types/node/globals.d.ts:11

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

[OpenAIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError).[stackTraceLimit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#stacktracelimit)

#### Defined in

node_modules/@types/node/globals.d.ts:13

## Methods

### captureStackTrace

▸ **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Create .stack property on a target object

#### Parameters

| Name | Type |
| :------ | :------ |
| `targetObject` | `object` |
| `constructorOpt?` | `Function` |

#### Returns

`void`

#### Inherited from

[OpenAIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError).[captureStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError#capturestacktrace)

#### Defined in

node_modules/@types/node/globals.d.ts:4

___

### generate

▸ **generate**(`status`, `errorResponse`, `message`, `headers`): [`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `status` | `undefined` \| `number` |
| `errorResponse` | `undefined` \| [`Object`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#object) |
| `message` | `undefined` \| `string` |
| `headers` | `undefined` \| [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers) |

#### Returns

[`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

#### Defined in

node_modules/openai/error.d.ts:13
