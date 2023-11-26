# Interface: FileCreateParams

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files).FileCreateParams

## Table of contents

### Properties

- [file](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileCreateParams#file)
- [purpose](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileCreateParams#purpose)

## Properties

### file

• **file**: [`Uploadable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#uploadable)

The File object (not file name) to be uploaded.

#### Defined in

node_modules/openai/resources/files.d.ts:107

___

### purpose

• **purpose**: ``"fine-tune"`` \| ``"assistants"``

The intended purpose of the uploaded file.

Use "fine-tune" for
[Fine-tuning](https://platform.openai.com/docs/api-reference/fine-tuning) and
"assistants" for
[Assistants](https://platform.openai.com/docs/api-reference/assistants) and
[Messages](https://platform.openai.com/docs/api-reference/messages). This allows
us to validate the format of the uploaded file is correct for fine-tuning.

#### Defined in

node_modules/openai/resources/files.d.ts:118
