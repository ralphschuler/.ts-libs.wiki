# Interface: AudioBuffer

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).AudioBuffer

A short audio asset residing in memory, created from an audio file using the AudioContext.decodeAudioData() method, or from raw data using AudioContext.createBuffer(). Once put into an AudioBuffer, the audio can then be played by being passed into an AudioBufferSourceNode.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AudioBuffer)

## Table of contents

### Properties

- [duration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AudioBuffer#duration)
- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AudioBuffer#length)
- [numberOfChannels](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AudioBuffer#numberofchannels)
- [sampleRate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AudioBuffer#samplerate)

### Methods

- [copyFromChannel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AudioBuffer#copyfromchannel)
- [copyToChannel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AudioBuffer#copytochannel)
- [getChannelData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AudioBuffer#getchanneldata)

## Properties

### duration

• `Readonly` **duration**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AudioBuffer/duration)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2601

___

### length

• `Readonly` **length**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AudioBuffer/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2603

___

### numberOfChannels

• `Readonly` **numberOfChannels**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AudioBuffer/numberOfChannels)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2605

___

### sampleRate

• `Readonly` **sampleRate**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AudioBuffer/sampleRate)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2607

## Methods

### copyFromChannel

▸ **copyFromChannel**(`destination`, `channelNumber`, `bufferOffset?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AudioBuffer/copyFromChannel)

#### Parameters

| Name | Type |
| :------ | :------ |
| `destination` | `Float32Array` |
| `channelNumber` | `number` |
| `bufferOffset?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2609

___

### copyToChannel

▸ **copyToChannel**(`source`, `channelNumber`, `bufferOffset?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AudioBuffer/copyToChannel)

#### Parameters

| Name | Type |
| :------ | :------ |
| `source` | `Float32Array` |
| `channelNumber` | `number` |
| `bufferOffset?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2611

___

### getChannelData

▸ **getChannelData**(`channel`): `Float32Array`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/AudioBuffer/getChannelData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `channel` | `number` |

#### Returns

`Float32Array`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2613
