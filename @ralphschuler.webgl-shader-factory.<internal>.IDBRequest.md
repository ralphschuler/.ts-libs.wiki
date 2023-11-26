# Interface: IDBRequest\<T\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBRequest

The request object does not initially contain any information about the result of the operation, but once information becomes available, an event is fired on the request, and the information becomes available through the properties of the IDBRequest instance.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest)

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

## Hierarchy

- `EventTarget`

  ↳ **`IDBRequest`**

## Table of contents

### Properties

- [error](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#error)
- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#onerror)
- [onsuccess](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#onsuccess)
- [readyState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#readystate)
- [result](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#result)
- [source](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#source)
- [transaction](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#transaction)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequest#removeeventlistener)

## Properties

### error

• `Readonly` **error**: ``null`` \| [`DOMException`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domexception)

When a request is completed, returns the error (a DOMException), or null if the request succeeded. Throws a "InvalidStateError" DOMException if the request is still pending.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/error)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14049

___

### onerror

• **onerror**: ``null`` \| (`this`: [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`T`\>, `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/error_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14051

___

### onsuccess

• **onsuccess**: ``null`` \| (`this`: [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`T`\>, `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/success_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14053

___

### readyState

• `Readonly` **readyState**: [`IDBRequestReadyState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequestreadystate)

Returns "pending" until a request is complete, then returns "done".

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/readyState)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14059

___

### result

• `Readonly` **result**: `T`

When a request is completed, returns the result, or undefined if the request failed. Throws a "InvalidStateError" DOMException if the request is still pending.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/result)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14065

___

### source

• `Readonly` **source**: [`IDBCursor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursor) \| [`IDBObjectStore`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbobjectstore) \| [`IDBIndex`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbindex)

Returns the IDBObjectStore, IDBIndex, or IDBCursor the request was made against, or null if is was an open request.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/source)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14071

___

### transaction

• `Readonly` **transaction**: ``null`` \| [`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction)

Returns the IDBTransaction the request was made within. If this as an open request, then it returns an upgrade transaction while it is running, or null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBRequest/transaction)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14077

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`IDBRequestEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequestEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`T`\>, `ev`: [`IDBRequestEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequestEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14078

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

node_modules/typescript/lib/lib.dom.d.ts:14079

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
| `K` | extends keyof [`IDBRequestEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequestEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`T`\>, `ev`: [`IDBRequestEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBRequestEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14080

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

node_modules/typescript/lib/lib.dom.d.ts:14081
