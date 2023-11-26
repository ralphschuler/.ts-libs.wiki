# Interface: CSSMathSum

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CSSMathSum

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSMathSum)

## Hierarchy

- [`CSSMathValue`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssmathvalue)

  ↳ **`CSSMathSum`**

## Table of contents

### Properties

- [operator](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#operator)
- [values](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#values)

### Methods

- [add](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#add)
- [div](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#div)
- [equals](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#equals)
- [max](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#max)
- [min](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#min)
- [mul](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#mul)
- [sub](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#sub)
- [to](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#to)
- [toString](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#tostring)
- [toSum](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#tosum)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSMathSum#type)

## Properties

### operator

• `Readonly` **operator**: [`CSSMathOperator`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssmathoperator)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSMathValue/operator)

#### Inherited from

CSSMathValue.operator

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3543

___

### values

• `Readonly` **values**: [`CSSNumericArray`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssnumericarray)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSMathSum/values)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3532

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

CSSMathValue.add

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

CSSMathValue.div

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

CSSMathValue.equals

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

CSSMathValue.max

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

CSSMathValue.min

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

CSSMathValue.mul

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

CSSMathValue.sub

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

CSSMathValue.to

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3624

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

#### Inherited from

CSSMathValue.toString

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

CSSMathValue.toSum

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3626

___

### type

▸ **type**(): [`CSSNumericType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSNumericType)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSNumericValue/type)

#### Returns

[`CSSNumericType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSNumericType)

#### Inherited from

CSSMathValue.type

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:3628
