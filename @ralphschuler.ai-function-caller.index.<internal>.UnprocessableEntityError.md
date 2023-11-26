# Class: UnprocessableEntityError

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).UnprocessableEntityError

## Hierarchy

- [`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

  ↳ **`UnprocessableEntityError`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#constructor)

### Properties

- [cause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#cause)
- [code](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#code)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#error)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#headers)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#message)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#name)
- [param](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#param)
- [stack](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#stack)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#status)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#type)
- [prepareStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#preparestacktrace)
- [stackTraceLimit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#capturestacktrace)
- [generate](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError#generate)

## Constructors

### constructor

• **new UnprocessableEntityError**(`status`, `error`, `message`, `headers`): [`UnprocessableEntityError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `status` | `undefined` \| `number` |
| `error` | `undefined` \| [`Object`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#object) |
| `message` | `undefined` \| `string` |
| `headers` | `undefined` \| [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers) |

#### Returns

[`UnprocessableEntityError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.UnprocessableEntityError)

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#constructor)

#### Defined in

node_modules/openai/error.d.ts:11

## Properties

### cause

• `Optional` **cause**: `unknown`

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[cause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#cause)

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:24

___

### code

• `Readonly` **code**: `undefined` \| ``null`` \| `string`

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[code](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#code)

#### Defined in

node_modules/openai/error.d.ts:8

___

### error

• `Readonly` **error**: `undefined` \| [`Object`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#object)

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#error)

#### Defined in

node_modules/openai/error.d.ts:7

___

### headers

• `Readonly` **headers**: `undefined` \| [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#headers)

#### Defined in

node_modules/openai/error.d.ts:6

___

### message

• **message**: `string`

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#message)

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1076

___

### name

• **name**: `string`

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#name)

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1075

___

### param

• `Readonly` **param**: `undefined` \| ``null`` \| `string`

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[param](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#param)

#### Defined in

node_modules/openai/error.d.ts:9

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[stack](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#stack)

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1077

___

### status

• `Readonly` **status**: ``422``

#### Overrides

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#status)

#### Defined in

node_modules/openai/error.d.ts:49

___

### type

• `Readonly` **type**: `undefined` \| `string`

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#type)

#### Defined in

node_modules/openai/error.d.ts:10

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

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[prepareStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#preparestacktrace)

#### Defined in

node_modules/@types/node/globals.d.ts:11

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[stackTraceLimit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#stacktracelimit)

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

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[captureStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#capturestacktrace)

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

#### Inherited from

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[generate](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#generate)

#### Defined in

node_modules/openai/error.d.ts:13
