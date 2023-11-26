# Class: Transcriptions

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Audio](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio).Transcriptions

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Transcriptions`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions#_client)

### Methods

- [create](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions#create)

## Constructors

### constructor

• **new Transcriptions**(`client`): [`Transcriptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Transcriptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions)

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

▸ **create**(`body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Transcription`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions.Transcription)\>

Transcribes audio into the input language.

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`TranscriptionCreateParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions.TranscriptionCreateParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Transcription`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions.Transcription)\>

#### Defined in

node_modules/openai/resources/audio/transcriptions.d.ts:9
