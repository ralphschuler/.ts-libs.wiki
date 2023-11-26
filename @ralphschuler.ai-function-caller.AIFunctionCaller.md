# Class: AIFunctionCaller

[@ralphschuler/ai-function-caller](../wiki/@ralphschuler.ai-function-caller).AIFunctionCaller

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller#constructor)

### Properties

- [functions](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller#functions)
- [messages](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller#messages)
- [openai](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller#openai)

### Methods

- [executeAIModel](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller#executeaimodel)
- [logMessage](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller#logmessage)
- [processAiFunctionCall](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller#processaifunctioncall)
- [processMessage](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller#processmessage)
- [query](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller#query)

## Constructors

### constructor

• **new AIFunctionCaller**(`functions`, `initialMessages?`): [`AIFunctionCaller`](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `functions` | `AIFunction`\<`any`\>[] | `undefined` |
| `initialMessages` | `Message`[] | `[]` |

#### Returns

[`AIFunctionCaller`](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller)

#### Defined in

[index.ts:15](https://github.com/ralphschuler/ts-libs/blob/abff168/packages/ai-function-caller/src/index.ts#L15)

## Properties

### functions

• **functions**: `AIFunction`\<`any`\>[]

#### Defined in

[index.ts:12](https://github.com/ralphschuler/ts-libs/blob/abff168/packages/ai-function-caller/src/index.ts#L12)

___

### messages

• **messages**: `Message`[] = `[]`

#### Defined in

[index.ts:11](https://github.com/ralphschuler/ts-libs/blob/abff168/packages/ai-function-caller/src/index.ts#L11)

___

### openai

• `Private` **openai**: `OpenAI`

#### Defined in

[index.ts:13](https://github.com/ralphschuler/ts-libs/blob/abff168/packages/ai-function-caller/src/index.ts#L13)

## Methods

### executeAIModel

▸ **executeAIModel**(): `Promise`\<`string` \| `AIFunctionCall`\>

#### Returns

`Promise`\<`string` \| `AIFunctionCall`\>

#### Defined in

[index.ts:25](https://github.com/ralphschuler/ts-libs/blob/abff168/packages/ai-function-caller/src/index.ts#L25)

___

### logMessage

▸ **logMessage**(`message`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `Message` |

#### Returns

`void`

#### Defined in

[index.ts:21](https://github.com/ralphschuler/ts-libs/blob/abff168/packages/ai-function-caller/src/index.ts#L21)

___

### processAiFunctionCall

▸ **processAiFunctionCall**(`aiFunctionCall`): `Promise`\<`string` \| `AIFunctionCall`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `aiFunctionCall` | `AIFunctionCall` |

#### Returns

`Promise`\<`string` \| `AIFunctionCall`\>

#### Defined in

[index.ts:35](https://github.com/ralphschuler/ts-libs/blob/abff168/packages/ai-function-caller/src/index.ts#L35)

___

### processMessage

▸ **processMessage**(`sender`, `role`, `content`): `Promise`\<`string` \| `AIFunctionCall`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `sender` | `string` |
| `role` | `MessageRole` |
| `content` | `string` \| `AIFunctionCall` |

#### Returns

`Promise`\<`string` \| `AIFunctionCall`\>

#### Defined in

[index.ts:50](https://github.com/ralphschuler/ts-libs/blob/abff168/packages/ai-function-caller/src/index.ts#L50)

___

### query

▸ **query**(`userMessage`): `Promise`\<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userMessage` | `string` |

#### Returns

`Promise`\<`any`\>

#### Defined in

[index.ts:65](https://github.com/ralphschuler/ts-libs/blob/abff168/packages/ai-function-caller/src/index.ts#L65)
