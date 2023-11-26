# Interface: FineTuningJob

[FineTuning](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning).[Jobs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs).FineTuningJob

The `fine_tuning.job` object represents a fine-tuning job that has been created
through the API.

## Table of contents

### Properties

- [created\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#created_at)
- [error](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#error)
- [fine\_tuned\_model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#fine_tuned_model)
- [finished\_at](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#finished_at)
- [hyperparameters](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#hyperparameters)
- [id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#id)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#model)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#object)
- [organization\_id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#organization_id)
- [result\_files](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#result_files)
- [status](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#status)
- [trained\_tokens](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#trained_tokens)
- [training\_file](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#training_file)
- [validation\_file](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob#validation_file)

## Properties

### created\_at

• **created\_at**: `number`

The Unix timestamp (in seconds) for when the fine-tuning job was created.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:52

___

### error

• **error**: ``null`` \| [`Error`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob.Error)

For fine-tuning jobs that have `failed`, this will contain more information on
the cause of the failure.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:57

___

### fine\_tuned\_model

• **fine\_tuned\_model**: ``null`` \| `string`

The name of the fine-tuned model that is being created. The value will be null
if the fine-tuning job is still running.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:62

___

### finished\_at

• **finished\_at**: ``null`` \| `number`

The Unix timestamp (in seconds) for when the fine-tuning job was finished. The
value will be null if the fine-tuning job is still running.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:67

___

### hyperparameters

• **hyperparameters**: [`Hyperparameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob.Hyperparameters)

The hyperparameters used for the fine-tuning job. See the
[fine-tuning guide](https://platform.openai.com/docs/guides/fine-tuning) for
more details.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:73

___

### id

• **id**: `string`

The object identifier, which can be referenced in the API endpoints.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:48

___

### model

• **model**: `string`

The base model that is being fine-tuned.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:77

___

### object

• **object**: ``"fine_tuning.job"``

The object type, which is always "fine_tuning.job".

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:81

___

### organization\_id

• **organization\_id**: `string`

The organization that owns the fine-tuning job.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:85

___

### result\_files

• **result\_files**: `string`[]

The compiled results file ID(s) for the fine-tuning job. You can retrieve the
results with the
[Files API](https://platform.openai.com/docs/api-reference/files/retrieve-contents).

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:91

___

### status

• **status**: ``"cancelled"`` \| ``"failed"`` \| ``"queued"`` \| ``"validating_files"`` \| ``"running"`` \| ``"succeeded"``

The current status of the fine-tuning job, which can be either
`validating_files`, `queued`, `running`, `succeeded`, `failed`, or `cancelled`.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:96

___

### trained\_tokens

• **trained\_tokens**: ``null`` \| `number`

The total number of billable tokens processed by this fine-tuning job. The value
will be null if the fine-tuning job is still running.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:101

___

### training\_file

• **training\_file**: `string`

The file ID used for training. You can retrieve the training data with the
[Files API](https://platform.openai.com/docs/api-reference/files/retrieve-contents).

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:106

___

### validation\_file

• **validation\_file**: ``null`` \| `string`

The file ID used for validation. You can retrieve the validation results with
the
[Files API](https://platform.openai.com/docs/api-reference/files/retrieve-contents).

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:112
