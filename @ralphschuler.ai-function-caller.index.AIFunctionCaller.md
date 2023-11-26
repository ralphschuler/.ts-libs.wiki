# Class: AIFunctionCaller

[@ralphschuler/ai-function-caller](../wiki/@ralphschuler.ai-function-caller).[index](../wiki/@ralphschuler.ai-function-caller.index).AIFunctionCaller

A class for calling AI functions and managing interactions.

**`Example`**

```ts
import { AIFunctionCaller } from "@withorbit/ai-function-caller";
import { AIFunction } from "@withorbit/ai-function-caller";

const functions: AIFunction<any>[] = [
 {
  name: "add",
  method: async (args: any) => {
  return args.a + args.b;
 }
];

const aiFunctionCaller = new AIFunctionCaller(functions);
const response = await aiFunctionCaller.query("What is 2 + 2?");
console.log(response); // 4
```

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller#constructor)

### Properties

- [functions](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller#functions)
- [messages](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller#messages)
- [openai](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller#openai)

### Methods

- [executeAIModel](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller#executeaimodel)
- [logMessage](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller#logmessage)
- [processAiFunctionCall](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller#processaifunctioncall)
- [processMessage](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller#processmessage)
- [query](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller#query)

## Constructors

### constructor

• **new AIFunctionCaller**(`functions`, `initialMessages?`): [`AIFunctionCaller`](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller)

Constructs an AIFunctionCaller instance.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `functions` | [`AIFunction`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunction)\<`any`\>[] | `undefined` | Array of AI functions. |
| `initialMessages` | [`Message`](../wiki/@ralphschuler.ai-function-caller.types.Message#message)[] | `[]` | Initial set of messages, defaults to an empty array. |

#### Returns

[`AIFunctionCaller`](../wiki/@ralphschuler.ai-function-caller.index.AIFunctionCaller)

#### Defined in

[packages/ai-function-caller/src/index.ts:40](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/index.ts#L40)

## Properties

### functions

• **functions**: [`AIFunction`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunction)\<`any`\>[]

#### Defined in

[packages/ai-function-caller/src/index.ts:32](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/index.ts#L32)

___

### messages

• **messages**: [`Message`](../wiki/@ralphschuler.ai-function-caller.types.Message#message)[] = `[]`

#### Defined in

[packages/ai-function-caller/src/index.ts:31](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/index.ts#L31)

___

### openai

• `Private` **openai**: [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI)

#### Defined in

[packages/ai-function-caller/src/index.ts:33](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/index.ts#L33)

## Methods

### executeAIModel

▸ **executeAIModel**(): `Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall)\>

Executes the AI model and returns the response.

#### Returns

`Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall)\>

A Promise resolving to MessageContent or AIFunctionCall.

#### Defined in

[packages/ai-function-caller/src/index.ts:59](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/index.ts#L59)

___

### logMessage

▸ **logMessage**(`message`): `void`

Logs a message to the message array.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | [`Message`](../wiki/@ralphschuler.ai-function-caller.types.Message#message) | The message to log. |

#### Returns

`void`

**`Example`**

```ts

```

#### Defined in

[packages/ai-function-caller/src/index.ts:51](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/index.ts#L51)

___

### processAiFunctionCall

▸ **processAiFunctionCall**(`aiFunctionCall`): `Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall)\>

Processes an AI function call and returns the response.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `aiFunctionCall` | [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall) | The AI function call to process. |

#### Returns

`Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall)\>

A Promise resolving to MessageContent or AIFunctionCall.

#### Defined in

[packages/ai-function-caller/src/index.ts:74](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/index.ts#L74)

___

### processMessage

▸ **processMessage**(`sender`, `role`, `content`): `Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall)\>

Processes a message, logs it, and returns the AI model's response.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `sender` | `string` | The sender of the message. |
| `role` | [`MessageRole`](../wiki/@ralphschuler.ai-function-caller.types.Message.MessageRole) | The role of the message sender. |
| `content` | `string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall) | The content of the message. |

#### Returns

`Promise`\<`string` \| [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall)\>

A Promise resolving to MessageContent or AIFunctionCall.

#### Defined in

[packages/ai-function-caller/src/index.ts:96](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/index.ts#L96)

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

**`Example`**

```ts
const response = await aiFunctionCaller.query("What is 2 + 2?");
console.log(response); // 4
```

#### Defined in

[packages/ai-function-caller/src/index.ts:121](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/index.ts#L121)
