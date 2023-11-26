# Interface: ServiceWorkerContainer

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ServiceWorkerContainer

The ServiceWorkerContainer interface of the ServiceWorker API provides an object representing the service worker as an overall unit in the network ecosystem, including facilities to register, unregister and update service workers, and access the state of service workers and their registrations.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerContainer)

## Hierarchy

- `EventTarget`

  ↳ **`ServiceWorkerContainer`**

## Table of contents

### Properties

- [controller](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#controller)
- [oncontrollerchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#oncontrollerchange)
- [onmessage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#onmessage)
- [onmessageerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#onmessageerror)
- [ready](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#ready)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#dispatchevent)
- [getRegistration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#getregistration)
- [getRegistrations](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#getregistrations)
- [register](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#register)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#removeeventlistener)
- [startMessages](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainer#startmessages)

## Properties

### controller

• `Readonly` **controller**: ``null`` \| [`ServiceWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworker)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerContainer/controller)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21175

___

### oncontrollerchange

• **oncontrollerchange**: ``null`` \| (`this`: [`ServiceWorkerContainer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkercontainer), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerContainer/controllerchange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21177

___

### onmessage

• **onmessage**: ``null`` \| (`this`: [`ServiceWorkerContainer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkercontainer), `ev`: [`MessageEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#messageevent)\<`any`\>) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerContainer/message_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21179

___

### onmessageerror

• **onmessageerror**: ``null`` \| (`this`: [`ServiceWorkerContainer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkercontainer), `ev`: [`MessageEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#messageevent)\<`any`\>) => `any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21180

___

### ready

• `Readonly` **ready**: `Promise`\<[`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerContainer/ready)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21182

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`ServiceWorkerContainerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainerEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`ServiceWorkerContainer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkercontainer), `ev`: [`ServiceWorkerContainerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainerEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21191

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

node_modules/typescript/lib/lib.dom.d.ts:21192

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

### getRegistration

▸ **getRegistration**(`clientURL?`): `Promise`\<`undefined` \| [`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerContainer/getRegistration)

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientURL?` | `string` \| `URL` |

#### Returns

`Promise`\<`undefined` \| [`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21184

___

### getRegistrations

▸ **getRegistrations**(): `Promise`\<readonly [`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration)[]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerContainer/getRegistrations)

#### Returns

`Promise`\<readonly [`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration)[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21186

___

### register

▸ **register**(`scriptURL`, `options?`): `Promise`\<[`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerContainer/register)

#### Parameters

| Name | Type |
| :------ | :------ |
| `scriptURL` | `string` \| `URL` |
| `options?` | [`RegistrationOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.RegistrationOptions) |

#### Returns

`Promise`\<[`ServiceWorkerRegistration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerregistration)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21188

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`ServiceWorkerContainerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainerEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`ServiceWorkerContainer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkercontainer), `ev`: [`ServiceWorkerContainerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerContainerEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21193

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

node_modules/typescript/lib/lib.dom.d.ts:21194

___

### startMessages

▸ **startMessages**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorkerContainer/startMessages)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21190
