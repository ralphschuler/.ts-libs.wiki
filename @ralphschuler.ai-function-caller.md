# Module: @ralphschuler/ai-function-caller

## Table of contents

### Enumerations

- [MessageRole](../wiki/@ralphschuler.ai-function-caller.MessageRole)

### Classes

- [AIFunctionCaller](../wiki/@ralphschuler.ai-function-caller.AIFunctionCaller)

### Type Aliases

- [AIFunction](../wiki/@ralphschuler.ai-function-caller#aifunction)
- [AIFunctionCall](../wiki/@ralphschuler.ai-function-caller#aifunctioncall)
- [Message](../wiki/@ralphschuler.ai-function-caller#message)
- [MessageContent](../wiki/@ralphschuler.ai-function-caller#messagecontent)
- [MessageSender](../wiki/@ralphschuler.ai-function-caller#messagesender)

## Type Aliases

### AIFunction

Ƭ **AIFunction**\<`AiFunctionCallResponse`\>: `Object`

Represents an AI function, including its name, description, parameters, and the method to execute it.

#### Type parameters

| Name | Description |
| :------ | :------ |
| `AiFunctionCallResponse` | The expected response type from the AI function call. |

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `description` | `AIFunctionDescription` | A description of the AI function. |
| `example?` | `AIFunctionExample` | An optional example of how the AI function can be used. |
| `method` | (`args`: `AIFunctionCallArguments`) => `Promise`\<`AiFunctionCallResponse`\> | The method to execute the AI function. |
| `name` | `AIFunctionName` | The name of the AI function. |
| `parameters` | `AIFunctionParameters` | The parameters required by the AI function. |

#### Defined in

[types/AIFunction.ts:84](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/ai-function-caller/src/types/AIFunction.ts#L84)

___

### AIFunctionCall

Ƭ **AIFunctionCall**: `Object`

Represents a call to an AI function, including the function name and arguments.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `arguments` | `AIFunctionCallArguments` | The arguments passed to the AI function. |
| `name` | `AIFunctionName` | The name of the AI function being called. |

#### Defined in

[types/AIFunction.ts:63](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/ai-function-caller/src/types/AIFunction.ts#L63)

___

### Message

Ƭ **Message**: `Object`

Represents a message in the system.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `content` | [`MessageContent`](../wiki/@ralphschuler.ai-function-caller#messagecontent) \| ``null`` | The content of the message, which can be null. |
| `function_call?` | [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller#aifunctioncall) | Optional AI function call associated with the message. |
| `name` | [`MessageSender`](../wiki/@ralphschuler.ai-function-caller#messagesender) | The name of the message sender. |
| `role` | [`MessageRole`](../wiki/@ralphschuler.ai-function-caller.MessageRole) | The role of the message sender. |

#### Defined in

[types/Message.ts:6](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/ai-function-caller/src/types/Message.ts#L6)

___

### MessageContent

Ƭ **MessageContent**: `string`

Defines the content of a message, represented as a string.

#### Defined in

[types/Message.ts:20](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/ai-function-caller/src/types/Message.ts#L20)

___

### MessageSender

Ƭ **MessageSender**: `string`

Represents the sender of a message, identified by a string.

#### Defined in

[types/Message.ts:39](https://github.com/ralphschuler/ts-libs/blob/b5c6291/packages/ai-function-caller/src/types/Message.ts#L39)
