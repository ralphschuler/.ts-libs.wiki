# Class: Jobs

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[FineTuning](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning).Jobs

## Hierarchy

- [`APIResource`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource)

  ↳ **`Jobs`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs#constructor)

### Properties

- [\_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs#_client)

### Methods

- [cancel](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs#cancel)
- [create](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs#create)
- [list](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs#list)
- [listEvents](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs#listevents)
- [retrieve](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs#retrieve)

## Constructors

### constructor

• **new Jobs**(`client`): [`Jobs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs)

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI) |

#### Returns

[`Jobs`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs)

#### Inherited from

[APIResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource#constructor)

#### Defined in

node_modules/openai/resource.d.ts:4

## Properties

### \_client

• `Protected` **\_client**: [`OpenAI`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI)

#### Inherited from

[APIResource](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource).[_client](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIResource#_client)

#### Defined in

node_modules/openai/resource.d.ts:3

## Methods

### cancel

▸ **cancel**(`fineTuningJobId`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

Immediately cancel a fine-tune job.

#### Parameters

| Name | Type |
| :------ | :------ |
| `fineTuningJobId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:29

___

### create

▸ **create**(`body`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

Creates a job that fine-tunes a specified model from a given dataset.

Response includes details of the enqueued job including job status and the name
of the fine-tuned models once complete.

[Learn more about fine-tuning](https://platform.openai.com/docs/guides/fine-tuning)

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | [`JobCreateParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.JobCreateParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:14

___

### list

▸ **list**(`query?`, `options?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FineTuningJobsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobsPage), [`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

List your organization's fine-tuning jobs

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | [`JobListParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.JobListParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FineTuningJobsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobsPage), [`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:24

▸ **list**(`options?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FineTuningJobsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobsPage), [`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FineTuningJobsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobsPage), [`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:25

___

### listEvents

▸ **listEvents**(`fineTuningJobId`, `query?`, `options?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FineTuningJobEventsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobEventsPage), [`FineTuningJobEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobEvent)\>

Get status updates for a fine-tuning job.

#### Parameters

| Name | Type |
| :------ | :------ |
| `fineTuningJobId` | `string` |
| `query?` | [`JobListEventsParams`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.JobListEventsParams) |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FineTuningJobEventsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobEventsPage), [`FineTuningJobEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobEvent)\>

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:33

▸ **listEvents**(`fineTuningJobId`, `options?`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FineTuningJobEventsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobEventsPage), [`FineTuningJobEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobEvent)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `fineTuningJobId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<[`FineTuningJobEventsPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobEventsPage), [`FineTuningJobEvent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJobEvent)\>

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:34

___

### retrieve

▸ **retrieve**(`fineTuningJobId`, `options?`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

Get info about a fine-tuning job.

[Learn more about fine-tuning](https://platform.openai.com/docs/guides/fine-tuning)

#### Parameters

| Name | Type |
| :------ | :------ |
| `fineTuningJobId` | `string` |
| `options?` | [`RequestOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI#requestoptions)\<[`Readable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable) \| [`Record`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#record)\<`string`, `unknown`\>\> |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<[`FineTuningJob`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTuning.Jobs.FineTuningJob)\>

#### Defined in

node_modules/openai/resources/fine-tuning/jobs.d.ts:20
