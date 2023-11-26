# Interface: StylePropertyMap

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).StylePropertyMap

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMap)

## Hierarchy

- [`StylePropertyMapReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylepropertymapreadonly)

  ↳ **`StylePropertyMap`**

## Table of contents

### Properties

- [size](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMap#size)

### Methods

- [append](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMap#append)
- [clear](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMap#clear)
- [delete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMap#delete)
- [forEach](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMap#foreach)
- [get](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMap#get)
- [getAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMap#getall)
- [has](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMap#has)
- [set](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMap#set)

## Properties

### size

• `Readonly` **size**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMapReadOnly/size)

#### Inherited from

StylePropertyMapReadOnly.size

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21753

## Methods

### append

▸ **append**(`property`, `...values`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMap/append)

#### Parameters

| Name | Type |
| :------ | :------ |
| `property` | `string` |
| `...values` | (`string` \| [`CSSStyleValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylevalue))[] |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21736

___

### clear

▸ **clear**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMap/clear)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21738

___

### delete

▸ **delete**(`property`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMap/delete)

#### Parameters

| Name | Type |
| :------ | :------ |
| `property` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21740

___

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`value`: [`CSSStyleValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylevalue)[], `key`: `string`, `parent`: [`StylePropertyMapReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylepropertymapreadonly)) => `void` |
| `thisArg?` | `any` |

#### Returns

`void`

#### Inherited from

StylePropertyMapReadOnly.forEach

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21760

___

### get

▸ **get**(`property`): `undefined` \| [`CSSStyleValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylevalue)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMapReadOnly/get)

#### Parameters

| Name | Type |
| :------ | :------ |
| `property` | `string` |

#### Returns

`undefined` \| [`CSSStyleValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylevalue)

#### Inherited from

StylePropertyMapReadOnly.get

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21755

___

### getAll

▸ **getAll**(`property`): [`CSSStyleValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylevalue)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMapReadOnly/getAll)

#### Parameters

| Name | Type |
| :------ | :------ |
| `property` | `string` |

#### Returns

[`CSSStyleValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylevalue)[]

#### Inherited from

StylePropertyMapReadOnly.getAll

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21757

___

### has

▸ **has**(`property`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMapReadOnly/has)

#### Parameters

| Name | Type |
| :------ | :------ |
| `property` | `string` |

#### Returns

`boolean`

#### Inherited from

StylePropertyMapReadOnly.has

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21759

___

### set

▸ **set**(`property`, `...values`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMap/set)

#### Parameters

| Name | Type |
| :------ | :------ |
| `property` | `string` |
| `...values` | (`string` \| [`CSSStyleValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylevalue))[] |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21742
