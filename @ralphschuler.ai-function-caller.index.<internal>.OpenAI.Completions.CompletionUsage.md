# Interface: CompletionUsage

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Completions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions).CompletionUsage

Usage statistics for the completion request.

## Table of contents

### Properties

- [completion\_tokens](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage#completion_tokens)
- [prompt\_tokens](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage#prompt_tokens)
- [total\_tokens](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage#total_tokens)

## Properties

### completion\_tokens

• **completion\_tokens**: `number`

Number of tokens in the generated completion.

#### Defined in

node_modules/openai/resources/completions.d.ts:78

___

### prompt\_tokens

• **prompt\_tokens**: `number`

Number of tokens in the prompt.

#### Defined in

node_modules/openai/resources/completions.d.ts:82

___

### total\_tokens

• **total\_tokens**: `number`

Total number of tokens used in the request (prompt + completion).

#### Defined in

node_modules/openai/resources/completions.d.ts:86
