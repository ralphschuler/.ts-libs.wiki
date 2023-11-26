# Interface: Hyperparameters

[Jobs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs).[FineTuningJob](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob).Hyperparameters

The hyperparameters used for the fine-tuning job. See the
[fine-tuning guide](https://platform.openai.com/docs/guides/fine-tuning) for
more details.

## Table of contents

### Properties

- [n\_epochs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob.Hyperparameters#n_epochs)

## Properties

### n\_epochs

• **n\_epochs**: `number` \| ``"auto"``

The number of epochs to train the model for. An epoch refers to one full cycle
through the training dataset. "auto" decides the optimal number of epochs based
on the size of the dataset. If setting the number manually, we support any
number between 1 and 50 epochs.

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:146
