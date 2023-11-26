# Interface: IDBKeyRange

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).IDBKeyRange

A key range can be a single value or a range with upper and lower bounds or endpoints. If the key range has both upper and lower bounds, then it is bounded; if it has no bounds, it is unbounded. A bounded key range can either be open (the endpoints are excluded) or closed (the endpoints are included). To retrieve all keys within a certain range, you can use the following code constructs:

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBKeyRange)

## Table of contents

### Properties

- [lower](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBKeyRange#lower)
- [lowerOpen](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBKeyRange#loweropen)
- [upper](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBKeyRange#upper)
- [upperOpen](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBKeyRange#upperopen)

### Methods

- [includes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.IDBKeyRange#includes)

## Properties

### lower

• `Readonly` **lower**: `any`

Returns lower bound, or undefined if none.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBKeyRange/lower)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13794

___

### lowerOpen

• `Readonly` **lowerOpen**: `boolean`

Returns true if the lower open flag is set, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBKeyRange/lowerOpen)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13800

___

### upper

• `Readonly` **upper**: `any`

Returns upper bound, or undefined if none.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBKeyRange/upper)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13806

___

### upperOpen

• `Readonly` **upperOpen**: `boolean`

Returns true if the upper open flag is set, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBKeyRange/upperOpen)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13812

## Methods

### includes

▸ **includes**(`key`): `boolean`

Returns true if key is included in the range, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/IDBKeyRange/includes)

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `any` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13818
