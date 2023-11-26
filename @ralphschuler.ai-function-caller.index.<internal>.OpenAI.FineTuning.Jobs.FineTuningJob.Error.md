# Interface: Error

[Jobs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs).[FineTuningJob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob).Error

For fine-tuning jobs that have `failed`, this will contain more information on
the cause of the failure.

## Table of contents

### Properties

- [code](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob.Error#code)
- [message](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob.Error#message)
- [param](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob.Error#param)

## Properties

### code

• **code**: `string`

A machine-readable error code.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:123

___

### message

• **message**: `string`

A human-readable error message.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:127

___

### param

• **param**: ``null`` \| `string`

The parameter that was invalid, usually `training_file` or `validation_file`.
This field will be null if the failure was not parameter-specific.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:132
