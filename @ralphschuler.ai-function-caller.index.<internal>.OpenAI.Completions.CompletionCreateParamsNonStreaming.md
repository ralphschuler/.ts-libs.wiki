# Interface: CompletionCreateParamsNonStreaming

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Completions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions).CompletionCreateParamsNonStreaming

## Hierarchy

- [`CompletionCreateParamsBase`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase)

  ↳ **`CompletionCreateParamsNonStreaming`**

## Table of contents

### Properties

- [best\_of](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#best_of)
- [echo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#echo)
- [frequency\_penalty](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#frequency_penalty)
- [logit\_bias](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#logit_bias)
- [logprobs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#logprobs)
- [max\_tokens](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#max_tokens)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#model)
- [n](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#n)
- [presence\_penalty](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#presence_penalty)
- [prompt](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#prompt)
- [seed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#seed)
- [stop](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#stop)
- [stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#stream)
- [suffix](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#suffix)
- [temperature](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#temperature)
- [top\_p](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#top_p)
- [user](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionCreateParamsNonStreaming#user)

## Properties

### best\_of

• `Optional` **best\_of**: ``null`` \| `number`

Generates `best_of` completions server-side and returns the "best" (the one with
the highest log probability per token). Results cannot be streamed.

When used with `n`, `best_of` controls the number of candidate completions and
`n` specifies how many to return – `best_of` must be greater than `n`.

**Note:** Because this parameter generates many completions, it can quickly
consume your token quota. Use carefully and ensure that you have reasonable
settings for `max_tokens` and `stop`.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[best_of](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#best_of)

#### Defined in

node_modules/openai/resources/completions.d.ts:118

___

### echo

• `Optional` **echo**: ``null`` \| `boolean`

Echo back the prompt in addition to the completion

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[echo](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#echo)

#### Defined in

node_modules/openai/resources/completions.d.ts:122

___

### frequency\_penalty

• `Optional` **frequency\_penalty**: ``null`` \| `number`

Number between -2.0 and 2.0. Positive values penalize new tokens based on their
existing frequency in the text so far, decreasing the model's likelihood to
repeat the same line verbatim.

[See more information about frequency and presence penalties.](https://platform.openai.com/docs/guides/gpt/parameter-details)

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[frequency_penalty](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#frequency_penalty)

#### Defined in

node_modules/openai/resources/completions.d.ts:130

___

### logit\_bias

• `Optional` **logit\_bias**: ``null`` \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `number`\>

Modify the likelihood of specified tokens appearing in the completion.

Accepts a JSON object that maps tokens (specified by their token ID in the GPT
tokenizer) to an associated bias value from -100 to 100. You can use this
[tokenizer tool](/tokenizer?view=bpe) (which works for both GPT-2 and GPT-3) to
convert text to token IDs. Mathematically, the bias is added to the logits
generated by the model prior to sampling. The exact effect will vary per model,
but values between -1 and 1 should decrease or increase likelihood of selection;
values like -100 or 100 should result in a ban or exclusive selection of the
relevant token.

As an example, you can pass `{"50256": -100}` to prevent the <|endoftext|> token
from being generated.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[logit_bias](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#logit_bias)

#### Defined in

node_modules/openai/resources/completions.d.ts:146

___

### logprobs

• `Optional` **logprobs**: ``null`` \| `number`

Include the log probabilities on the `logprobs` most likely tokens, as well the
chosen tokens. For example, if `logprobs` is 5, the API will return a list of
the 5 most likely tokens. The API will always return the `logprob` of the
sampled token, so there may be up to `logprobs+1` elements in the response.

The maximum value for `logprobs` is 5.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[logprobs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#logprobs)

#### Defined in

node_modules/openai/resources/completions.d.ts:155

___

### max\_tokens

• `Optional` **max\_tokens**: ``null`` \| `number`

The maximum number of [tokens](/tokenizer) to generate in the completion.

The token count of your prompt plus `max_tokens` cannot exceed the model's
context length.
[Example Python code](https://cookbook.openai.com/examples/how_to_count_tokens_with_tiktoken)
for counting tokens.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[max_tokens](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#max_tokens)

#### Defined in

node_modules/openai/resources/completions.d.ts:164

___

### model

• **model**: `string` & {} \| ``"babbage-002"`` \| ``"davinci-002"`` \| ``"gpt-3.5-turbo-instruct"`` \| ``"text-davinci-003"`` \| ``"text-davinci-002"`` \| ``"text-davinci-001"`` \| ``"code-davinci-002"`` \| ``"text-curie-001"`` \| ``"text-babbage-001"`` \| ``"text-ada-001"``

ID of the model to use. You can use the
[List models](https://platform.openai.com/docs/api-reference/models/list) API to
see all of your available models, or see our
[Model overview](https://platform.openai.com/docs/models/overview) for
descriptions of them.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#model)

#### Defined in

node_modules/openai/resources/completions.d.ts:97

___

### n

• `Optional` **n**: ``null`` \| `number`

How many completions to generate for each prompt.

**Note:** Because this parameter generates many completions, it can quickly
consume your token quota. Use carefully and ensure that you have reasonable
settings for `max_tokens` and `stop`.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[n](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#n)

#### Defined in

node_modules/openai/resources/completions.d.ts:172

___

### presence\_penalty

• `Optional` **presence\_penalty**: ``null`` \| `number`

Number between -2.0 and 2.0. Positive values penalize new tokens based on
whether they appear in the text so far, increasing the model's likelihood to
talk about new topics.

[See more information about frequency and presence penalties.](https://platform.openai.com/docs/guides/gpt/parameter-details)

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[presence_penalty](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#presence_penalty)

#### Defined in

node_modules/openai/resources/completions.d.ts:180

___

### prompt

• **prompt**: ``null`` \| `string` \| `string`[] \| `number`[] \| `number`[][]

The prompt(s) to generate completions for, encoded as a string, array of
strings, array of tokens, or array of token arrays.

Note that <|endoftext|> is the document separator that the model sees during
training, so if a prompt is not specified the model will generate as if from the
beginning of a new document.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[prompt](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#prompt)

#### Defined in

node_modules/openai/resources/completions.d.ts:106

___

### seed

• `Optional` **seed**: ``null`` \| `number`

If specified, our system will make a best effort to sample deterministically,
such that repeated requests with the same `seed` and parameters should return
the same result.

Determinism is not guaranteed, and you should refer to the `system_fingerprint`
response parameter to monitor changes in the backend.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[seed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#seed)

#### Defined in

node_modules/openai/resources/completions.d.ts:189

___

### stop

• `Optional` **stop**: ``null`` \| `string` \| `string`[]

Up to 4 sequences where the API will stop generating further tokens. The
returned text will not contain the stop sequence.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[stop](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#stop)

#### Defined in

node_modules/openai/resources/completions.d.ts:194

___

### stream

• `Optional` **stream**: ``null`` \| ``false``

Whether to stream back partial progress. If set, tokens will be sent as
data-only
[server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events#Event_stream_format)
as they become available, with the stream terminated by a `data: [DONE]`
message.
[Example Python code](https://cookbook.openai.com/examples/how_to_stream_completions).

#### Overrides

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#stream)

#### Defined in

node_modules/openai/resources/completions.d.ts:244

___

### suffix

• `Optional` **suffix**: ``null`` \| `string`

The suffix that comes after a completion of inserted text.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[suffix](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#suffix)

#### Defined in

node_modules/openai/resources/completions.d.ts:207

___

### temperature

• `Optional` **temperature**: ``null`` \| `number`

What sampling temperature to use, between 0 and 2. Higher values like 0.8 will
make the output more random, while lower values like 0.2 will make it more
focused and deterministic.

We generally recommend altering this or `top_p` but not both.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[temperature](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#temperature)

#### Defined in

node_modules/openai/resources/completions.d.ts:215

___

### top\_p

• `Optional` **top\_p**: ``null`` \| `number`

An alternative to sampling with temperature, called nucleus sampling, where the
model considers the results of the tokens with top_p probability mass. So 0.1
means only the tokens comprising the top 10% probability mass are considered.

We generally recommend altering this or `temperature` but not both.

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[top_p](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#top_p)

#### Defined in

node_modules/openai/resources/completions.d.ts:223

___

### user

• `Optional` **user**: `string`

A unique identifier representing your end-user, which can help OpenAI to monitor
and detect abuse.
[Learn more](https://platform.openai.com/docs/guides/safety-best-practices/end-user-ids).

#### Inherited from

[CompletionCreateParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase).[user](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.CompletionCreateParamsBase#user)

#### Defined in

node_modules/openai/resources/completions.d.ts:229
