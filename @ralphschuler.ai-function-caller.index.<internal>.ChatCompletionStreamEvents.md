# Interface: ChatCompletionStreamEvents

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ChatCompletionStreamEvents

## Hierarchy

- [`AbstractChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents)

  ↳ **`ChatCompletionStreamEvents`**

## Table of contents

### Properties

- [abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#abort)
- [chatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#chatcompletion)
- [chunk](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#chunk)
- [connect](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#connect)
- [content](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#content)
- [end](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#end)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#error)
- [finalChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#finalchatcompletion)
- [finalContent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#finalcontent)
- [finalFunctionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#finalfunctioncall)
- [finalFunctionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#finalfunctioncallresult)
- [finalMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#finalmessage)
- [functionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#functioncall)
- [functionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#functioncallresult)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#message)
- [totalUsage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents#totalusage)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#abort)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[chatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#chatcompletion)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:101

___

### chunk

• **chunk**: (`chunk`: [`ChatCompletionChunk`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk), `snapshot`: [`ChatCompletionSnapshot`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionSnapshot)) => `void`

#### Type declaration

▸ (`chunk`, `snapshot`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `chunk` | [`ChatCompletionChunk`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk) |
| `snapshot` | [`ChatCompletionSnapshot`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionSnapshot) |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:7

___

### connect

• **connect**: () => `void`

#### Type declaration

▸ (): `void`

##### Returns

`void`

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[connect](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#connect)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:98

___

### content

• **content**: (`contentDelta`: `string`, `contentSnapshot`: `string`) => `void`

#### Type declaration

▸ (`contentDelta`, `contentSnapshot`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `contentDelta` | `string` |
| `contentSnapshot` | `string` |

##### Returns

`void`

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:6

___

### end

• **end**: () => `void`

#### Type declaration

▸ (): `void`

##### Returns

`void`

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[end](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#end)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#error)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[finalChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalchatcompletion)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[finalContent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalcontent)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[finalFunctionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalfunctioncall)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[finalFunctionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalfunctioncallresult)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[finalMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#finalmessage)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[functionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#functioncall)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[functionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#functioncallresult)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#message)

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

#### Inherited from

[AbstractChatCompletionRunnerEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents).[totalUsage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents#totalusage)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:111
