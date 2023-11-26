# Class: Completions

[Beta](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta).[Chat](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Chat).Completions

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Completions`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Chat.Completions#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Chat.Completions#_client)

### Methods

- [runFunctions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Chat.Completions#runfunctions)
- [runTools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Chat.Completions#runtools)
- [stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Chat.Completions#stream)

## Constructors

### constructor

• **new Completions**(`client`): [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Chat.Completions)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Chat.Completions)

#### Inherited from

[APIResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource#constructor)

#### Defined in

node_modules/openai/resource.d.ts:4

## Properties

### \_client

• `Protected` **\_client**: [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI)

#### Inherited from

[APIResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource).[_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource#_client)

#### Defined in

node_modules/openai/resource.d.ts:3

## Methods

### runFunctions

▸ **runFunctions**\<`FunctionsArgs`\>(`body`, `options?`): [`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

A convenience helper for using function calls with the /chat/completions
endpoint which automatically calls the JavaScript functions you provide and
sends their results back to the /chat/completions endpoint, looping as long as
the model requests function calls.

For more details and examples, see
[the docs](https://github.com/openai/openai-node#automated-function-calls)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `FunctionsArgs` | extends [`BaseFunctionsArgs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#basefunctionsargs) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`ChatCompletionFunctionRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletionfunctionrunnerparams)\<`FunctionsArgs`\> |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

#### Defined in

node_modules/openai/resources/beta/chat/completions.d.ts:25

▸ **runFunctions**\<`FunctionsArgs`\>(`body`, `options?`): [`ChatCompletionStreamingRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamingRunner)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `FunctionsArgs` | extends [`BaseFunctionsArgs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#basefunctionsargs) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`ChatCompletionStreamingFunctionRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletionstreamingfunctionrunnerparams)\<`FunctionsArgs`\> |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`ChatCompletionStreamingRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamingRunner)

#### Defined in

node_modules/openai/resources/beta/chat/completions.d.ts:26

___

### runTools

▸ **runTools**\<`FunctionsArgs`\>(`body`, `options?`): [`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

A convenience helper for using tool calls with the /chat/completions endpoint
which automatically calls the JavaScript functions you provide and sends their
results back to the /chat/completions endpoint, looping as long as the model
requests function calls.

For more details and examples, see
[the docs](https://github.com/openai/openai-node#automated-function-calls)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `FunctionsArgs` | extends [`BaseFunctionsArgs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#basefunctionsargs) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`ChatCompletionToolRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletiontoolrunnerparams)\<`FunctionsArgs`\> |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`ChatCompletionRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionRunner)

#### Defined in

node_modules/openai/resources/beta/chat/completions.d.ts:36

▸ **runTools**\<`FunctionsArgs`\>(`body`, `options?`): [`ChatCompletionStreamingRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamingRunner)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `FunctionsArgs` | extends [`BaseFunctionsArgs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#basefunctionsargs) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`ChatCompletionStreamingToolRunnerParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletionstreamingtoolrunnerparams)\<`FunctionsArgs`\> |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`ChatCompletionStreamingRunner`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStreamingRunner)

#### Defined in

node_modules/openai/resources/beta/chat/completions.d.ts:37

___

### stream

▸ **stream**(`body`, `options?`): [`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

Creates a chat completion stream

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`ChatCompletionStreamParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#chatcompletionstreamparams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`ChatCompletionStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionStream)

#### Defined in

node_modules/openai/resources/beta/chat/completions.d.ts:41
