# Interface: TranscriptionCreateParams

[Audio](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio).[Transcriptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions).TranscriptionCreateParams

## Table of contents

### Properties

- [file](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions.TranscriptionCreateParams#file)
- [language](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions.TranscriptionCreateParams#language)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions.TranscriptionCreateParams#model)
- [prompt](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions.TranscriptionCreateParams#prompt)
- [response\_format](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions.TranscriptionCreateParams#response_format)
- [temperature](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Transcriptions.TranscriptionCreateParams#temperature)

## Properties

### file

• **file**: [`Uploadable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#uploadable)

The audio file object (not file name) to transcribe, in one of these formats:
flac, mp3, mp4, mpeg, mpga, m4a, ogg, wav, or webm.

#### Defined in

node_modules/openai/resources/audio/transcriptions.d.ts:19

___

### language

• `Optional` **language**: `string`

The language of the input audio. Supplying the input language in
[ISO-639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) format will
improve accuracy and latency.

#### Defined in

node_modules/openai/resources/audio/transcriptions.d.ts:29

___

### model

• **model**: `string` & {} \| ``"whisper-1"``

ID of the model to use. Only `whisper-1` is currently available.

#### Defined in

node_modules/openai/resources/audio/transcriptions.d.ts:23

___

### prompt

• `Optional` **prompt**: `string`

An optional text to guide the model's style or continue a previous audio
segment. The
[prompt](https://platform.openai.com/docs/guides/speech-to-text/prompting)
should match the audio language.

#### Defined in

node_modules/openai/resources/audio/transcriptions.d.ts:36

___

### response\_format

• `Optional` **response\_format**: ``"json"`` \| ``"text"`` \| ``"srt"`` \| ``"verbose_json"`` \| ``"vtt"``

The format of the transcript output, in one of these options: `json`, `text`,
`srt`, `verbose_json`, or `vtt`.

#### Defined in

node_modules/openai/resources/audio/transcriptions.d.ts:41

___

### temperature

• `Optional` **temperature**: `number`

The sampling temperature, between 0 and 1. Higher values like 0.8 will make the
output more random, while lower values like 0.2 will make it more focused and
deterministic. If set to 0, the model will use
[log probability](https://en.wikipedia.org/wiki/Log_probability) to
automatically increase the temperature until certain thresholds are hit.

#### Defined in

node_modules/openai/resources/audio/transcriptions.d.ts:49
