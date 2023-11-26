# Class: APIConnectionTimeoutError

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).APIConnectionTimeoutError

## Hierarchy

- [`APIConnectionError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError)

  ↳ **`APIConnectionTimeoutError`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#constructor)

### Properties

- [cause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#cause)
- [code](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#code)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#error)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#headers)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#message)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#name)
- [param](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#param)
- [stack](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#stack)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#status)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#type)
- [prepareStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#preparestacktrace)
- [stackTraceLimit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#capturestacktrace)
- [generate](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError#generate)

## Constructors

### constructor

• **new APIConnectionTimeoutError**(`«destructured»?`): [`APIConnectionTimeoutError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Object` |
| › `message?` | `string` |

#### Returns

[`APIConnectionTimeoutError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError)

#### Overrides

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#constructor)

#### Defined in

node_modules/openai/error.d.ts:29

## Properties

### cause

• `Optional` **cause**: `unknown`

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[cause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#cause)

#### Defined in

node_modules/typescript/lib/lib.es2022.error.d.ts:24

___

### code

• `Readonly` **code**: `undefined` \| ``null`` \| `string`

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[code](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#code)

#### Defined in

node_modules/openai/error.d.ts:8

___

### error

• `Readonly` **error**: `undefined` \| [`Object`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#object)

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#error)

#### Defined in

node_modules/openai/error.d.ts:7

___

### headers

• `Readonly` **headers**: `undefined` \| [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#headers)

#### Defined in

node_modules/openai/error.d.ts:6

___

### message

• **message**: `string`

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#message)

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1076

___

### name

• **name**: `string`

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#name)

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1075

___

### param

• `Readonly` **param**: `undefined` \| ``null`` \| `string`

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[param](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#param)

#### Defined in

node_modules/openai/error.d.ts:9

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[stack](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#stack)

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1077

___

### status

• `Readonly` **status**: `undefined`

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#status)

#### Defined in

node_modules/openai/error.d.ts:22

___

### type

• `Readonly` **type**: `undefined` \| `string`

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#type)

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

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[prepareStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#preparestacktrace)

#### Defined in

node_modules/@types/node/globals.d.ts:11

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[stackTraceLimit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#stacktracelimit)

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

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[captureStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#capturestacktrace)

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

[APIConnectionError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError).[generate](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#generate)

#### Defined in

node_modules/openai/error.d.ts:13
