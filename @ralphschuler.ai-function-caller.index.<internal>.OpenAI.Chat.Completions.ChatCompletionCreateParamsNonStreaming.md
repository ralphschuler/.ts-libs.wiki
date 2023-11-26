# Interface: ChatCompletionCreateParamsNonStreaming

[Chat](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat).[Completions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions).ChatCompletionCreateParamsNonStreaming

## Hierarchy

- [`ChatCompletionCreateParamsBase`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase)

  ↳ **`ChatCompletionCreateParamsNonStreaming`**

## Table of contents

### Properties

- [frequency\_penalty](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#frequency_penalty)
- [function\_call](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#function_call)
- [functions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#functions)
- [logit\_bias](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#logit_bias)
- [max\_tokens](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#max_tokens)
- [messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#messages)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#model)
- [n](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#n)
- [presence\_penalty](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#presence_penalty)
- [response\_format](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#response_format)
- [seed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#seed)
- [stop](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#stop)
- [stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#stream)
- [temperature](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#temperature)
- [tool\_choice](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#tool_choice)
- [tools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#tools)
- [top\_p](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#top_p)
- [user](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParamsNonStreaming#user)

## Properties

### frequency\_penalty

• `Optional` **frequency\_penalty**: ``null`` \| `number`

Number between -2.0 and 2.0. Positive values penalize new tokens based on their
existing frequency in the text so far, decreasing the model's likelihood to
repeat the same line verbatim.

[See more information about frequency and presence penalties.](https://platform.openai.com/docs/guides/gpt/parameter-details)

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[frequency_penalty](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#frequency_penalty)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:463

___

### function\_call

• `Optional` **function\_call**: ``"auto"`` \| ``"none"`` \| [`ChatCompletionFunctionCallOption`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionFunctionCallOption)

Deprecated in favor of `tool_choice`.

Controls which (if any) function is called by the model. `none` means the model
will not call a function and instead generates a message. `auto` means the model
can pick between generating a message or calling a function. Specifying a
particular function via `{"name": "my_function"}` forces the model to call that
function.

`none` is the default when no functions are present. `auto`` is the default if
functions are present.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[function_call](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#function_call)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:476

___

### functions

• `Optional` **functions**: [`Function`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParams.Function)[]

Deprecated in favor of `tools`.

A list of functions the model may generate JSON inputs for.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[functions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#functions)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:482

___

### logit\_bias

• `Optional` **logit\_bias**: ``null`` \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `number`\>

Modify the likelihood of specified tokens appearing in the completion.

Accepts a JSON object that maps tokens (specified by their token ID in the
tokenizer) to an associated bias value from -100 to 100. Mathematically, the
bias is added to the logits generated by the model prior to sampling. The exact
effect will vary per model, but values between -1 and 1 should decrease or
increase likelihood of selection; values like -100 or 100 should result in a ban
or exclusive selection of the relevant token.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[logit_bias](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#logit_bias)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:493

___

### max\_tokens

• `Optional` **max\_tokens**: ``null`` \| `number`

The maximum number of [tokens](/tokenizer) to generate in the chat completion.

The total length of input tokens and generated tokens is limited by the model's
context length.
[Example Python code](https://cookbook.openai.com/examples/how_to_count_tokens_with_tiktoken)
for counting tokens.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[max_tokens](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#max_tokens)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:502

___

### messages

• **messages**: [`ChatCompletionMessageParam`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletionmessageparam)[]

A list of messages comprising the conversation so far.
[Example Python code](https://cookbook.openai.com/examples/how_to_format_inputs_to_chatgpt_models).

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#messages)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:449

___

### model

• **model**: `string` & {} \| ``"gpt-4-1106-preview"`` \| ``"gpt-4-vision-preview"`` \| ``"gpt-4"`` \| ``"gpt-4-0314"`` \| ``"gpt-4-0613"`` \| ``"gpt-4-32k"`` \| ``"gpt-4-32k-0314"`` \| ``"gpt-4-32k-0613"`` \| ``"gpt-3.5-turbo-1106"`` \| ``"gpt-3.5-turbo"`` \| ``"gpt-3.5-turbo-16k"`` \| ``"gpt-3.5-turbo-0301"`` \| ``"gpt-3.5-turbo-0613"`` \| ``"gpt-3.5-turbo-16k-0613"``

ID of the model to use. See the
[model endpoint compatibility](https://platform.openai.com/docs/models/model-endpoint-compatibility)
table for details on which models work with the Chat API.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#model)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:455

___

### n

• `Optional` **n**: ``null`` \| `number`

How many chat completion choices to generate for each input message.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[n](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#n)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:506

___

### presence\_penalty

• `Optional` **presence\_penalty**: ``null`` \| `number`

Number between -2.0 and 2.0. Positive values penalize new tokens based on
whether they appear in the text so far, increasing the model's likelihood to
talk about new topics.

[See more information about frequency and presence penalties.](https://platform.openai.com/docs/guides/gpt/parameter-details)

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[presence_penalty](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#presence_penalty)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:514

___

### response\_format

• `Optional` **response\_format**: [`ResponseFormat`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionCreateParams.ResponseFormat)

An object specifying the format that the model must output.

Setting to `{ "type": "json_object" }` enables JSON mode, which guarantees the
message the model generates is valid JSON.

**Important:** when using JSON mode, you **must** also instruct the model to
produce JSON yourself via a system or user message. Without this, the model may
generate an unending stream of whitespace until the generation reaches the token
limit, resulting in increased latency and appearance of a "stuck" request. Also
note that the message content may be partially cut off if
`finish_reason="length"`, which indicates the generation exceeded `max_tokens`
or the conversation exceeded the max context length.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[response_format](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#response_format)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:529

___

### seed

• `Optional` **seed**: ``null`` \| `number`

This feature is in Beta. If specified, our system will make a best effort to
sample deterministically, such that repeated requests with the same `seed` and
parameters should return the same result. Determinism is not guaranteed, and you
should refer to the `system_fingerprint` response parameter to monitor changes
in the backend.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[seed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#seed)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:537

___

### stop

• `Optional` **stop**: ``null`` \| `string` \| `string`[]

Up to 4 sequences where the API will stop generating further tokens.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[stop](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#stop)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:541

___

### stream

• `Optional` **stream**: ``null`` \| ``false``

If set, partial message deltas will be sent, like in ChatGPT. Tokens will be
sent as data-only
[server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events#Event_stream_format)
as they become available, with the stream terminated by a `data: [DONE]`
message.
[Example Python code](https://cookbook.openai.com/examples/how_to_stream_completions).

#### Overrides

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#stream)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:652

___

### temperature

• `Optional` **temperature**: ``null`` \| `number`

What sampling temperature to use, between 0 and 2. Higher values like 0.8 will
make the output more random, while lower values like 0.2 will make it more
focused and deterministic.

We generally recommend altering this or `top_p` but not both.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[temperature](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#temperature)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:558

___

### tool\_choice

• `Optional` **tool\_choice**: [`ChatCompletionToolChoiceOption`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions#chatcompletiontoolchoiceoption)

Controls which (if any) function is called by the model. `none` means the model
will not call a function and instead generates a message. `auto` means the model
can pick between generating a message or calling a function. Specifying a
particular function via
`{"type: "function", "function": {"name": "my_function"}}` forces the model to
call that function.

`none` is the default when no functions are present. `auto` is the default if
functions are present.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[tool_choice](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#tool_choice)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:570

___

### tools

• `Optional` **tools**: [`ChatCompletionTool`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Chat.Completions.ChatCompletionTool)[]

A list of tools the model may call. Currently, only functions are supported as a
tool. Use this to provide a list of functions the model may generate JSON inputs
for.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[tools](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#tools)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:576

___

### top\_p

• `Optional` **top\_p**: ``null`` \| `number`

An alternative to sampling with temperature, called nucleus sampling, where the
model considers the results of the tokens with top_p probability mass. So 0.1
means only the tokens comprising the top 10% probability mass are considered.

We generally recommend altering this or `temperature` but not both.

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[top_p](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#top_p)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:584

___

### user

• `Optional` **user**: `string`

A unique identifier representing your end-user, which can help OpenAI to monitor
and detect abuse.
[Learn more](https://platform.openai.com/docs/guides/safety-best-practices/end-user-ids).

#### Inherited from

[ChatCompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase).[user](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ChatCompletionCreateParamsBase#user)

#### Defined in

node_modules/openai/resources/chat/completions.d.ts:590
