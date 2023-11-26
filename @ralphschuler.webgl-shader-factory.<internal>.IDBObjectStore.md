# Interface: IDBObjectStore

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBObjectStore

This example shows a variety of different uses of object stores, from updating the data structure with IDBObjectStore.createIndex inside an onupgradeneeded function, to adding a new item to our object store with IDBObjectStore.add. For a full working example, see our To-do Notifications app (view example live.)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore)

## Table of contents

### Properties

- [autoIncrement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#autoincrement)
- [indexNames](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#indexnames)
- [keyPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#keypath)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#name)
- [transaction](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#transaction)

### Methods

- [add](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#add)
- [clear](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#clear)
- [count](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#count)
- [createIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#createindex)
- [delete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#delete)
- [deleteIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#deleteindex)
- [get](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#get)
- [getAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#getall)
- [getAllKeys](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#getallkeys)
- [getKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#getkey)
- [index](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#index)
- [openCursor](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#opencursor)
- [openKeyCursor](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#openkeycursor)
- [put](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBObjectStore#put)

## Properties

### autoIncrement

• `Readonly` **autoIncrement**: `boolean`

Returns true if the store has a key generator, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/autoIncrement)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13861

___

### indexNames

• `Readonly` **indexNames**: [`DOMStringList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domstringlist)

Returns a list of the names of indexes in the store.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/indexNames)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13867

___

### keyPath

• `Readonly` **keyPath**: `string` \| `string`[]

Returns the key path of the store, or null if none.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/keyPath)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13873

___

### name

• **name**: `string`

Returns the name of the store.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/name)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13879

___

### transaction

• `Readonly` **transaction**: [`IDBTransaction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbtransaction)

Returns the associated transaction.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/transaction)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13885

## Methods

### add

▸ **add**(`value`, `key?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

Adds or updates a record in store with the given value and key.

If the store uses in-line keys and key is specified a "DataError" DOMException will be thrown.

If put() is used, any existing record with the key will be replaced. If add() is used, and if a record with the key already exists the request will fail, with request's error set to a "ConstraintError" DOMException.

If successful, request's result will be the record's key.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/add)

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `any` |
| `key?` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13897

___

### clear

▸ **clear**(): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined`\>

Deletes all records in store.

If successful, request's result will be undefined.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/clear)

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13905

___

### count

▸ **count**(`query?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`number`\>

Retrieves the number of records matching the given key or key range in query.

If successful, request's result will be the count.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/count)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`number`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13913

___

### createIndex

▸ **createIndex**(`name`, `keyPath`, `options?`): [`IDBIndex`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbindex)

Creates a new index in store with the given name, keyPath and options and returns a new IDBIndex. If the keyPath and options define constraints that cannot be satisfied with the data already in store the upgrade transaction will abort with a "ConstraintError" DOMException.

Throws an "InvalidStateError" DOMException if not called within an upgrade transaction.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/createIndex)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `keyPath` | `string` \| `string`[] |
| `options?` | [`IDBIndexParameters`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndexParameters) |

#### Returns

[`IDBIndex`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbindex)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13921

___

### delete

▸ **delete**(`query`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined`\>

Deletes records in store with the given key or in the given key range in query.

If successful, request's result will be undefined.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/delete)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13929

___

### deleteIndex

▸ **deleteIndex**(`name`): `void`

Deletes the index in store with the given name.

Throws an "InvalidStateError" DOMException if not called within an upgrade transaction.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/deleteIndex)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13937

___

### get

▸ **get**(`query`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`\>

Retrieves the value of the first record matching the given key or key range in query.

If successful, request's result will be the value, or undefined if there was no matching record.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/get)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13945

___

### getAll

▸ **getAll**(`query?`, `count?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`[]\>

Retrieves the values of the records matching the given key or key range in query (up to count if given).

If successful, request's result will be an Array of the values.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/getAll)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | ``null`` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |
| `count?` | `number` |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13953

___

### getAllKeys

▸ **getAllKeys**(`query?`, `count?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)[]\>

Retrieves the keys of records matching the given key or key range in query (up to count if given).

If successful, request's result will be an Array of the keys.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/getAllKeys)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | ``null`` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |
| `count?` | `number` |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13961

___

### getKey

▸ **getKey**(`query`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

Retrieves the key of the first record matching the given key or key range in query.

If successful, request's result will be the key, or undefined if there was no matching record.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/getKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13969

___

### index

▸ **index**(`name`): [`IDBIndex`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbindex)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/index)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

[`IDBIndex`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbindex)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13971

___

### openCursor

▸ **openCursor**(`query?`, `direction?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<``null`` \| [`IDBCursorWithValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursorwithvalue)\>

Opens a cursor over the records matching query, ordered by direction. If query is null, all records in store are matched.

If successful, request's result will be an IDBCursorWithValue pointing at the first matching record, or null if there were no matching records.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/openCursor)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | ``null`` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |
| `direction?` | [`IDBCursorDirection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursordirection) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<``null`` \| [`IDBCursorWithValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursorwithvalue)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13979

___

### openKeyCursor

▸ **openKeyCursor**(`query?`, `direction?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<``null`` \| [`IDBCursor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursor)\>

Opens a cursor with key only flag set over the records matching query, ordered by direction. If query is null, all records in store are matched.

If successful, request's result will be an IDBCursor pointing at the first matching record, or null if there were no matching records.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/openKeyCursor)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | ``null`` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |
| `direction?` | [`IDBCursorDirection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursordirection) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<``null`` \| [`IDBCursor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursor)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13987

___

### put

▸ **put**(`value`, `key?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

Adds or updates a record in store with the given value and key.

If the store uses in-line keys and key is specified a "DataError" DOMException will be thrown.

If put() is used, any existing record with the key will be replaced. If add() is used, and if a record with the key already exists the request will fail, with request's error set to a "ConstraintError" DOMException.

If successful, request's result will be the record's key.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBObjectStore/put)

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `any` |
| `key?` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13999
