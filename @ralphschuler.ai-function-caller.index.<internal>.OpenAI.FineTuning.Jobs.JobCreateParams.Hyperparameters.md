# Interface: Hyperparameters

[Jobs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs).[JobCreateParams](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.JobCreateParams).Hyperparameters

The hyperparameters used for the fine-tuning job.

## Table of contents

### Properties

- [batch\_size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.JobCreateParams.Hyperparameters#batch_size)
- [learning\_rate\_multiplier](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.JobCreateParams.Hyperparameters#learning_rate_multiplier)
- [n\_epochs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.JobCreateParams.Hyperparameters#n_epochs)

## Properties

### batch\_size

• `Optional` **batch\_size**: `number` \| ``"auto"``

Number of examples in each batch. A larger batch size means that model
parameters are updated less frequently, but with lower variance.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:215

___

### learning\_rate\_multiplier

• `Optional` **learning\_rate\_multiplier**: `number` \| ``"auto"``

Scaling factor for the learning rate. A smaller learning rate may be useful to
avoid overfitting.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:220

___

### n\_epochs

• `Optional` **n\_epochs**: `number` \| ``"auto"``

The number of epochs to train the model for. An epoch refers to one full cycle
through the training dataset.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:225
