# Interface: MediaKeyStatusMap

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MediaKeyStatusMap

This EncryptedMediaExtensions API interface is a read-only map of media key statuses by key IDs.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeyStatusMap)

## Table of contents

### Properties

- [size](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeyStatusMap#size)

### Methods

- [forEach](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeyStatusMap#foreach)
- [get](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeyStatusMap#get)
- [has](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeyStatusMap#has)

## Properties

### size

• `Readonly` **size**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeyStatusMap/size)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14979

## Methods

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`value`: [`MediaKeyStatus`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeystatus), `key`: [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource), `parent`: [`MediaKeyStatusMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeystatusmap)) => `void` |
| `thisArg?` | `any` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14984

___

### get

▸ **get**(`keyId`): `undefined` \| [`MediaKeyStatus`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeystatus)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeyStatusMap/get)

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyId` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`undefined` \| [`MediaKeyStatus`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeystatus)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14981

___

### has

▸ **has**(`keyId`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeyStatusMap/has)

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyId` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14983
