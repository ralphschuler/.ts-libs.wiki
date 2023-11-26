# Class: Embeddings

[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).Embeddings

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Embeddings`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings#_client)

### Methods

- [create](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings#create)

## Constructors

### constructor

• **new Embeddings**(`client`): [`Embeddings`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Embeddings`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings)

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

▸ **create**(`body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`CreateEmbeddingResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.CreateEmbeddingResponse)\>

Creates an embedding vector representing the input text.

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`EmbeddingCreateParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.EmbeddingCreateParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`CreateEmbeddingResponse`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.CreateEmbeddingResponse)\>

#### Defined in

node_modules/openai/resources/embeddings.d.ts:8
