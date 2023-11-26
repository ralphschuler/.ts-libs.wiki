# Interface: FineTuneCreateParams

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[FineTunes](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes).FineTuneCreateParams

## Table of contents

### Properties

- [batch\_size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#batch_size)
- [classification\_betas](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#classification_betas)
- [classification\_n\_classes](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#classification_n_classes)
- [classification\_positive\_class](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#classification_positive_class)
- [compute\_classification\_metrics](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#compute_classification_metrics)
- [hyperparameters](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#hyperparameters)
- [learning\_rate\_multiplier](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#learning_rate_multiplier)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#model)
- [prompt\_loss\_weight](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#prompt_loss_weight)
- [suffix](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#suffix)
- [training\_file](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#training_file)
- [validation\_file](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams#validation_file)

## Properties

### batch\_size

• `Optional` **batch\_size**: ``null`` \| `number`

The batch size to use for training. The batch size is the number of training
examples used to train a single forward and backward pass.

By default, the batch size will be dynamically configured to be ~0.2% of the
number of examples in the training set, capped at 256 - in general, we've found
that larger batch sizes tend to work better for larger datasets.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:182

___

### classification\_betas

• `Optional` **classification\_betas**: ``null`` \| `number`[]

If this is provided, we calculate F-beta scores at the specified beta values.
The F-beta score is a generalization of F-1 score. This is only used for binary
classification.

With a beta of 1 (i.e. the F-1 score), precision and recall are given the same
weight. A larger beta score puts more weight on recall and less on precision. A
smaller beta score puts more weight on precision and less on recall.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:192

___

### classification\_n\_classes

• `Optional` **classification\_n\_classes**: ``null`` \| `number`

The number of classes in a classification task.

This parameter is required for multiclass classification.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:198

___

### classification\_positive\_class

• `Optional` **classification\_positive\_class**: ``null`` \| `string`

The positive class in binary classification.

This parameter is needed to generate precision, recall, and F1 metrics when
doing binary classification.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:205

___

### compute\_classification\_metrics

• `Optional` **compute\_classification\_metrics**: ``null`` \| `boolean`

If set, we calculate classification-specific metrics such as accuracy and F-1
score using the validation set at the end of every epoch. These metrics can be
viewed in the
[results file](https://platform.openai.com/docs/guides/legacy-fine-tuning/analyzing-your-fine-tuned-model).

In order to compute classification metrics, you must provide a
`validation_file`. Additionally, you must specify `classification_n_classes` for
multiclass classification or `classification_positive_class` for binary
classification.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:217

___

### hyperparameters

• `Optional` **hyperparameters**: [`Hyperparameters`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneCreateParams.Hyperparameters)

The hyperparameters used for the fine-tuning job.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:221

___

### learning\_rate\_multiplier

• `Optional` **learning\_rate\_multiplier**: ``null`` \| `number`

The learning rate multiplier to use for training. The fine-tuning learning rate
is the original learning rate used for pretraining multiplied by this value.

By default, the learning rate multiplier is the 0.05, 0.1, or 0.2 depending on
final `batch_size` (larger learning rates tend to perform better with larger
batch sizes). We recommend experimenting with values in the range 0.02 to 0.2 to
see what produces the best results.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:231

___

### model

• `Optional` **model**: ``null`` \| `string` & {} \| ``"ada"`` \| ``"babbage"`` \| ``"curie"`` \| ``"davinci"``

The name of the base model to fine-tune. You can select one of "ada", "babbage",
"curie", "davinci", or a fine-tuned model created after 2022-04-21 and before
2023-08-22. To learn more about these models, see the
[Models](https://platform.openai.com/docs/models) documentation.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:238

___

### prompt\_loss\_weight

• `Optional` **prompt\_loss\_weight**: ``null`` \| `number`

The weight to use for loss on the prompt tokens. This controls how much the
model tries to learn to generate the prompt (as compared to the completion which
always has a weight of 1.0), and can add a stabilizing effect to training when
completions are short.

If prompts are extremely long (relative to completions), it may make sense to
reduce this weight so as to avoid over-prioritizing learning the prompt.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:248

___

### suffix

• `Optional` **suffix**: ``null`` \| `string`

A string of up to 40 characters that will be added to your fine-tuned model
name.

For example, a `suffix` of "custom-model-name" would produce a model name like
`ada:ft-your-org:custom-model-name-2022-02-15-04-21-04`.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:256

___

### training\_file

• **training\_file**: `string`

The ID of an uploaded file that contains training data.

See [upload file](https://platform.openai.com/docs/api-reference/files/upload)
for how to upload a file.

Your dataset must be formatted as a JSONL file, where each training example is a
JSON object with the keys "prompt" and "completion". Additionally, you must
upload your file with the purpose `fine-tune`.

See the
[fine-tuning guide](https://platform.openai.com/docs/guides/legacy-fine-tuning/creating-training-data)
for more details.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:173

___

### validation\_file

• `Optional` **validation\_file**: ``null`` \| `string`

The ID of an uploaded file that contains validation data.

If you provide this file, the data is used to generate validation metrics
periodically during fine-tuning. These metrics can be viewed in the
[fine-tuning results file](https://platform.openai.com/docs/guides/legacy-fine-tuning/analyzing-your-fine-tuned-model).
Your train and validation data should be mutually exclusive.

Your dataset must be formatted as a JSONL file, where each validation example is
a JSON object with the keys "prompt" and "completion". Additionally, you must
upload your file with the purpose `fine-tune`.

See the
[fine-tuning guide](https://platform.openai.com/docs/guides/legacy-fine-tuning/creating-training-data)
for more details.

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:273
