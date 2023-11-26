# Class: APIConnectionError

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).APIConnectionError

## Hierarchy

- [`APIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError)

  ↳ **`APIConnectionError`**

  ↳↳ [`APIConnectionTimeoutError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionTimeoutError)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#constructor)

### Properties

- [cause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#cause)
- [code](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#code)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#error)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#headers)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#message)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#name)
- [param](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#param)
- [stack](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#stack)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#status)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#type)
- [prepareStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#preparestacktrace)
- [stackTraceLimit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#capturestacktrace)
- [generate](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError#generate)

## Constructors

### constructor

• **new APIConnectionError**(`«destructured»`): [`APIConnectionError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Object` |
| › `cause?` | [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error) |
| › `message?` | `string` |

#### Returns

[`APIConnectionError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIConnectionError)

#### Overrides

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#constructor)

#### Defined in

node_modules/openai/error.d.ts:23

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

• `Readonly` **status**: `undefined`

#### Overrides

[APIError](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError).[status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIError#status)

#### Defined in

node_modules/openai/error.d.ts:22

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
