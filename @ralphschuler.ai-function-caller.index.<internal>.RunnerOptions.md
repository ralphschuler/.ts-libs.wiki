# Interface: RunnerOptions

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).RunnerOptions

## Hierarchy

- [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)

  ↳ **`RunnerOptions`**

## Table of contents

### Properties

- [\_\_binaryResponse](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#__binaryresponse)
- [body](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#body)
- [headers](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#headers)
- [httpAgent](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#httpagent)
- [idempotencyKey](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#idempotencykey)
- [maxChatCompletions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#maxchatcompletions)
- [maxRetries](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#maxretries)
- [method](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#method)
- [path](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#path)
- [query](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#query)
- [signal](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#signal)
- [stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#stream)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.RunnerOptions#timeout)

## Properties

### \_\_binaryResponse

• `Optional` **\_\_binaryResponse**: `boolean`

#### Inherited from

Core.RequestOptions.\_\_binaryResponse

#### Defined in

node_modules/openai/core.d.ts:193

___

### body

• `Optional` **body**: [`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>

#### Inherited from

Core.RequestOptions.body

#### Defined in

node_modules/openai/core.d.ts:185

___

### headers

• `Optional` **headers**: [`Headers`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#headers)

#### Inherited from

Core.RequestOptions.headers

#### Defined in

node_modules/openai/core.d.ts:186

___

### httpAgent

• `Optional` **httpAgent**: [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Inherited from

Core.RequestOptions.httpAgent

#### Defined in

node_modules/openai/core.d.ts:190

___

### idempotencyKey

• `Optional` **idempotencyKey**: `string`

#### Inherited from

Core.RequestOptions.idempotencyKey

#### Defined in

node_modules/openai/core.d.ts:192

___

### maxChatCompletions

• `Optional` **maxChatCompletions**: `number`

How many requests to make before canceling. Default 10.

#### Defined in

node_modules/openai/lib/AbstractChatCompletionRunner.d.ts:11

___

### maxRetries

• `Optional` **maxRetries**: `number`

#### Inherited from

Core.RequestOptions.maxRetries

#### Defined in

node_modules/openai/core.d.ts:187

___

### method

• `Optional` **method**: [`HTTPMethod`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#httpmethod)

#### Inherited from

Core.RequestOptions.method

#### Defined in

node_modules/openai/core.d.ts:182

___

### path

• `Optional` **path**: `string`

#### Inherited from

Core.RequestOptions.path

#### Defined in

node_modules/openai/core.d.ts:183

___

### query

• `Optional` **query**: [`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>

#### Inherited from

Core.RequestOptions.query

#### Defined in

node_modules/openai/core.d.ts:184

___

### signal

• `Optional` **signal**: ``null`` \| [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal)

#### Inherited from

Core.RequestOptions.signal

#### Defined in

node_modules/openai/core.d.ts:191

___

### stream

• `Optional` **stream**: `boolean`

#### Inherited from

Core.RequestOptions.stream

#### Defined in

node_modules/openai/core.d.ts:188

___

### timeout

• `Optional` **timeout**: `number`

#### Inherited from

Core.RequestOptions.timeout

#### Defined in

node_modules/openai/core.d.ts:189
