# Interface: MediaQueryList

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MediaQueryList

Stores information on a media query applied to a document, and handles sending notifications to listeners when the media query state change (i.e. when the media query test starts or stops evaluating to true).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaQueryList)

## Hierarchy

- `EventTarget`

  ↳ **`MediaQueryList`**

## Table of contents

### Properties

- [matches](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryList#matches)
- [media](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryList#media)
- [onchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryList#onchange)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryList#addeventlistener)
- [addListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryList#addlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryList#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryList#removeeventlistener)
- [removeListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryList#removelistener)

## Properties

### matches

• `Readonly` **matches**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaQueryList/matches)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15079

___

### media

• `Readonly` **media**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaQueryList/media)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15081

___

### onchange

• **onchange**: ``null`` \| (`this`: [`MediaQueryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediaquerylist), `ev`: [`MediaQueryListEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediaquerylistevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaQueryList/change_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15083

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
| `listener` | (`this`: [`MediaQueryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediaquerylist), `ev`: [`MediaQueryListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryListEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15096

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

node_modules/typescript/lib/lib.dom.d.ts:15097

___

### addListener

▸ **addListener**(`callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | ``null`` \| (`this`: [`MediaQueryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediaquerylist), `ev`: [`MediaQueryListEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediaquerylistevent)) => `any` |

#### Returns

`void`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaQueryList/addListener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15089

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
| `listener` | (`this`: [`MediaQueryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediaquerylist), `ev`: [`MediaQueryListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaQueryListEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15098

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

node_modules/typescript/lib/lib.dom.d.ts:15099

___

### removeListener

▸ **removeListener**(`callback`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | ``null`` \| (`this`: [`MediaQueryList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediaquerylist), `ev`: [`MediaQueryListEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediaquerylistevent)) => `any` |

#### Returns

`void`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaQueryList/removeListener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15095
