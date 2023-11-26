# Interface: FineTuneListEventsParamsStreaming

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[FineTunes](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes).FineTuneListEventsParamsStreaming

## Hierarchy

- [`FineTuneListEventsParamsBase`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FineTuneListEventsParamsBase)

  ↳ **`FineTuneListEventsParamsStreaming`**

## Table of contents

### Properties

- [stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.FineTunes.FineTuneListEventsParamsStreaming#stream)

## Properties

### stream

• **stream**: ``true``

Whether to stream events for the fine-tune job. If set to true, events will be
sent as data-only
[server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events#Event_stream_format)
as they become available. The stream will terminate with a `data: [DONE]`
message when the job is finished (succeeded, cancelled, or failed).

If set to false, only events generated so far will be returned.

#### Overrides

[FineTuneListEventsParamsBase](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FineTuneListEventsParamsBase).[stream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FineTuneListEventsParamsBase#stream)

#### Defined in

node_modules/openai/resources/fine-tunes.d.ts:326
