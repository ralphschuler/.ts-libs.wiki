# Class: Translations

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Audio](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio).Translations

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Translations`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations#_client)

### Methods

- [create](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations#create)

## Constructors

### constructor

• **new Translations**(`client`): [`Translations`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Translations`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations)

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

▸ **create**(`body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Translation`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations.Translation)\>

Translates audio into English.

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`TranslationCreateParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations.TranslationCreateParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Translation`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations.Translation)\>

#### Defined in

node_modules/openai/resources/audio/translations.d.ts:9
