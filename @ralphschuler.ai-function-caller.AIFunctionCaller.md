# Class: AIFunctionCaller

[@ralphschuler/ai-function-caller](../wiki/@ralphschuler.ai-function-caller).AIFunctionCaller

A class for calling AI functions and managing interactions.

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

Constructs an AIFunctionCaller instance.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `functions` | [`AIFunction`](../wiki/@ralphschuler.ai-function-caller#aifunction)\<`any`\>[] | `undefined` | Array of AI functions. |
| `initialMessages` | [`Message`](../wiki/@ralphschuler.ai-function-caller#message)[] | `[]` | Initial set of messages, defaults to an empty array. |

#### Returns

[`AIFunctionCaller`](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller)

#### Defined in

[index.ts:23](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/ai-function-caller/src/index.ts#L23)

## Properties

### functions

• **functions**: [`AIFunction`](../wiki/@ralphschuler.ai-function-caller#aifunction)\<`any`\>[]

#### Defined in

[index.ts:15](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/ai-function-caller/src/index.ts#L15)

___

### messages

• **messages**: [`Message`](../wiki/@ralphschuler.ai-function-caller#message)[] = `[]`

#### Defined in

[index.ts:14](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/ai-function-caller/src/index.ts#L14)

___

### openai

• `Private` **openai**: `OpenAI`

#### Defined in

[index.ts:16](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/ai-function-caller/src/index.ts#L16)

## Methods

### executeAIModel

▸ **executeAIModel**(): `Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller#aifunctioncall)\>

Executes the AI model and returns the response.

#### Returns

`Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller#aifunctioncall)\>

A Promise resolving to MessageContent or AIFunctionCall.

#### Defined in

[index.ts:41](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/ai-function-caller/src/index.ts#L41)

___

### logMessage

▸ **logMessage**(`message`): `void`

Logs a message to the message array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | [`Message`](../wiki/@ralphschuler.ai-function-caller#message) | The message to log. |

#### Returns

`void`

#### Defined in

[index.ts:33](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/ai-function-caller/src/index.ts#L33)

___

### processAiFunctionCall

▸ **processAiFunctionCall**(`aiFunctionCall`): `Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller#aifunctioncall)\>

Processes an AI function call and returns the response.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `aiFunctionCall` | [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller#aifunctioncall) | The AI function call to process. |

#### Returns

`Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller#aifunctioncall)\>

A Promise resolving to MessageContent or AIFunctionCall.

#### Defined in

[index.ts:56](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/ai-function-caller/src/index.ts#L56)

___

### processMessage

▸ **processMessage**(`sender`, `role`, `content`): `Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller#aifunctioncall)\>

Processes a message, logs it, and returns the AI model's response.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `sender` | `string` | The sender of the message. |
| `role` | [`MessageRole`](../wiki/@ralphschuler.ai-function-caller.MessageRole) | The role of the message sender. |
| `content` | `string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller#aifunctioncall) | The content of the message. |

#### Returns

`Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller#aifunctioncall)\>

A Promise resolving to MessageContent or AIFunctionCall.

#### Defined in

[index.ts:78](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/ai-function-caller/src/index.ts#L78)

___

### query

▸ **query**(`userMessage`): `Promise`\<`any`\>

Processes a user query and returns the response.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `userMessage` | `string` | The user message to process. |

#### Returns

`Promise`\<`any`\>

A Promise resolving to the response.

#### Defined in

[index.ts:98](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/ai-function-caller/src/index.ts#L98)
