# Class: Models

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).Models

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Models`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models#_client)

### Methods

- [del](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models#del)
- [list](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models#list)
- [retrieve](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models#retrieve)

## Constructors

### constructor

• **new Models**(`client`): [`Models`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Models`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models)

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

### del

▸ **del**(`model`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`ModelDeleted`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelDeleted)\>

Delete a fine-tuned model. You must have the Owner role in your organization to
delete a model.

#### Parameters

| Name | Type |
| :------ | :------ |
| `model` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`ModelDeleted`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelDeleted)\>

#### Defined in

node_modules/openai/resources/models.d.ts:20

___

### list

▸ **list**(`options?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`ModelsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage), [`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)\>

Lists the currently available models, and provides basic information about each
one such as the owner and availability.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`ModelsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.ModelsPage), [`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)\>

#### Defined in

node_modules/openai/resources/models.d.ts:15

___

### retrieve

▸ **retrieve**(`model`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)\>

Retrieves a model instance, providing basic information about the model such as
the owner and permissioning.

#### Parameters

| Name | Type |
| :------ | :------ |
| `model` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`Model`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Models.Model)\>

#### Defined in

node_modules/openai/resources/models.d.ts:10
