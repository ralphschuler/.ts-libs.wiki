# Interface: IDBCursor

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBCursor

This IndexedDB API interface represents a cursor for traversing or iterating over multiple records in a database.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor)

## Table of contents

### Properties

- [direction](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#direction)
- [key](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#key)
- [primaryKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#primarykey)
- [request](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#request)
- [source](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#source)

### Methods

- [advance](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#advance)
- [continue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#continue)
- [continuePrimaryKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#continueprimarykey)
- [delete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#delete)
- [update](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursor#update)

## Properties

### direction

• `Readonly` **direction**: [`IDBCursorDirection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursordirection)

Returns the direction ("next", "nextunique", "prev" or "prevunique") of the cursor.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/direction)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13502

___

### key

• `Readonly` **key**: [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)

Returns the key of the cursor. Throws a "InvalidStateError" DOMException if the cursor is advancing or is finished.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/key)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13508

___

### primaryKey

• `Readonly` **primaryKey**: [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)

Returns the effective key of the cursor. Throws a "InvalidStateError" DOMException if the cursor is advancing or is finished.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/primaryKey)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13514

___

### request

• `Readonly` **request**: [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/request)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13516

___

### source

• `Readonly` **source**: [`IDBObjectStore`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbobjectstore) \| [`IDBIndex`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbindex)

Returns the IDBObjectStore or IDBIndex the cursor was opened from.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/source)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13522

## Methods

### advance

▸ **advance**(`count`): `void`

Advances the cursor through the next count records in range.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/advance)

#### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13528

___

### continue

▸ **continue**(`key?`): `void`

Advances the cursor to the next record in range.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/continue)

#### Parameters

| Name | Type |
| :------ | :------ |
| `key?` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13534

___

### continuePrimaryKey

▸ **continuePrimaryKey**(`key`, `primaryKey`): `void`

Advances the cursor to the next record in range matching or after key and primaryKey. Throws an "InvalidAccessError" DOMException if the source is not an index.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/continuePrimaryKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) |
| `primaryKey` | [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13540

___

### delete

▸ **delete**(): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined`\>

Delete the record pointed at by the cursor with a new value.

If successful, request's result will be undefined.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/delete)

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`undefined`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13548

___

### update

▸ **update**(`value`): [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

Updated the record pointed at by the cursor with a new value.

Throws a "DataError" DOMException if the effective object store uses in-line keys and the key would have changed.

If successful, request's result will be the record's key.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/update)

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `any` |

#### Returns

[`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<[`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13558
