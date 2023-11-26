# Class: ChatCompletionRunner

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ChatCompletionRunner

## Hierarchy

- [`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents)\>

  ↳ **`ChatCompletionRunner`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner##private)
- [\_chatCompletions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_chatcompletions)
- [controller](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#controller)
- [messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#messages)

### Accessors

- [aborted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#aborted)
- [ended](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#ended)
- [errored](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#errored)

### Methods

- [\_addChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_addchatcompletion)
- [\_addMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_addmessage)
- [\_connected](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_connected)
- [\_createChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_createchatcompletion)
- [\_emit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_emit)
- [\_emitFinal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_emitfinal)
- [\_run](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_run)
- [\_runChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_runchatcompletion)
- [\_runFunctions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_runfunctions)
- [\_runTools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#_runtools)
- [abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#abort)
- [allChatCompletions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#allchatcompletions)
- [done](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#done)
- [emitted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#emitted)
- [finalChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#finalchatcompletion)
- [finalContent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#finalcontent)
- [finalFunctionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#finalfunctioncall)
- [finalFunctionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#finalfunctioncallresult)
- [finalMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#finalmessage)
- [off](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#off)
- [on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#on)
- [once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#once)
- [totalUsage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#totalusage)
- [runFunctions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#runfunctions)
- [runTools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner#runtools)

## Constructors

### constructor

• **new ChatCompletionRunner**(): [`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

#### Returns

[`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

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

▸ **_addMessage**(`message`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | [`ChatCompletionMessageParam`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletionmessageparam) |

#### Returns

`void`

#### Overrides

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_addMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_addmessage)

#### Defined in

node_modules/openai/lib/ChatCompletionRunner.d.ts:16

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

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[_createChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_createchatcompletion)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:87

___

### \_emit

▸ **_emit**\<`Event`\>(`event`, `...args`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `...args` | [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\>\> |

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

▸ **emitted**\<`Event`\>(`event`): `Promise`\<[`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\>\> extends [`Param`] ? `Param` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\>\> extends [] ? `void` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\>\>\>

This is similar to `.once()`, but returns a Promise that resolves the next time
the event is triggered, instead of calling a listener callback.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |

#### Returns

`Promise`\<[`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\>\> extends [`Param`] ? `Param` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\>\> extends [] ? `void` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\>\>\>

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

▸ **off**\<`Event`\>(`event`, `listener`): [`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

Removes the specified listener from the listener array for the event.
off() will remove, at most, one instance of a listener from the listener array. If any single
listener has been added multiple times to the listener array for the specified event, then
off() must be called multiple times to remove each instance.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `listener` | [`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\> |

#### Returns

[`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

this ChatCompletionStream, so that calls can be chained

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[off](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#off)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:42

___

### on

▸ **on**\<`Event`\>(`event`, `listener`): [`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

Adds the listener function to the end of the listeners array for the event.
No checks are made to see if the listener has already been added. Multiple calls passing
the same combination of event and listener will result in the listener being added, and
called, multiple times.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `listener` | [`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\> |

#### Returns

[`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

this ChatCompletionStream, so that calls can be chained

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#on)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:34

___

### once

▸ **once**\<`Event`\>(`event`, `listener`): [`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

Adds a one-time listener function for the event. The next time the event is triggered,
this listener is removed and then invoked.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends keyof [`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `listener` | [`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<[`ChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunnerEvents), `Event`\> |

#### Returns

[`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

this ChatCompletionStream, so that calls can be chained

#### Inherited from

[AbstractChatCompletionRunner](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner).[once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#once)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:48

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

### runFunctions

▸ **runFunctions**(`completions`, `params`, `options?`): [`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

#### Parameters

| Name | Type |
| :------ | :------ |
| `completions` | [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions) |
| `params` | [`ChatCompletionFunctionRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletionfunctionrunnerparams)\<`any`[]\> |
| `options?` | [`RunnerOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions) |

#### Returns

[`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

#### Defined in

node_modules/openai/lib/ChatCompletionRunner.d.ts:14

___

### runTools

▸ **runTools**(`completions`, `params`, `options?`): [`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

#### Parameters

| Name | Type |
| :------ | :------ |
| `completions` | [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions) |
| `params` | [`ChatCompletionToolRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletiontoolrunnerparams)\<`any`[]\> |
| `options?` | [`RunnerOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions) |

#### Returns

[`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

#### Defined in

node_modules/openai/lib/ChatCompletionRunner.d.ts:15
