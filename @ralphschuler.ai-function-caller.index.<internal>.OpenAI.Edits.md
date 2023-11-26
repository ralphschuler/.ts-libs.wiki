# Class: Edits

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).Edits

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Edits`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits#_client)

### Methods

- [create](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits#create)

## Constructors

### constructor

• **new Edits**(`client`): [`Edits`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Edits`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits)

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

▸ **create**(`body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Edit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit)\>

Creates a new edit for the provided input, instruction, and parameters.

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`EditCreateParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.EditCreateParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Edit`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit)\>

**`Deprecated`**

The Edits API is deprecated; please use Chat Completions instead.

https://openai.com/blog/gpt-4-api-general-availability#deprecation-of-the-edits-api

#### Defined in

node_modules/openai/resources/edits.d.ts:13
