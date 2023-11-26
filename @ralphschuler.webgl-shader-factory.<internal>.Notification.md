# Interface: Notification

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Notification

This Notifications API interface is used to configure and display desktop notifications to the user.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification)

## Hierarchy

- `EventTarget`

  ↳ **`Notification`**

## Table of contents

### Properties

- [body](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#body)
- [data](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#data)
- [dir](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#dir)
- [icon](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#icon)
- [lang](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#lang)
- [onclick](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#onclick)
- [onclose](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#onclose)
- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#onerror)
- [onshow](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#onshow)
- [silent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#silent)
- [tag](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#tag)
- [title](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#title)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#addeventlistener)
- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#close)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Notification#removeeventlistener)

## Properties

### body

• `Readonly` **body**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/body)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16386

___

### data

• `Readonly` **data**: `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/data)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16388

___

### dir

• `Readonly` **dir**: [`NotificationDirection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#notificationdirection)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/dir)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16390

___

### icon

• `Readonly` **icon**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/icon)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16392

___

### lang

• `Readonly` **lang**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/lang)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16394

___

### onclick

• **onclick**: ``null`` \| (`this`: [`Notification`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#notification), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/click_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16396

___

### onclose

• **onclose**: ``null`` \| (`this`: [`Notification`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#notification), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/close_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16398

___

### onerror

• **onerror**: ``null`` \| (`this`: [`Notification`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#notification), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/error_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16400

___

### onshow

• **onshow**: ``null`` \| (`this`: [`Notification`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#notification), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/show_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16402

___

### silent

• `Readonly` **silent**: ``null`` \| `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/silent)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16404

___

### tag

• `Readonly` **tag**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/tag)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16406

___

### title

• `Readonly` **title**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/title)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16408

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`NotificationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NotificationEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`Notification`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#notification), `ev`: [`NotificationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NotificationEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16411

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

node_modules/typescript/lib/lib.dom.d.ts:16412

___

### close

▸ **close**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Notification/close)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16410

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
| `K` | extends keyof [`NotificationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NotificationEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`Notification`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#notification), `ev`: [`NotificationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NotificationEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16413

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

node_modules/typescript/lib/lib.dom.d.ts:16414
