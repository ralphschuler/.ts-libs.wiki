# Interface: IDBOpenDBRequest

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBOpenDBRequest

Also inherits methods from its parents IDBRequest and EventTarget.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBOpenDBRequest)

## Hierarchy

- [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase)\>

  ↳ **`IDBOpenDBRequest`**

## Table of contents

### Properties

- [error](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#error)
- [onblocked](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#onblocked)
- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#onerror)
- [onsuccess](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#onsuccess)
- [onupgradeneeded](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#onupgradeneeded)
- [readyState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#readystate)
- [result](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#result)
- [source](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#source)
- [transaction](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#transaction)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequest#removeeventlistener)

## Properties

### error

• `Readonly` **error**: ``null`` \| [`DOMException`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domexception)

When a request is completed, returns the error (a DOMException), or null if the request succeeded. Throws a "InvalidStateError" DOMException if the request is still pending.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/error)

#### Inherited from

IDBRequest.error

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14049

___

### onblocked

• **onblocked**: ``null`` \| (`this`: [`IDBOpenDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbopendbrequest), `ev`: [`IDBVersionChangeEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbversionchangeevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBOpenDBRequest/blocked_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14019

___

### onerror

• **onerror**: ``null`` \| (`this`: [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase)\>, `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/error_event)

#### Inherited from

IDBRequest.onerror

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14051

___

### onsuccess

• **onsuccess**: ``null`` \| (`this`: [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase)\>, `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/success_event)

#### Inherited from

IDBRequest.onsuccess

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14053

___

### onupgradeneeded

• **onupgradeneeded**: ``null`` \| (`this`: [`IDBOpenDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbopendbrequest), `ev`: [`IDBVersionChangeEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbversionchangeevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBOpenDBRequest/upgradeneeded_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14021

___

### readyState

• `Readonly` **readyState**: [`IDBRequestReadyState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequestreadystate)

Returns "pending" until a request is complete, then returns "done".

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/readyState)

#### Inherited from

IDBRequest.readyState

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14059

___

### result

• `Readonly` **result**: [`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase)

When a request is completed, returns the result, or undefined if the request failed. Throws a "InvalidStateError" DOMException if the request is still pending.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/result)

#### Inherited from

IDBRequest.result

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14065

___

### source

• `Readonly` **source**: [`IDBCursor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursor) \| [`IDBObjectStore`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbobjectstore) \| [`IDBIndex`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbindex)

Returns the IDBObjectStore, IDBIndex, or IDBCursor the request was made against, or null if is was an open request.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/source)

#### Inherited from

IDBRequest.source

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14071

___

### transaction

• `Readonly` **transaction**: ``null`` \| [`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction)

Returns the IDBTransaction the request was made within. If this as an open request, then it returns an upgrade transaction while it is running, or null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/transaction)

#### Inherited from

IDBRequest.transaction

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14077

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`IDBOpenDBRequestEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequestEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`IDBOpenDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbopendbrequest), `ev`: [`IDBOpenDBRequestEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequestEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

IDBRequest.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14022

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

IDBRequest.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14023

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

IDBRequest.dispatchEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8217

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`IDBOpenDBRequestEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequestEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`IDBOpenDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbopendbrequest), `ev`: [`IDBOpenDBRequestEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBOpenDBRequestEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

IDBRequest.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14024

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

IDBRequest.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14025
