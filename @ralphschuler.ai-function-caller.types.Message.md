# Module: types/Message

## Table of contents

### Enumerations

- [MessageRole](../wiki/@ralphschuler.ai-function-caller.types.Message.MessageRole)

### Type Aliases

- [Message](../wiki/@ralphschuler.ai-function-caller.types.Message#message)
- [MessageContent](../wiki/@ralphschuler.ai-function-caller.types.Message#messagecontent)
- [MessageSender](../wiki/@ralphschuler.ai-function-caller.types.Message#messagesender)

## Type Aliases

### Message

Ƭ **Message**: `Object`

Represents a message in the system.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `content` | [`MessageContent`](../wiki/@ralphschuler.ai-function-caller.types.Message#messagecontent) \| ``null`` | The content of the message, which can be null. |
| `function_call?` | [`AIFunctionCall`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall) | Optional AI function call associated with the message. |
| `name` | [`MessageSender`](../wiki/@ralphschuler.ai-function-caller.types.Message#messagesender) | The name of the message sender. |
| `role` | [`MessageRole`](../wiki/@ralphschuler.ai-function-caller.types.Message.MessageRole) | The role of the message sender. |

#### Defined in

[packages/ai-function-caller/src/types/Message.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/Message.ts#L6)

___

### MessageContent

Ƭ **MessageContent**: `string`

Defines the content of a message, represented as a string.

#### Defined in

[packages/ai-function-caller/src/types/Message.ts:20](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/Message.ts#L20)

___

### MessageSender

Ƭ **MessageSender**: `string`

Represents the sender of a message, identified by a string.

#### Defined in

[packages/ai-function-caller/src/types/Message.ts:39](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/Message.ts#L39)
