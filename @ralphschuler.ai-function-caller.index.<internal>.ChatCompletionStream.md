# Class: ChatCompletionStream

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ChatCompletionStream

## Hierarchy

- [`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents)\>

  ↳ **`ChatCompletionStream`**

  ↳↳ [`ChatCompletionStreamingRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamingRunner)

## Implements

- [`AsyncIterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable)\<[`ChatCompletionChunk`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk)\>

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream##private)
- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream##private-1)
- [\_chatCompletions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_chatcompletions)
- [controller](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#controller)
- [messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#messages)

### Accessors

- [aborted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#aborted)
- [currentChatCompletionSnapshot](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#currentchatcompletionsnapshot)
- [ended](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#ended)
- [errored](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#errored)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#%5Basynciterator%5D)
- [\_addChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_addchatcompletion)
- [\_addMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_addmessage)
- [\_connected](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_connected)
- [\_createChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_createchatcompletion)
- [\_emit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_emit)
- [\_emitFinal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_emitfinal)
- [\_fromReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_fromreadablestream)
- [\_run](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_run)
- [\_runChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_runchatcompletion)
- [\_runFunctions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_runfunctions)
- [\_runTools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#_runtools)
- [abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#abort)
- [allChatCompletions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#allchatcompletions)
- [done](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#done)
- [emitted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#emitted)
- [finalChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#finalchatcompletion)
- [finalContent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#finalcontent)
- [finalFunctionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#finalfunctioncall)
- [finalFunctionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#finalfunctioncallresult)
- [finalMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#finalmessage)
- [off](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#off)
- [on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#on)
- [once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#once)
- [toReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#toreadablestream)
- [totalUsage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#totalusage)
- [createChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#createchatcompletion)
- [fromReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream#fromreadablestream)

## Constructors

### constructor

• **new ChatCompletionStream**(): [`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

#### Returns

[`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#constructor)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:18

## Properties

### #private

• `Private` **#private**: `any`

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner##private)

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:13

___

### #private

• `Private` **#private**: `any`

#### Inherited from

AbstractChatCompletionRunner.#private

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:14

___

### \_chatCompletions

• `Protected` **\_chatCompletions**: [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)[]

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_chatCompletions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_chatcompletions)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:16

___

### controller

• **controller**: [`AbortController`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortcontroller)

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[controller](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#controller)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:15

___

### messages

• **messages**: [`ChatCompletionMessageParam`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletionmessageparam)[]

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#messages)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:17

## Accessors

### aborted

• `get` **aborted**(): `boolean`

#### Returns

`boolean`

#### Inherited from

AbstractChatCompletionRunner.aborted

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:25

___

### currentChatCompletionSnapshot

• `get` **currentChatCompletionSnapshot**(): `undefined` \| [`ChatCompletionSnapshot`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionSnapshot)

#### Returns

`undefined` \| [`ChatCompletionSnapshot`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionSnapshot)

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:14

___

### ended

• `get` **ended**(): `boolean`

#### Returns

`boolean`

#### Inherited from

AbstractChatCompletionRunner.ended

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:23

___

### errored

• `get` **errored**(): `boolean`

#### Returns

`boolean`

#### Inherited from

AbstractChatCompletionRunner.errored

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:24

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator)\<[`ChatCompletionChunk`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk), `any`, `undefined`\>

#### Returns

[`AsyncIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterator)\<[`ChatCompletionChunk`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionChunk), `any`, `undefined`\>

#### Implementation of

[AsyncIterable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable#%5Basynciterator%5D)

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:26

___

### \_addChatCompletion

▸ **_addChatCompletion**(`chatCompletion`): [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)

#### Parameters

| Name | Type |
| :------ | :------ |
| `chatCompletion` | [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion) |

#### Returns

[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_addChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_addchatcompletion)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:20

___

### \_addMessage

▸ **_addMessage**(`message`, `emit?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | [`ChatCompletionMessageParam`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletionmessageparam) |
| `emit?` | `boolean` |

#### Returns

`void`

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_addMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_addmessage)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:21

___

### \_connected

▸ **_connected**(): `void`

#### Returns

`void`

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_connected](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_connected)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:22

___

### \_createChatCompletion

▸ **_createChatCompletion**(`completions`, `params`, `options?`): `Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `completions` | [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions) |
| `params` | [`ChatCompletionCreateParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletioncreateparams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

`Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

#### Overrides

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_createChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_createchatcompletion)

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:24

___

### \_emit

▸ **_emit**\<`Event`\>(`event`, `...args`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `...args` | [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\>\> |

#### Returns

`void`

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_emit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_emit)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:85

___

### \_emitFinal

▸ **_emitFinal**(): `void`

#### Returns

`void`

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_emitFinal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_emitfinal)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:86

___

### \_fromReadableStream

▸ **_fromReadableStream**(`readableStream`, `options?`): `Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `readableStream` | [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)\<`any`\> |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

`Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:25

___

### \_run

▸ **_run**(`executor`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `executor` | () => `Promise`\<`any`\> |

#### Returns

`void`

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_run](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_run)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:19

___

### \_runChatCompletion

▸ **_runChatCompletion**(`completions`, `params`, `options?`): `Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `completions` | [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions) |
| `params` | [`ChatCompletionCreateParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletioncreateparams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

`Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_runChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_runchatcompletion)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:88

___

### \_runFunctions

▸ **_runFunctions**\<`FunctionsArgs`\>(`completions`, `params`, `options?`): `Promise`\<`void`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `FunctionsArgs` | extends [`BaseFunctionsArgs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#basefunctionsargs) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `completions` | [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions) |
| `params` | [`ChatCompletionFunctionRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletionfunctionrunnerparams)\<`FunctionsArgs`\> \| [`ChatCompletionStreamingFunctionRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletionstreamingfunctionrunnerparams)\<`FunctionsArgs`\> |
| `options?` | [`RunnerOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions) |

#### Returns

`Promise`\<`void`\>

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_runFunctions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_runfunctions)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:89

___

### \_runTools

▸ **_runTools**\<`FunctionsArgs`\>(`completions`, `params`, `options?`): `Promise`\<`void`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `FunctionsArgs` | extends [`BaseFunctionsArgs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#basefunctionsargs) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `completions` | [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions) |
| `params` | [`ChatCompletionToolRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletiontoolrunnerparams)\<`FunctionsArgs`\> \| [`ChatCompletionStreamingToolRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletionstreamingtoolrunnerparams)\<`FunctionsArgs`\> |
| `options?` | [`RunnerOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions) |

#### Returns

`Promise`\<`void`\>

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_runTools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_runtools)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:90

___

### abort

▸ **abort**(): `void`

#### Returns

`void`

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#abort)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:26

___

### allChatCompletions

▸ **allChatCompletions**(): [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)[]

#### Returns

[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)[]

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[allChatCompletions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#allchatcompletions)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:84

___

### done

▸ **done**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[done](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#done)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:61

___

### emitted

▸ **emitted**\<`Event`\>(`event`): `Promise`\<[`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\>\> extends [`Param`] ? `Param` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\>\> extends [] ? `void` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\>\>\>

This is similar to `.once()`, but returns a Promise that resolves the next time
the event is triggered, instead of calling a listener callback.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |

#### Returns

`Promise`\<[`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\>\> extends [`Param`] ? `Param` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\>\> extends [] ? `void` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\>\>\>

a Promise that resolves the next time given event is triggered,
or rejects if an error is emitted.  (If you request the 'error' event,
returns a promise that resolves with the error).

Example:

  const message = await stream.emitted('message') // rejects if the stream errors

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[emitted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#emitted)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:60

___

### finalChatCompletion

▸ **finalChatCompletion**(): `Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

#### Returns

`Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

a promise that resolves with the final ChatCompletion, or rejects
if an error occurred or the stream ended prematurely without producing a ChatCompletion.

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[finalChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalchatcompletion)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:66

___

### finalContent

▸ **finalContent**(): `Promise`\<``null`` \| `string`\>

#### Returns

`Promise`\<``null`` \| `string`\>

a promise that resolves with the content of the final ChatCompletionMessage, or rejects
if an error occurred or the stream ended prematurely without producing a ChatCompletionMessage.

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[finalContent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalcontent)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:71

___

### finalFunctionCall

▸ **finalFunctionCall**(): `Promise`\<`undefined` \| [`FunctionCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage.FunctionCall)\>

#### Returns

`Promise`\<`undefined` \| [`FunctionCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage.FunctionCall)\>

a promise that resolves with the content of the final FunctionCall, or rejects
if an error occurred or the stream ended prematurely without producing a ChatCompletionMessage.

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[finalFunctionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalfunctioncall)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:81

___

### finalFunctionCallResult

▸ **finalFunctionCallResult**(): `Promise`\<`undefined` \| `string`\>

#### Returns

`Promise`\<`undefined` \| `string`\>

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[finalFunctionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalfunctioncallresult)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:82

___

### finalMessage

▸ **finalMessage**(): `Promise`\<[`ChatCompletionMessage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage)\>

#### Returns

`Promise`\<[`ChatCompletionMessage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage)\>

a promise that resolves with the the final assistant ChatCompletionMessage response,
or rejects if an error occurred or the stream ended prematurely without producing a ChatCompletionMessage.

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[finalMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalmessage)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:76

___

### off

▸ **off**\<`Event`\>(`event`, `listener`): [`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

Removes the specified listener from the listener array for the event.
off() will remove, at most, one instance of a listener from the listener array. If any single
listener has been added multiple times to the listener array for the specified event, then
off() must be called multiple times to remove each instance.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `listener` | [`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\> |

#### Returns

[`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

this ChatCompletionStream, so that calls can be chained

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[off](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#off)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:42

___

### on

▸ **on**\<`Event`\>(`event`, `listener`): [`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

Adds the listener function to the end of the listeners array for the event.
No checks are made to see if the listener has already been added. Multiple calls passing
the same combination of event and listener will result in the listener being added, and
called, multiple times.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `listener` | [`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\> |

#### Returns

[`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

this ChatCompletionStream, so that calls can be chained

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#on)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:34

___

### once

▸ **once**\<`Event`\>(`event`, `listener`): [`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

Adds a one-time listener function for the event. The next time the event is triggered,
this listener is removed and then invoked.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `listener` | [`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionStreamEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamEvents), `Event`\> |

#### Returns

[`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

this ChatCompletionStream, so that calls can be chained

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#once)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:48

___

### toReadableStream

▸ **toReadableStream**(): [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)\<`any`\>

#### Returns

[`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)\<`any`\>

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:27

___

### totalUsage

▸ **totalUsage**(): `Promise`\<[`CompletionUsage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage)\>

#### Returns

`Promise`\<[`CompletionUsage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage)\>

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[totalUsage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#totalusage)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:83

___

### createChatCompletion

▸ **createChatCompletion**(`completions`, `params`, `options?`): [`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

#### Parameters

| Name | Type |
| :------ | :------ |
| `completions` | [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions) |
| `params` | [`ChatCompletionStreamParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletionstreamparams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:23

___

### fromReadableStream

▸ **fromReadableStream**(`stream`): [`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

Intended for use on the frontend, consuming a stream produced with
`.toReadableStream()` on the backend.

Note that messages sent to the model do not appear in `.on('message')`
in this context.

#### Parameters

| Name | Type |
| :------ | :------ |
| `stream` | [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)\<`any`\> |

#### Returns

[`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

#### Defined in

node_modules/openai/lib/ChatCompletionStream.d.ts:22
