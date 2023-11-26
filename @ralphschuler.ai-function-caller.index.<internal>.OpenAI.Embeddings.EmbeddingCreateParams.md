# Interface: EmbeddingCreateParams

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Embeddings](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings).EmbeddingCreateParams

## Table of contents

### Properties

- [encoding\_format](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.EmbeddingCreateParams#encoding_format)
- [input](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.EmbeddingCreateParams#input)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.EmbeddingCreateParams#model)
- [user](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Embeddings.EmbeddingCreateParams#user)

## Properties

### encoding\_format

• `Optional` **encoding\_format**: ``"base64"`` \| ``"float"``

The format to return the embeddings in. Can be either `float` or
[`base64`](https://pypi.org/project/pybase64/).

#### Defined in

node_modules/openai/resources/embeddings.d.ts:84

___

### input

• **input**: `string` \| `string`[] \| `number`[] \| `number`[][]

Input text to embed, encoded as a string or array of tokens. To embed multiple
inputs in a single request, pass an array of strings or array of token arrays.
The input must not exceed the max input tokens for the model (8192 tokens for
`text-embedding-ada-002`) and cannot be an empty string.
[Example Python code](https://cookbook.openai.com/examples/how_to_count_tokens_with_tiktoken)
for counting tokens.

#### Defined in

node_modules/openai/resources/embeddings.d.ts:71

___

### model

• **model**: `string` & {} \| ``"text-embedding-ada-002"``

ID of the model to use. You can use the
[List models](https://platform.openai.com/docs/api-reference/models/list) API to
see all of your available models, or see our
[Model overview](https://platform.openai.com/docs/models/overview) for
descriptions of them.

#### Defined in

node_modules/openai/resources/embeddings.d.ts:79

___

### user

• `Optional` **user**: `string`

A unique identifier representing your end-user, which can help OpenAI to monitor
and detect abuse.
[Learn more](https://platform.openai.com/docs/guides/safety-best-practices/end-user-ids).

#### Defined in

node_modules/openai/resources/embeddings.d.ts:90
