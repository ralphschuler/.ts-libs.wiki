# Interface: FileListParams

[Messages](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages).[Files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files).FileListParams

## Hierarchy

- [`CursorPageParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPageParams)

  ↳ **`FileListParams`**

## Table of contents

### Properties

- [after](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files.FileListParams#after)
- [before](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files.FileListParams#before)
- [limit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files.FileListParams#limit)
- [order](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.Files.FileListParams#order)

## Properties

### after

• `Optional` **after**: `string`

Identifier for the last job from the previous pagination request.

#### Inherited from

[CursorPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPageParams).[after](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPageParams#after)

#### Defined in

node_modules/openai/pagination.d.ts:28

___

### before

• `Optional` **before**: `string`

A cursor for use in pagination. `before` is an object ID that defines your place
in the list. For instance, if you make a list request and receive 100 objects,
ending with obj_foo, your subsequent call can include before=obj_foo in order to
fetch the previous page of the list.

#### Defined in

node_modules/openai/resources/beta/threads/messages/files.d.ts:48

___

### limit

• `Optional` **limit**: `number`

Number of fine-tuning jobs to retrieve.

#### Inherited from

[CursorPageParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPageParams).[limit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.CursorPageParams#limit)

#### Defined in

node_modules/openai/pagination.d.ts:32

___

### order

• `Optional` **order**: ``"asc"`` \| ``"desc"``

Sort order by the `created_at` timestamp of the objects. `asc` for ascending
order and `desc` for descending order.

#### Defined in

node_modules/openai/resources/beta/threads/messages/files.d.ts:53
