# Interface: IDBIndex

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBIndex

IDBIndex interface of the IndexedDB API provides asynchronous access to an index in a database. An index is a kind of object store for looking up records in another object store, called the referenced object store. You use this interface to retrieve data.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex)

## Table of contents

### Properties

- [keyPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#keypath)
- [multiEntry](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#multientry)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#name)
- [objectStore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#objectstore)
- [unique](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#unique)

### Methods

- [count](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#count)
- [get](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#get)
- [getAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#getall)
- [getAllKeys](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#getallkeys)
- [getKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#getkey)
- [openCursor](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#opencursor)
- [openKeyCursor](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBIndex#openkeycursor)

## Properties

### keyPath

• `Readonly` **keyPath**: `string` \| `string`[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/keyPath)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13703

___

### multiEntry

• `Readonly` **multiEntry**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/multiEntry)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13705

___

### name

• **name**: `string`

Returns the name of the index.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/name)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13711

___

### objectStore

• `Readonly` **objectStore**: [`IDBObjectStore`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbobjectstore)

Returns the IDBObjectStore the index belongs to.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/objectStore)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13717

___

### unique

• `Readonly` **unique**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/unique)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13719

## Methods

### count

▸ **count**(`query?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`number`\>

Retrieves the number of records matching the given key or key range in query.

If successful, request's result will be the count.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/count)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`number`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13727

___

### get

▸ **get**(`query`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`\>

Retrieves the value of the first record matching the given key or key range in query.

If successful, request's result will be the value, or undefined if there was no matching record.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/get)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13735

___

### getAll

▸ **getAll**(`query?`, `count?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`[]\>

Retrieves the values of the records matching the given key or key range in query (up to count if given).

If successful, request's result will be an Array of the values.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/getAll)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | ``null`` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |
| `count?` | `number` |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13743

___

### getAllKeys

▸ **getAllKeys**(`query?`, `count?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)[]\>

Retrieves the keys of records matching the given key or key range in query (up to count if given).

If successful, request's result will be an Array of the keys.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/getAllKeys)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | ``null`` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |
| `count?` | `number` |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13751

___

### getKey

▸ **getKey**(`query`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

Retrieves the key of the first record matching the given key or key range in query.

If successful, request's result will be the key, or undefined if there was no matching record.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/getKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13759

___

### openCursor

▸ **openCursor**(`query?`, `direction?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<``null`` \| [`IDBCursorWithValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursorwithvalue)\>

Opens a cursor over the records matching query, ordered by direction. If query is null, all records in index are matched.

If successful, request's result will be an IDBCursorWithValue, or null if there were no matching records.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/openCursor)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | ``null`` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |
| `direction?` | [`IDBCursorDirection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursordirection) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<``null`` \| [`IDBCursorWithValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursorwithvalue)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13767

___

### openKeyCursor

▸ **openKeyCursor**(`query?`, `direction?`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<``null`` \| [`IDBCursor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursor)\>

Opens a cursor with key only flag set over the records matching query, ordered by direction. If query is null, all records in index are matched.

If successful, request's result will be an IDBCursor, or null if there were no matching records.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBIndex/openKeyCursor)

#### Parameters

| Name | Type |
| :------ | :------ |
| `query?` | ``null`` \| [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) \| [`IDBKeyRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbkeyrange) |
| `direction?` | [`IDBCursorDirection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursordirection) |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<``null`` \| [`IDBCursor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursor)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13775
