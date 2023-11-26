# Interface: IDBTransaction

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBTransaction

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction)

## Hierarchy

- `EventTarget`

  ↳ **`IDBTransaction`**

## Table of contents

### Properties

- [db](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#db)
- [durability](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#durability)
- [error](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#error)
- [mode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#mode)
- [objectStoreNames](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#objectstorenames)
- [onabort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#onabort)
- [oncomplete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#oncomplete)
- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#onerror)

### Methods

- [abort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#abort)
- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#addeventlistener)
- [commit](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#commit)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#dispatchevent)
- [objectStore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#objectstore)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransaction#removeeventlistener)

## Properties

### db

• `Readonly` **db**: [`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase)

Returns the transaction's connection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/db)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14102

___

### durability

• `Readonly` **durability**: [`IDBTransactionDurability`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransactiondurability)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/durability)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14104

___

### error

• `Readonly` **error**: ``null`` \| [`DOMException`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domexception)

If the transaction was aborted, returns the error (a DOMException) providing the reason.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/error)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14110

___

### mode

• `Readonly` **mode**: [`IDBTransactionMode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransactionmode)

Returns the mode the transaction was created with ("readonly" or "readwrite"), or "versionchange" for an upgrade transaction.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/mode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14116

___

### objectStoreNames

• `Readonly` **objectStoreNames**: [`DOMStringList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domstringlist)

Returns a list of the names of object stores in the transaction's scope. For an upgrade transaction this is all object stores in the database.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/objectStoreNames)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14122

___

### onabort

• **onabort**: ``null`` \| (`this`: [`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/abort_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14124

___

### oncomplete

• **oncomplete**: ``null`` \| (`this`: [`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/complete_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14126

___

### onerror

• **onerror**: ``null`` \| (`this`: [`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/error_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14128

## Methods

### abort

▸ **abort**(): `void`

Aborts the transaction. All pending requests will fail with a "AbortError" DOMException and all changes made to the database will be reverted.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/abort)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14134

___

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`IDBTransactionEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransactionEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction), `ev`: [`IDBTransactionEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransactionEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14143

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

node_modules/typescript/lib/lib.dom.d.ts:14144

___

### commit

▸ **commit**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/commit)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14136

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

### objectStore

▸ **objectStore**(`name`): [`IDBObjectStore`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbobjectstore)

Returns an IDBObjectStore in the transaction's scope.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBTransaction/objectStore)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

[`IDBObjectStore`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbobjectstore)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14142

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`IDBTransactionEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransactionEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction), `ev`: [`IDBTransactionEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransactionEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14145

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

node_modules/typescript/lib/lib.dom.d.ts:14146
