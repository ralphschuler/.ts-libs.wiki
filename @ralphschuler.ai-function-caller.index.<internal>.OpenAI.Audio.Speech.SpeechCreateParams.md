# Interface: SpeechCreateParams

[Audio](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio).[Speech](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Speech).SpeechCreateParams

## Table of contents

### Properties

- [input](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Speech.SpeechCreateParams#input)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Speech.SpeechCreateParams#model)
- [response\_format](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Speech.SpeechCreateParams#response_format)
- [speed](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Speech.SpeechCreateParams#speed)
- [voice](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Audio.Speech.SpeechCreateParams#voice)

## Properties

### input

• **input**: `string`

The text to generate audio for. The maximum length is 4096 characters.

#### Defined in

node_modules/openai/resources/audio/speech.d.ts:15

___

### model

• **model**: `string` & {} \| ``"tts-1"`` \| ``"tts-1-hd"``

One of the available [TTS models](https://platform.openai.com/docs/models/tts):
`tts-1` or `tts-1-hd`

#### Defined in

node_modules/openai/resources/audio/speech.d.ts:20

___

### response\_format

• `Optional` **response\_format**: ``"mp3"`` \| ``"opus"`` \| ``"aac"`` \| ``"flac"``

The format to audio in. Supported formats are `mp3`, `opus`, `aac`, and `flac`.

#### Defined in

node_modules/openai/resources/audio/speech.d.ts:29

___

### speed

• `Optional` **speed**: `number`

The speed of the generated audio. Select a value from `0.25` to `4.0`. `1.0` is
the default.

#### Defined in

node_modules/openai/resources/audio/speech.d.ts:34

___

### voice

• **voice**: ``"alloy"`` \| ``"echo"`` \| ``"fable"`` \| ``"onyx"`` \| ``"nova"`` \| ``"shimmer"``

The voice to use when generating the audio. Supported voices are `alloy`,
`echo`, `fable`, `onyx`, `nova`, and `shimmer`.

#### Defined in

node_modules/openai/resources/audio/speech.d.ts:25
