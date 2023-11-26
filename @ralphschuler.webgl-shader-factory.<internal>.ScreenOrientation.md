# Interface: ScreenOrientation

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ScreenOrientation

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ScreenOrientation)

## Hierarchy

- `EventTarget`

  ↳ **`ScreenOrientation`**

## Table of contents

### Properties

- [angle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScreenOrientation#angle)
- [onchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScreenOrientation#onchange)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScreenOrientation#type)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScreenOrientation#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScreenOrientation#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScreenOrientation#removeeventlistener)
- [unlock](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScreenOrientation#unlock)

## Properties

### angle

• `Readonly` **angle**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ScreenOrientation/angle)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20983

___

### onchange

• **onchange**: ``null`` \| (`this`: [`ScreenOrientation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#screenorientation), `ev`: `Event`) => `any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20984

___

### type

• `Readonly` **type**: [`OrientationType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#orientationtype)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ScreenOrientation/type)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20986

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`ScreenOrientation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#screenorientation), `ev`: [`ScreenOrientationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScreenOrientationEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20989

▸ **addEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20990

___

### dispatchEvent

▸ **dispatchEvent**(`event`): `boolean`

Dispatches a synthetic event event to target and returns true if either event's cancelable attribute value is false or its preventDefault() method was not invoked, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/dispatchEvent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |

#### Returns

`boolean`

#### Inherited from

EventTarget.dispatchEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8217

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`ScreenOrientation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#screenorientation), `ev`: [`ScreenOrientationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScreenOrientationEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20991

▸ **removeEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20992

___

### unlock

▸ **unlock**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ScreenOrientation/unlock)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20988
