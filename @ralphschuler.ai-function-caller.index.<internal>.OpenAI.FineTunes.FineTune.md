# Interface: FineTune

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[FineTunes](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes).FineTune

The `FineTune` object represents a legacy fine-tune job that has been created
through the API.

## Table of contents

### Properties

- [created\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#created_at)
- [events](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#events)
- [fine\_tuned\_model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#fine_tuned_model)
- [hyperparams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#hyperparams)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#id)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#model)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#object)
- [organization\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#organization_id)
- [result\_files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#result_files)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#status)
- [training\_files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#training_files)
- [updated\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#updated_at)
- [validation\_files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune#validation_files)

## Properties

### created\_at

• **created\_at**: `number`

The Unix timestamp (in seconds) for when the fine-tuning job was created.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:56

___

### events

• `Optional` **events**: [`FineTuneEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneEvent)[]

The list of events that have been observed in the lifecycle of the FineTune job.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:103

___

### fine\_tuned\_model

• **fine\_tuned\_model**: ``null`` \| `string`

The name of the fine-tuned model that is being created.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:60

___

### hyperparams

• **hyperparams**: [`Hyperparams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune.Hyperparams)

The hyperparameters used for the fine-tuning job. See the
[fine-tuning guide](https://platform.openai.com/docs/guides/legacy-fine-tuning/hyperparameters)
for more details.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:66

___

### id

• **id**: `string`

The object identifier, which can be referenced in the API endpoints.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:52

___

### model

• **model**: `string`

The base model that is being fine-tuned.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:70

___

### object

• **object**: ``"fine-tune"``

The object type, which is always "fine-tune".

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:74

___

### organization\_id

• **organization\_id**: `string`

The organization that owns the fine-tuning job.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:78

___

### result\_files

• **result\_files**: [`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)[]

The compiled results files for the fine-tuning job.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:82

___

### status

• **status**: `string`

The current status of the fine-tuning job, which can be either `created`,
`running`, `succeeded`, `failed`, or `cancelled`.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:87

___

### training\_files

• **training\_files**: [`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)[]

The list of files used for training.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:91

___

### updated\_at

• **updated\_at**: `number`

The Unix timestamp (in seconds) for when the fine-tuning job was last updated.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:95

___

### validation\_files

• **validation\_files**: [`FileObject`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Files.FileObject)[]

The list of files used for validation.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:99
