# Interface: RTCRtpReceiver

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).RTCRtpReceiver

This WebRTC API interface manages the reception and decoding of data for a MediaStreamTrack on an RTCPeerConnection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpReceiver)

## Table of contents

### Properties

- [track](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpReceiver#track)
- [transport](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpReceiver#transport)

### Methods

- [getContributingSources](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpReceiver#getcontributingsources)
- [getParameters](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpReceiver#getparameters)
- [getStats](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpReceiver#getstats)
- [getSynchronizationSources](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpReceiver#getsynchronizationsources)

## Properties

### track

• `Readonly` **track**: [`MediaStreamTrack`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediastreamtrack)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpReceiver/track)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18226

___

### transport

• `Readonly` **transport**: ``null`` \| [`RTCDtlsTransport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcdtlstransport)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpReceiver/transport)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18228

## Methods

### getContributingSources

▸ **getContributingSources**(): [`RTCRtpContributingSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpContributingSource)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpReceiver/getContributingSources)

#### Returns

[`RTCRtpContributingSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpContributingSource)[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18230

___

### getParameters

▸ **getParameters**(): [`RTCRtpReceiveParameters`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpReceiveParameters)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpReceiver/getParameters)

#### Returns

[`RTCRtpReceiveParameters`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpReceiveParameters)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18232

___

### getStats

▸ **getStats**(): `Promise`\<[`RTCStatsReport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcstatsreport)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpReceiver/getStats)

#### Returns

`Promise`\<[`RTCStatsReport`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#rtcstatsreport)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18234

___

### getSynchronizationSources

▸ **getSynchronizationSources**(): [`RTCRtpSynchronizationSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSynchronizationSource)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/RTCRtpReceiver/getSynchronizationSources)

#### Returns

[`RTCRtpSynchronizationSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RTCRtpSynchronizationSource)[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18236
