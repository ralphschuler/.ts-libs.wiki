# Interface: CSSUnitValue

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CSSUnitValue

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSUnitValue)

## Hierarchy

- [`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

  ↳ **`CSSUnitValue`**

## Table of contents

### Properties

- [unit](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#unit)
- [value](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#value)

### Methods

- [add](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#add)
- [div](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#div)
- [equals](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#equals)
- [max](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#max)
- [min](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#min)
- [mul](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#mul)
- [sub](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#sub)
- [to](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#to)
- [toString](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#tostring)
- [toSum](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#tosum)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSUnitValue#type)

## Properties

### unit

• `Readonly` **unit**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSUnitValue/unit)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5188

___

### value

• **value**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSUnitValue/value)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5190

## Methods

### add

▸ **add**(`...values`): [`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/add)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...values` | [`CSSNumberish`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumberish)[] |

#### Returns

[`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

#### Inherited from

CSSNumericValue.add

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3610

___

### div

▸ **div**(`...values`): [`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/div)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...values` | [`CSSNumberish`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumberish)[] |

#### Returns

[`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

#### Inherited from

CSSNumericValue.div

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3612

___

### equals

▸ **equals**(`...value`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/equals)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...value` | [`CSSNumberish`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumberish)[] |

#### Returns

`boolean`

#### Inherited from

CSSNumericValue.equals

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3614

___

### max

▸ **max**(`...values`): [`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/max)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...values` | [`CSSNumberish`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumberish)[] |

#### Returns

[`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

#### Inherited from

CSSNumericValue.max

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3616

___

### min

▸ **min**(`...values`): [`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/min)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...values` | [`CSSNumberish`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumberish)[] |

#### Returns

[`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

#### Inherited from

CSSNumericValue.min

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3618

___

### mul

▸ **mul**(`...values`): [`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/mul)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...values` | [`CSSNumberish`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumberish)[] |

#### Returns

[`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

#### Inherited from

CSSNumericValue.mul

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3620

___

### sub

▸ **sub**(`...values`): [`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/sub)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...values` | [`CSSNumberish`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumberish)[] |

#### Returns

[`CSSNumericValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericvalue)

#### Inherited from

CSSNumericValue.sub

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3622

___

### to

▸ **to**(`unit`): [`CSSUnitValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssunitvalue)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/to)

#### Parameters

| Name | Type |
| :------ | :------ |
| `unit` | `string` |

#### Returns

[`CSSUnitValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssunitvalue)

#### Inherited from

CSSNumericValue.to

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3624

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

#### Inherited from

CSSNumericValue.toString

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5099

___

### toSum

▸ **toSum**(`...units`): [`CSSMathSum`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssmathsum)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/toSum)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...units` | `string`[] |

#### Returns

[`CSSMathSum`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssmathsum)

#### Inherited from

CSSNumericValue.toSum

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3626

___

### type

▸ **type**(): [`CSSNumericType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSNumericType)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/type)

#### Returns

[`CSSNumericType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSNumericType)

#### Inherited from

CSSNumericValue.type

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3628
