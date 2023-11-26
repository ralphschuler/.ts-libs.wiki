# Interface: TranslationCreateParams

[Audio](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio).[Translations](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations).TranslationCreateParams

## Table of contents

### Properties

- [file](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations.TranslationCreateParams#file)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations.TranslationCreateParams#model)
- [prompt](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations.TranslationCreateParams#prompt)
- [response\_format](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations.TranslationCreateParams#response_format)
- [temperature](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Translations.TranslationCreateParams#temperature)

## Properties

### file

• **file**: [`Uploadable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#uploadable)

The audio file object (not file name) translate, in one of these formats: flac,
mp3, mp4, mpeg, mpga, m4a, ogg, wav, or webm.

#### Defined in

node_modules/openai/resources/audio/translations.d.ts:19

___

### model

• **model**: `string` & {} \| ``"whisper-1"``

ID of the model to use. Only `whisper-1` is currently available.

#### Defined in

node_modules/openai/resources/audio/translations.d.ts:23

___

### prompt

• `Optional` **prompt**: `string`

An optional text to guide the model's style or continue a previous audio
segment. The
[prompt](https://platform.openai.com/docs/guides/speech-to-text/prompting)
should be in English.

#### Defined in

node_modules/openai/resources/audio/translations.d.ts:30

___

### response\_format

• `Optional` **response\_format**: `string`

The format of the transcript output, in one of these options: `json`, `text`,
`srt`, `verbose_json`, or `vtt`.

#### Defined in

node_modules/openai/resources/audio/translations.d.ts:35

___

### temperature

• `Optional` **temperature**: `number`

The sampling temperature, between 0 and 1. Higher values like 0.8 will make the
output more random, while lower values like 0.2 will make it more focused and
deterministic. If set to 0, the model will use
[log probability](https://en.wikipedia.org/wiki/Log_probability) to
automatically increase the temperature until certain thresholds are hit.

#### Defined in

node_modules/openai/resources/audio/translations.d.ts:43
