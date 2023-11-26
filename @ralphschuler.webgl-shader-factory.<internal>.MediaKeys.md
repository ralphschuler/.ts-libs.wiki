# Interface: MediaKeys

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MediaKeys

This EncryptedMediaExtensions API interface the represents a set of keys that an associated HTMLMediaElement can use for decryption of media data during playback.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeys)

## Table of contents

### Methods

- [createSession](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeys#createsession)
- [setServerCertificate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeys#setservercertificate)

## Methods

### createSession

▸ **createSession**(`sessionType?`): [`MediaKeySession`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysession)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeys/createSession)

#### Parameters

| Name | Type |
| :------ | :------ |
| `sessionType?` | [`MediaKeySessionType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysessiontype) |

#### Returns

[`MediaKeySession`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysession)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15020

___

### setServerCertificate

▸ **setServerCertificate**(`serverCertificate`): `Promise`\<`boolean`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeys/setServerCertificate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `serverCertificate` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`Promise`\<`boolean`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15022
