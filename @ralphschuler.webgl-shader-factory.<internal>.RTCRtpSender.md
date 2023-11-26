# Interface: RTCRtpSender

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).RTCRtpSender

Provides the ability to control and obtain details about how a particular MediaStreamTrack is encoded and sent to a remote peer.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpSender)

## Table of contents

### Properties

- [dtmf](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSender#dtmf)
- [track](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSender#track)
- [transport](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSender#transport)

### Methods

- [getParameters](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSender#getparameters)
- [getStats](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSender#getstats)
- [replaceTrack](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSender#replacetrack)
- [setParameters](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSender#setparameters)
- [setStreams](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSender#setstreams)

## Properties

### dtmf

• `Readonly` **dtmf**: ``null`` \| [`RTCDTMFSender`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtmfsender)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpSender/dtmf)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18253

___

### track

• `Readonly` **track**: ``null`` \| [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpSender/track)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18255

___

### transport

• `Readonly` **transport**: ``null`` \| [`RTCDtlsTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtlstransport)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpSender/transport)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18257

## Methods

### getParameters

▸ **getParameters**(): [`RTCRtpSendParameters`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSendParameters)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpSender/getParameters)

#### Returns

[`RTCRtpSendParameters`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSendParameters)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18259

___

### getStats

▸ **getStats**(): `Promise`\<[`RTCStatsReport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcstatsreport)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpSender/getStats)

#### Returns

`Promise`\<[`RTCStatsReport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcstatsreport)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18261

___

### replaceTrack

▸ **replaceTrack**(`withTrack`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpSender/replaceTrack)

#### Parameters

| Name | Type |
| :------ | :------ |
| `withTrack` | ``null`` \| [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18263

___

### setParameters

▸ **setParameters**(`parameters`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpSender/setParameters)

#### Parameters

| Name | Type |
| :------ | :------ |
| `parameters` | [`RTCRtpSendParameters`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSendParameters) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18265

___

### setStreams

▸ **setStreams**(`...streams`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpSender/setStreams)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...streams` | [`MediaStream`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastream)[] |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18267
