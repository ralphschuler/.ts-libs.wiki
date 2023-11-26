# Class: AbstractChatCompletionRunner\<Events\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AbstractChatCompletionRunner

## Type parameters

| Name | Type |
| :------ | :------ |
| `Events` | extends [`CustomEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#customevents)\<`any`\> = [`AbstractChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents) |

## Hierarchy

- **`AbstractChatCompletionRunner`**

  ↳ [`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

  ↳ [`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#constructor)

### Properties

- [#private](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner##private)
- [\_chatCompletions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_chatcompletions)
- [controller](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#controller)
- [messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#messages)

### Accessors

- [aborted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#aborted)
- [ended](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#ended)
- [errored](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#errored)

### Methods

- [\_addChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_addchatcompletion)
- [\_addMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_addmessage)
- [\_connected](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_connected)
- [\_createChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_createchatcompletion)
- [\_emit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_emit)
- [\_emitFinal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_emitfinal)
- [\_run](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_run)
- [\_runChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_runchatcompletion)
- [\_runFunctions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_runfunctions)
- [\_runTools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#_runtools)
- [abort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#abort)
- [allChatCompletions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#allchatcompletions)
- [done](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#done)
- [emitted](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#emitted)
- [finalChatCompletion](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalchatcompletion)
- [finalContent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalcontent)
- [finalFunctionCall](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalfunctioncall)
- [finalFunctionCallResult](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalfunctioncallresult)
- [finalMessage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#finalmessage)
- [off](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#off)
- [on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#on)
- [once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#once)
- [totalUsage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner#totalusage)

## Constructors

### constructor

• **new AbstractChatCompletionRunner**\<`Events`\>(): [`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<`Events`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Events` | extends [`CustomEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#customevents)\<`any`\> = [`AbstractChatCompletionRunnerEvents`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunnerEvents) |

#### Returns

[`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<`Events`\>

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:18

## Properties

### #private

• `Private` **#private**: `any`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:14

___

### \_chatCompletions

• `Protected` **\_chatCompletions**: [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)[]

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:16

___

### controller

• **controller**: [`AbortController`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortcontroller)

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:15

___

### messages

• **messages**: [`ChatCompletionMessageParam`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletionmessageparam)[]

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:17

## Accessors

### aborted

• `get` **aborted**(): `boolean`

#### Returns

`boolean`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:25

___

### ended

• `get` **ended**(): `boolean`

#### Returns

`boolean`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:23

___

### errored

• `get` **errored**(): `boolean`

#### Returns

`boolean`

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

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:21

___

### \_connected

▸ **_connected**(): `void`

#### Returns

`void`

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

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:87

___

### \_emit

▸ **_emit**\<`Event`\>(`event`, `...args`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `...args` | [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\>\> |

#### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:85

___

### \_emitFinal

▸ **_emitFinal**(): `void`

#### Returns

`void`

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

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:90

___

### abort

▸ **abort**(): `void`

#### Returns

`void`

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:26

___

### allChatCompletions

▸ **allChatCompletions**(): [`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)[]

#### Returns

[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)[]

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:84

___

### done

▸ **done**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:61

___

### emitted

▸ **emitted**\<`Event`\>(`event`): `Promise`\<[`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\>\> extends [`Param`] ? `Param` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\>\> extends [] ? `void` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\>\>\>

This is similar to `.once()`, but returns a Promise that resolves the next time
the event is triggered, instead of calling a listener callback.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |

#### Returns

`Promise`\<[`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\>\> extends [`Param`] ? `Param` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\>\> extends [] ? `void` : [`Parameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#parameters)\<[`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\>\>\>

a Promise that resolves the next time given event is triggered,
or rejects if an error is emitted.  (If you request the 'error' event,
returns a promise that resolves with the error).

Example:

  const message = await stream.emitted('message') // rejects if the stream errors

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:60

___

### finalChatCompletion

▸ **finalChatCompletion**(): `Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

#### Returns

`Promise`\<[`ChatCompletion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletion)\>

a promise that resolves with the final ChatCompletion, or rejects
if an error occurred or the stream ended prematurely without producing a ChatCompletion.

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:66

___

### finalContent

▸ **finalContent**(): `Promise`\<``null`` \| `string`\>

#### Returns

`Promise`\<``null`` \| `string`\>

a promise that resolves with the content of the final ChatCompletionMessage, or rejects
if an error occurred or the stream ended prematurely without producing a ChatCompletionMessage.

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:71

___

### finalFunctionCall

▸ **finalFunctionCall**(): `Promise`\<`undefined` \| [`FunctionCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage.FunctionCall)\>

#### Returns

`Promise`\<`undefined` \| [`FunctionCall`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage.FunctionCall)\>

a promise that resolves with the content of the final FunctionCall, or rejects
if an error occurred or the stream ended prematurely without producing a ChatCompletionMessage.

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:81

___

### finalFunctionCallResult

▸ **finalFunctionCallResult**(): `Promise`\<`undefined` \| `string`\>

#### Returns

`Promise`\<`undefined` \| `string`\>

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:82

___

### finalMessage

▸ **finalMessage**(): `Promise`\<[`ChatCompletionMessage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage)\>

#### Returns

`Promise`\<[`ChatCompletionMessage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionMessage)\>

a promise that resolves with the the final assistant ChatCompletionMessage response,
or rejects if an error occurred or the stream ended prematurely without producing a ChatCompletionMessage.

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:76

___

### off

▸ **off**\<`Event`\>(`event`, `listener`): [`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<`Events`\>

Removes the specified listener from the listener array for the event.
off() will remove, at most, one instance of a listener from the listener array. If any single
listener has been added multiple times to the listener array for the specified event, then
off() must be called multiple times to remove each instance.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `listener` | [`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\> |

#### Returns

[`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<`Events`\>

this ChatCompletionStream, so that calls can be chained

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:42

___

### on

▸ **on**\<`Event`\>(`event`, `listener`): [`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<`Events`\>

Adds the listener function to the end of the listeners array for the event.
No checks are made to see if the listener has already been added. Multiple calls passing
the same combination of event and listener will result in the listener being added, and
called, multiple times.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `listener` | [`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\> |

#### Returns

[`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<`Events`\>

this ChatCompletionStream, so that calls can be chained

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:34

___

### once

▸ **once**\<`Event`\>(`event`, `listener`): [`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<`Events`\>

Adds a one-time listener function for the event. The next time the event is triggered,
this listener is removed and then invoked.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Event` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |
| `listener` | [`ListenerForEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#listenerforevent)\<`Events`, `Event`\> |

#### Returns

[`AbstractChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractChatCompletionRunner)\<`Events`\>

this ChatCompletionStream, so that calls can be chained

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:48

___

### totalUsage

▸ **totalUsage**(): `Promise`\<[`CompletionUsage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage)\>

#### Returns

`Promise`\<[`CompletionUsage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage)\>

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:83
