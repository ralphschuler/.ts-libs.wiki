# Interface: Embedding

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Embeddings](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings).Embedding

Represents an embedding vector returned by embedding endpoint.

## Table of contents

### Properties

- [embedding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.Embedding#embedding)
- [index](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.Embedding#index)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.Embedding#object)

## Properties

### embedding

• **embedding**: `number`[]

The embedding vector, which is a list of floats. The length of vector depends on
the model as listed in the
[embedding guide](https://platform.openai.com/docs/guides/embeddings).

#### Defined in

node_modules/openai/resources/embeddings.d.ts:52

___

### index

• **index**: `number`

The index of the embedding in the list of embeddings.

#### Defined in

node_modules/openai/resources/embeddings.d.ts:56

___

### object

• **object**: ``"embedding"``

The object type, which is always "embedding".

#### Defined in

node_modules/openai/resources/embeddings.d.ts:60
