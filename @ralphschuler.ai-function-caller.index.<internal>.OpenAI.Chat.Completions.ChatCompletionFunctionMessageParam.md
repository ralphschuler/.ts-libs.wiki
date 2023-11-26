# Interface: ChatCompletionFunctionMessageParam

[Chat](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat).[Completions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions).ChatCompletionFunctionMessageParam

## Table of contents

### Properties

- [content](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionFunctionMessageParam#content)
- [name](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionFunctionMessageParam#name)
- [role](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionFunctionMessageParam#role)

## Properties

### content

• **content**: ``null`` \| `string`

The return value from the function call, to return to the model.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:279

___

### name

• **name**: `string`

The name of the function to call.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:283

___

### role

• **role**: ``"function"``

The role of the messages author, in this case `function`.

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:287
