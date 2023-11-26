# Interface: AbstractChatCompletionRunnerEvents

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AbstractChatCompletionRunnerEvents

## Hierarchy

- **`AbstractChatCompletionRunnerEvents`**

  ↳ [`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents)

  ↳ [`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents)

## Table of contents

### Properties

- [abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#abort)
- [chatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#chatcompletion)
- [connect](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#connect)
- [end](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#end)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#error)
- [finalChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalchatcompletion)
- [finalContent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalcontent)
- [finalFunctionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalfunctioncall)
- [finalFunctionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalfunctioncallresult)
- [finalMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalmessage)
- [functionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#functioncall)
- [functionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#functioncallresult)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#message)
- [totalUsage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#totalusage)

## Properties

### abort

• **abort**: (`error`: [`APIUserAbortError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIUserAbortError)) => `void`

#### Type declaration

▸ (`error`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `error` | [`APIUserAbortError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIUserAbortError) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:109

___

### chatCompletion

• **chatCompletion**: (`completion`: [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)) => `void`

#### Type declaration

▸ (`completion`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `completion` | [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:101

___

### connect

• **connect**: () => `void`

#### Type declaration

▸ (): `void`

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:98

___

### end

• **end**: () => `void`

#### Type declaration

▸ (): `void`

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:110

___

### error

• **error**: (`error`: [`OpenAIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError)) => `void`

#### Type declaration

▸ (`error`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `error` | [`OpenAIError`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAIError) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:108

___

### finalChatCompletion

• **finalChatCompletion**: (`completion`: [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)) => `void`

#### Type declaration

▸ (`completion`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `completion` | [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:104

___

### finalContent

• **finalContent**: (`contentSnapshot`: `string`) => `void`

#### Type declaration

▸ (`contentSnapshot`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `contentSnapshot` | `string` |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:102

___

### finalFunctionCall

• **finalFunctionCall**: (`functionCall`: [`FunctionCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage.FunctionCall)) => `void`

#### Type declaration

▸ (`functionCall`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `functionCall` | [`FunctionCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage.FunctionCall) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:105

___

### finalFunctionCallResult

• **finalFunctionCallResult**: (`content`: `string`) => `void`

#### Type declaration

▸ (`content`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `content` | `string` |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:107

___

### finalMessage

• **finalMessage**: (`message`: [`ChatCompletionMessageParam`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletionmessageparam)) => `void`

#### Type declaration

▸ (`message`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `message` | [`ChatCompletionMessageParam`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletionmessageparam) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:103

___

### functionCall

• **functionCall**: (`functionCall`: [`FunctionCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage.FunctionCall)) => `void`

#### Type declaration

▸ (`functionCall`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `functionCall` | [`FunctionCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage.FunctionCall) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:99

___

### functionCallResult

• **functionCallResult**: (`content`: `string`) => `void`

#### Type declaration

▸ (`content`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `content` | `string` |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:106

___

### message

• **message**: (`message`: [`ChatCompletionMessageParam`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletionmessageparam)) => `void`

#### Type declaration

▸ (`message`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `message` | [`ChatCompletionMessageParam`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletionmessageparam) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:100

___

### totalUsage

• **totalUsage**: (`usage`: [`CompletionUsage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage)) => `void`

#### Type declaration

▸ (`usage`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `usage` | [`CompletionUsage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:111
