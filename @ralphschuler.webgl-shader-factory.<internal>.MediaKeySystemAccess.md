# Interface: MediaKeySystemAccess

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MediaKeySystemAccess

This EncryptedMediaExtensions API interface provides access to a Key System for decryption and/or a content protection provider. You can request an instance of this object using the Navigator.requestMediaKeySystemAccess method.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySystemAccess)

## Table of contents

### Properties

- [keySystem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySystemAccess#keysystem)

### Methods

- [createMediaKeys](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySystemAccess#createmediakeys)
- [getConfiguration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySystemAccess#getconfiguration)

## Properties

### keySystem

• `Readonly` **keySystem**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySystemAccess/keySystem)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15000

## Methods

### createMediaKeys

▸ **createMediaKeys**(): `Promise`\<[`MediaKeys`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeys)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySystemAccess/createMediaKeys)

#### Returns

`Promise`\<[`MediaKeys`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeys)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15002

___

### getConfiguration

▸ **getConfiguration**(): [`MediaKeySystemConfiguration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySystemConfiguration)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySystemAccess/getConfiguration)

#### Returns

[`MediaKeySystemConfiguration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySystemConfiguration)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15004
