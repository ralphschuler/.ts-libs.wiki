# Class: Completions

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).Completions

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Completions`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions#_client)

### Methods

- [create](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions#create)

## Constructors

### constructor

• **new Completions**(`client`): [`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Completions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions)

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

### create

▸ **create**(`body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Completion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion)\>

Creates a completion for the provided prompt and parameters.

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`CompletionCreateParamsNonStreaming`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Completion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion)\>

#### Defined in

node_modules/openai/resources/completions.d.ts:10

▸ **create**(`body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Stream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Stream)\<[`Completion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`CompletionCreateParamsStreaming`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsStreaming) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Stream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Stream)\<[`Completion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion)\>\>

#### Defined in

node_modules/openai/resources/completions.d.ts:11

▸ **create**(`body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Completion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion) \| [`Stream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Stream)\<[`Completion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`CompletionCreateParamsBase`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Completion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion) \| [`Stream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Stream)\<[`Completion`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.Completion)\>\>

#### Defined in

node_modules/openai/resources/completions.d.ts:12
