# Interface: IDBFactory

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBFactory

In the following code snippet, we make a request to open a database, and include handlers for the success and error cases. For a full working example, see our To-do Notifications app (view example live.)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBFactory)

## Table of contents

### Methods

- [cmp](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBFactory#cmp)
- [databases](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBFactory#databases)
- [deleteDatabase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBFactory#deletedatabase)
- [open](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBFactory#open)

## Methods

### cmp

▸ **cmp**(`first`, `second`): `number`

Compares two values as keys. Returns -1 if key1 precedes key2, 1 if key2 precedes key1, and 0 if the keys are equal.

Throws a "DataError" DOMException if either input is not a valid key.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBFactory/cmp)

#### Parameters

| Name | Type |
| :------ | :------ |
| `first` | `any` |
| `second` | `any` |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13674

___

### databases

▸ **databases**(): `Promise`\<[`IDBDatabaseInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabaseInfo)[]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBFactory/databases)

#### Returns

`Promise`\<[`IDBDatabaseInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBDatabaseInfo)[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13676

___

### deleteDatabase

▸ **deleteDatabase**(`name`): [`IDBOpenDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbopendbrequest)

Attempts to delete the named database. If the database already exists and there are open connections that don't close in response to a versionchange event, the request will be blocked until all they close. If the request is successful request's result will be null.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBFactory/deleteDatabase)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

[`IDBOpenDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbopendbrequest)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13682

___

### open

▸ **open**(`name`, `version?`): [`IDBOpenDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbopendbrequest)

Attempts to open a connection to the named database with the current version, or 1 if it does not already exist. If the request is successful request's result will be the connection.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBFactory/open)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `version?` | `number` |

#### Returns

[`IDBOpenDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbopendbrequest)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13688
