# Interface: AbstractWorker

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).AbstractWorker

## Hierarchy

- **`AbstractWorker`**

  ↳ [`ServiceWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ServiceWorker)

## Table of contents

### Properties

- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker#onerror)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker#addeventlistener)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker#removeeventlistener)

## Properties

### onerror

• **onerror**: ``null`` \| (`this`: [`AbstractWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker), `ev`: [`ErrorEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#errorevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ServiceWorker/error_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2391

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"error"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`AbstractWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker), `ev`: [`AbstractWorkerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorkerEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2392

▸ **addEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2393

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"error"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`AbstractWorker`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorker), `ev`: [`AbstractWorkerEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AbstractWorkerEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2394

▸ **removeEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2395
