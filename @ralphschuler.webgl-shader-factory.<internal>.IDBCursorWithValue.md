# Interface: IDBCursorWithValue

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBCursorWithValue

This IndexedDB API interface represents a cursor for traversing or iterating over multiple records in a database. It is the same as the IDBCursor, except that it includes the value property.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursorWithValue)

## Hierarchy

- [`IDBCursor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursor)

  ↳ **`IDBCursorWithValue`**

## Table of contents

### Properties

- [direction](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#direction)
- [key](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#key)
- [primaryKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#primarykey)
- [request](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#request)
- [source](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#source)
- [value](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#value)

### Methods

- [advance](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#advance)
- [continue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#continue)
- [continuePrimaryKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#continueprimarykey)
- [delete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#delete)
- [update](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBCursorWithValue#update)

## Properties

### direction

• `Readonly` **direction**: [`IDBCursorDirection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbcursordirection)

Returns the direction ("next", "nextunique", "prev" or "prevunique") of the cursor.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/direction)

#### Inherited from

IDBCursor.direction

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13502

___

### key

• `Readonly` **key**: [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)

Returns the key of the cursor. Throws a "InvalidStateError" DOMException if the cursor is advancing or is finished.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/key)

#### Inherited from

IDBCursor.key

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13508

___

### primaryKey

• `Readonly` **primaryKey**: [`IDBValidKey`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbvalidkey)

Returns the effective key of the cursor. Throws a "InvalidStateError" DOMException if the cursor is advancing or is finished.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/primaryKey)

#### Inherited from

IDBCursor.primaryKey

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13514

___

### request

• `Readonly` **request**: [`IDBRequest`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbrequest)\<`any`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/request)

#### Inherited from

IDBCursor.request

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13516

___

### source

• `Readonly` **source**: [`IDBObjectStore`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbobjectstore) \| [`IDBIndex`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbindex)

Returns the IDBObjectStore or IDBIndex the cursor was opened from.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursor/source)

#### Inherited from

IDBCursor.source

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13522

___

### value

• `Readonly` **value**: `any`

Returns the cursor's current value.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBCursorWithValue/value)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13577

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

#### Inherited from

IDBCursor.advance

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

#### Inherited from

IDBCursor.continue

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

#### Inherited from

IDBCursor.continuePrimaryKey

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

#### Inherited from

IDBCursor.delete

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

#### Inherited from

IDBCursor.update

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13558
