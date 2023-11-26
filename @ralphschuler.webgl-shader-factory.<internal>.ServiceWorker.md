# Interface: ServiceWorker

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ServiceWorker

This ServiceWorker API interface provides a reference to a service worker. Multiple browsing contexts (e.g. pages, workers, etc.) can be associated with the same service worker, each through a unique ServiceWorker object.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorker)

## Hierarchy

- `EventTarget`

- [`AbstractWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker)

  ↳ **`ServiceWorker`**

## Table of contents

### Properties

- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorker#onerror)
- [onstatechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorker#onstatechange)
- [scriptURL](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorker#scripturl)
- [state](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorker#state)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorker#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorker#dispatchevent)
- [postMessage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorker#postmessage)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorker#removeeventlistener)

## Properties

### onerror

• **onerror**: ``null`` \| (`this`: [`AbstractWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker), `ev`: [`ErrorEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#errorevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorker/error_event)

#### Inherited from

[AbstractWorker](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker).[onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker#onerror)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2391

___

### onstatechange

• **onstatechange**: ``null`` \| (`this`: [`ServiceWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworker), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorker/statechange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21142

___

### scriptURL

• `Readonly` **scriptURL**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorker/scriptURL)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21144

___

### state

• `Readonly` **state**: [`ServiceWorkerState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkerstate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorker/state)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21146

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`ServiceWorkerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`ServiceWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworker), `ev`: [`ServiceWorkerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

[AbstractWorker](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker).[addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker#addeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21150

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

[AbstractWorker](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker).[addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker#addeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21151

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

### postMessage

▸ **postMessage**(`message`, `transfer`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorker/postMessage)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `any` |
| `transfer` | [`Transferable`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#transferable)[] |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21148

▸ **postMessage**(`message`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `any` |
| `options?` | [`StructuredSerializeOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StructuredSerializeOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21149

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`ServiceWorkerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`ServiceWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworker), `ev`: [`ServiceWorkerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorkerEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

[AbstractWorker](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker).[removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker#removeeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21152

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

[AbstractWorker](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker).[removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker#removeeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21153
