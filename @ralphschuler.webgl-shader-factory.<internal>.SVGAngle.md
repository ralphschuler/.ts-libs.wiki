# Interface: SVGAngle

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SVGAngle

Used to represent a value that can be an <angle> or <number> value. An SVGAngle reflected through the animVal attribute is always read only.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SVGAngle)

## Table of contents

### Properties

- [SVG\_ANGLETYPE\_DEG](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#svg_angletype_deg)
- [SVG\_ANGLETYPE\_GRAD](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#svg_angletype_grad)
- [SVG\_ANGLETYPE\_RAD](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#svg_angletype_rad)
- [SVG\_ANGLETYPE\_UNKNOWN](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#svg_angletype_unknown)
- [SVG\_ANGLETYPE\_UNSPECIFIED](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#svg_angletype_unspecified)
- [unitType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#unittype)
- [value](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#value)
- [valueAsString](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#valueasstring)
- [valueInSpecifiedUnits](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#valueinspecifiedunits)

### Methods

- [convertToSpecifiedUnits](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#converttospecifiedunits)
- [newValueSpecifiedUnits](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGAngle#newvaluespecifiedunits)

## Properties

### SVG\_ANGLETYPE\_DEG

• `Readonly` **SVG\_ANGLETYPE\_DEG**: ``2``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18861

___

### SVG\_ANGLETYPE\_GRAD

• `Readonly` **SVG\_ANGLETYPE\_GRAD**: ``4``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18863

___

### SVG\_ANGLETYPE\_RAD

• `Readonly` **SVG\_ANGLETYPE\_RAD**: ``3``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18862

___

### SVG\_ANGLETYPE\_UNKNOWN

• `Readonly` **SVG\_ANGLETYPE\_UNKNOWN**: ``0``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18859

___

### SVG\_ANGLETYPE\_UNSPECIFIED

• `Readonly` **SVG\_ANGLETYPE\_UNSPECIFIED**: ``1``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18860

___

### unitType

• `Readonly` **unitType**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18853

___

### value

• **value**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18854

___

### valueAsString

• **valueAsString**: `string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18855

___

### valueInSpecifiedUnits

• **valueInSpecifiedUnits**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18856

## Methods

### convertToSpecifiedUnits

▸ **convertToSpecifiedUnits**(`unitType`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `unitType` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18857

___

### newValueSpecifiedUnits

▸ **newValueSpecifiedUnits**(`unitType`, `valueInSpecifiedUnits`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `unitType` | `number` |
| `valueInSpecifiedUnits` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:18858
