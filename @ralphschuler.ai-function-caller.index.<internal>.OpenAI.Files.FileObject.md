# Interface: FileObject

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files).FileObject

The `File` object represents a document that has been uploaded to OpenAI.

## Table of contents

### Properties

- [bytes](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject#bytes)
- [created\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject#created_at)
- [filename](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject#filename)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject#id)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject#object)
- [purpose](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject#purpose)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject#status)
- [status\_details](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject#status_details)

## Properties

### bytes

• **bytes**: `number`

The size of the file, in bytes.

#### Defined in

node_modules/openai/resources/files.d.ts:74

___

### created\_at

• **created\_at**: `number`

The Unix timestamp (in seconds) for when the file was created.

#### Defined in

node_modules/openai/resources/files.d.ts:78

___

### filename

• **filename**: `string`

The name of the file.

#### Defined in

node_modules/openai/resources/files.d.ts:82

___

### id

• **id**: `string`

The file identifier, which can be referenced in the API endpoints.

#### Defined in

node_modules/openai/resources/files.d.ts:70

___

### object

• **object**: ``"file"``

The object type, which is always `file`.

#### Defined in

node_modules/openai/resources/files.d.ts:86

___

### purpose

• **purpose**: ``"fine-tune"`` \| ``"fine-tune-results"`` \| ``"assistants"`` \| ``"assistants_output"``

The intended purpose of the file. Supported values are `fine-tune`,
`fine-tune-results`, `assistants`, and `assistants_output`.

#### Defined in

node_modules/openai/resources/files.d.ts:91

___

### status

• **status**: ``"error"`` \| ``"uploaded"`` \| ``"processed"``

Deprecated. The current status of the file, which can be either `uploaded`,
`processed`, or `error`.

#### Defined in

node_modules/openai/resources/files.d.ts:96

___

### status\_details

• `Optional` **status\_details**: `string`

Deprecated. For details on why a fine-tuning training file failed validation,
see the `error` field on `fine_tuning.job`.

#### Defined in

node_modules/openai/resources/files.d.ts:101
