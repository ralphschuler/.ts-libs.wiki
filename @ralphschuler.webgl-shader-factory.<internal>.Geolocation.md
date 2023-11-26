# Interface: Geolocation

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Geolocation

An object able to programmatically obtain the position of the device. It gives Web content access to the location of the device. This allows a Web site or app to offer customized results based on the user's location.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Geolocation)

## Table of contents

### Methods

- [clearWatch](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Geolocation#clearwatch)
- [getCurrentPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Geolocation#getcurrentposition)
- [watchPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Geolocation#watchposition)

## Methods

### clearWatch

▸ **clearWatch**(`watchId`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Geolocation/clearWatch)

#### Parameters

| Name | Type |
| :------ | :------ |
| `watchId` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8763

___

### getCurrentPosition

▸ **getCurrentPosition**(`successCallback`, `errorCallback?`, `options?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Geolocation/getCurrentPosition)

#### Parameters

| Name | Type |
| :------ | :------ |
| `successCallback` | [`PositionCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PositionCallback) |
| `errorCallback?` | ``null`` \| [`PositionErrorCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PositionErrorCallback) |
| `options?` | [`PositionOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PositionOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8765

___

### watchPosition

▸ **watchPosition**(`successCallback`, `errorCallback?`, `options?`): `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Geolocation/watchPosition)

#### Parameters

| Name | Type |
| :------ | :------ |
| `successCallback` | [`PositionCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PositionCallback) |
| `errorCallback?` | ``null`` \| [`PositionErrorCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PositionErrorCallback) |
| `options?` | [`PositionOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PositionOptions) |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8767
