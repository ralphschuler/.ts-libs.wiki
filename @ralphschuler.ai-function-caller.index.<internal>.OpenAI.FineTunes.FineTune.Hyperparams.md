# Interface: Hyperparams

[FineTunes](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes).[FineTune](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune).Hyperparams

The hyperparameters used for the fine-tuning job. See the
[fine-tuning guide](https://platform.openai.com/docs/guides/legacy-fine-tuning/hyperparameters)
for more details.

## Table of contents

### Properties

- [batch\_size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune.Hyperparams#batch_size)
- [classification\_n\_classes](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune.Hyperparams#classification_n_classes)
- [classification\_positive\_class](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune.Hyperparams#classification_positive_class)
- [compute\_classification\_metrics](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune.Hyperparams#compute_classification_metrics)
- [learning\_rate\_multiplier](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune.Hyperparams#learning_rate_multiplier)
- [n\_epochs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune.Hyperparams#n_epochs)
- [prompt\_loss\_weight](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTune.Hyperparams#prompt_loss_weight)

## Properties

### batch\_size

• **batch\_size**: `number`

The batch size to use for training. The batch size is the number of training
examples used to train a single forward and backward pass.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:116

___

### classification\_n\_classes

• `Optional` **classification\_n\_classes**: `number`

The number of classes to use for computing classification metrics.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:133

___

### classification\_positive\_class

• `Optional` **classification\_positive\_class**: `string`

The positive class to use for computing classification metrics.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:137

___

### compute\_classification\_metrics

• `Optional` **compute\_classification\_metrics**: `boolean`

The classification metrics to compute using the validation dataset at the end of
every epoch.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:142

___

### learning\_rate\_multiplier

• **learning\_rate\_multiplier**: `number`

The learning rate multiplier to use for training.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:120

___

### n\_epochs

• **n\_epochs**: `number`

The number of epochs to train the model for. An epoch refers to one full cycle
through the training dataset.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:125

___

### prompt\_loss\_weight

• **prompt\_loss\_weight**: `number`

The weight to use for loss on the prompt tokens.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:129
