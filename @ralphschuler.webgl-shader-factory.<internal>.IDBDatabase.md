# Interface: IDBDatabase

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBDatabase

This IndexedDB API interface provides a connection to a database; you can use an IDBDatabase object to open a transaction on your database then create, manipulate, and delete objects (data) in that database. The interface provides the only way to get and manage versions of the database.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase)

## Hierarchy

- `EventTarget`

  ↳ **`IDBDatabase`**

## Table of contents

### Properties

- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#name)
- [objectStoreNames](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#objectstorenames)
- [onabort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#onabort)
- [onclose](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#onclose)
- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#onerror)
- [onversionchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#onversionchange)
- [version](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#version)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#addeventlistener)
- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#close)
- [createObjectStore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#createobjectstore)
- [deleteObjectStore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#deleteobjectstore)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#removeeventlistener)
- [transaction](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabase#transaction)

## Properties

### name

• `Readonly` **name**: `string`

Returns the name of the database.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase/name)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13603

___

### objectStoreNames

• `Readonly` **objectStoreNames**: [`DOMStringList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domstringlist)

Returns a list of the names of object stores in the database.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase/objectStoreNames)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13609

___

### onabort

• **onabort**: ``null`` \| (`this`: [`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase), `ev`: `Event`) => `any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13610

___

### onclose

• **onclose**: ``null`` \| (`this`: [`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase/close_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13612

___

### onerror

• **onerror**: ``null`` \| (`this`: [`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase), `ev`: `Event`) => `any`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13613

___

### onversionchange

• **onversionchange**: ``null`` \| (`this`: [`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase), `ev`: [`IDBVersionChangeEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbversionchangeevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase/versionchange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13615

___

### version

• `Readonly` **version**: `number`

Returns the version of the database.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase/version)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13621

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`IDBDatabaseEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabaseEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase), `ev`: [`IDBDatabaseEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabaseEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13650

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

node_modules/typescript/lib/lib.dom.d.ts:13651

___

### close

▸ **close**(): `void`

Closes the connection once all running transactions have finished.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase/close)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13627

___

### createObjectStore

▸ **createObjectStore**(`name`, `options?`): [`IDBObjectStore`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbobjectstore)

Creates a new object store with the given name and options and returns a new IDBObjectStore.

Throws a "InvalidStateError" DOMException if not called within an upgrade transaction.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase/createObjectStore)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `options?` | [`IDBObjectStoreParameters`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStoreParameters) |

#### Returns

[`IDBObjectStore`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbobjectstore)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13635

___

### deleteObjectStore

▸ **deleteObjectStore**(`name`): `void`

Deletes the object store with the given name.

Throws a "InvalidStateError" DOMException if not called within an upgrade transaction.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase/deleteObjectStore)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13643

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
| `K` | extends keyof [`IDBDatabaseEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabaseEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`IDBDatabase`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbdatabase), `ev`: [`IDBDatabaseEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabaseEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13652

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

node_modules/typescript/lib/lib.dom.d.ts:13653

___

### transaction

▸ **transaction**(`storeNames`, `mode?`, `options?`): [`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction)

Returns a new transaction with the given mode ("readonly" or "readwrite") and scope which can be a single object store name or an array of names.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBDatabase/transaction)

#### Parameters

| Name | Type |
| :------ | :------ |
| `storeNames` | `string` \| `string`[] |
| `mode?` | [`IDBTransactionMode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransactionmode) |
| `options?` | [`IDBTransactionOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBTransactionOptions) |

#### Returns

[`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13649
