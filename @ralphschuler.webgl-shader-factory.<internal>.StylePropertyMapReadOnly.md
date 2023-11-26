# Interface: StylePropertyMapReadOnly

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).StylePropertyMapReadOnly

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMapReadOnly)

## Table of contents

### Properties

- [size](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMapReadOnly#size)

### Methods

- [forEach](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMapReadOnly#foreach)
- [get](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMapReadOnly#get)
- [getAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMapReadOnly#getall)
- [has](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StylePropertyMapReadOnly#has)

## Properties

### size

• `Readonly` **size**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StylePropertyMapReadOnly/size)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21753

## Methods

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`value`: [`CSSStyleValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylevalue)[], `key`: `string`, `parent`: [`StylePropertyMapReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylepropertymapreadonly)) => `void` |
| `thisArg?` | `any` |

#### Returns

`void`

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

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21759
