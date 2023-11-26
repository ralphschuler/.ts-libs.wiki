# Interface: FontFaceSet

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).FontFaceSet

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FontFaceSet)

## Hierarchy

- `EventTarget`

  ↳ **`FontFaceSet`**

## Table of contents

### Properties

- [onloading](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#onloading)
- [onloadingdone](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#onloadingdone)
- [onloadingerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#onloadingerror)
- [ready](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#ready)
- [status](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#status)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#addeventlistener)
- [check](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#check)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#dispatchevent)
- [forEach](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#foreach)
- [load](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#load)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSet#removeeventlistener)

## Properties

### onloading

• **onloading**: ``null`` \| (`this`: [`FontFaceSet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontfaceset), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FontFaceSet/loading_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8564

___

### onloadingdone

• **onloadingdone**: ``null`` \| (`this`: [`FontFaceSet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontfaceset), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FontFaceSet/loadingdone_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8566

___

### onloadingerror

• **onloadingerror**: ``null`` \| (`this`: [`FontFaceSet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontfaceset), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FontFaceSet/loadingerror_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8568

___

### ready

• `Readonly` **ready**: `Promise`\<[`FontFaceSet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontfaceset)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FontFaceSet/ready)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8570

___

### status

• `Readonly` **status**: [`FontFaceSetLoadStatus`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontfacesetloadstatus)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FontFaceSet/status)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8572

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`FontFaceSetEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSetEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`FontFaceSet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontfaceset), `ev`: [`FontFaceSetEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSetEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8578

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

node_modules/typescript/lib/lib.dom.d.ts:8579

___

### check

▸ **check**(`font`, `text?`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FontFaceSet/check)

#### Parameters

| Name | Type |
| :------ | :------ |
| `font` | `string` |
| `text?` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8574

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

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`value`: [`FontFace`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontface), `key`: [`FontFace`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontface), `parent`: [`FontFaceSet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontfaceset)) => `void` |
| `thisArg?` | `any` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8577

___

### load

▸ **load**(`font`, `text?`): `Promise`\<[`FontFace`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontface)[]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/FontFaceSet/load)

#### Parameters

| Name | Type |
| :------ | :------ |
| `font` | `string` |
| `text?` | `string` |

#### Returns

`Promise`\<[`FontFace`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontface)[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8576

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`FontFaceSetEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSetEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`FontFaceSet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#fontfaceset), `ev`: [`FontFaceSetEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FontFaceSetEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8580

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

node_modules/typescript/lib/lib.dom.d.ts:8581
