# Interface: ServiceWorkerRegistration

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ServiceWorkerRegistration

This ServiceWorker API interface represents the service worker registration. You register a service worker to control one or more pages that share the same origin.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration)

## Hierarchy

- `EventTarget`

  ↳ **`ServiceWorkerRegistration`**

## Table of contents

### Properties

- [active](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#active)
- [installing](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#installing)
- [navigationPreload](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#navigationpreload)
- [onupdatefound](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#onupdatefound)
- [pushManager](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#pushmanager)
- [scope](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#scope)
- [updateViaCache](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#updateviacache)
- [waiting](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#waiting)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#dispatchevent)
- [getNotifications](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#getnotifications)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#removeeventlistener)
- [showNotification](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#shownotification)
- [unregister](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#unregister)
- [update](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistration#update)

## Properties

### active

• `Readonly` **active**: ``null`` \| [`ServiceWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworker)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/active)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21214

___

### installing

• `Readonly` **installing**: ``null`` \| [`ServiceWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworker)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/installing)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21216

___

### navigationPreload

• `Readonly` **navigationPreload**: [`NavigationPreloadManager`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#navigationpreloadmanager)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/navigationPreload)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21218

___

### onupdatefound

• **onupdatefound**: ``null`` \| (`this`: [`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/updatefound_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21220

___

### pushManager

• `Readonly` **pushManager**: [`PushManager`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pushmanager)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/pushManager)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21222

___

### scope

• `Readonly` **scope**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/scope)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21224

___

### updateViaCache

• `Readonly` **updateViaCache**: [`ServiceWorkerUpdateViaCache`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerupdateviacache)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/updateViaCache)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21226

___

### waiting

• `Readonly` **waiting**: ``null`` \| [`ServiceWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworker)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/waiting)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21228

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"updatefound"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration), `ev`: [`ServiceWorkerRegistrationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistrationEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21237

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

node_modules/typescript/lib/lib.dom.d.ts:21238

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

### getNotifications

▸ **getNotifications**(`filter?`): `Promise`\<[`Notification`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#notification)[]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/getNotifications)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filter?` | [`GetNotificationOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GetNotificationOptions) |

#### Returns

`Promise`\<[`Notification`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#notification)[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21230

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"updatefound"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration), `ev`: [`ServiceWorkerRegistrationEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerRegistrationEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21239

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

node_modules/typescript/lib/lib.dom.d.ts:21240

___

### showNotification

▸ **showNotification**(`title`, `options?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/showNotification)

#### Parameters

| Name | Type |
| :------ | :------ |
| `title` | `string` |
| `options?` | [`NotificationOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NotificationOptions) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21232

___

### unregister

▸ **unregister**(): `Promise`\<`boolean`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/unregister)

#### Returns

`Promise`\<`boolean`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21234

___

### update

▸ **update**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerRegistration/update)

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21236
