# Interface: SVGLength

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SVGLength

Correspond to the <length> basic data type.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SVGLength)

## Table of contents

### Properties

- [SVG\_LENGTHTYPE\_CM](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_cm)
- [SVG\_LENGTHTYPE\_EMS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_ems)
- [SVG\_LENGTHTYPE\_EXS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_exs)
- [SVG\_LENGTHTYPE\_IN](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_in)
- [SVG\_LENGTHTYPE\_MM](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_mm)
- [SVG\_LENGTHTYPE\_NUMBER](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_number)
- [SVG\_LENGTHTYPE\_PC](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_pc)
- [SVG\_LENGTHTYPE\_PERCENTAGE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_percentage)
- [SVG\_LENGTHTYPE\_PT](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_pt)
- [SVG\_LENGTHTYPE\_PX](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_px)
- [SVG\_LENGTHTYPE\_UNKNOWN](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#svg_lengthtype_unknown)
- [unitType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#unittype)
- [value](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#value)
- [valueAsString](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#valueasstring)
- [valueInSpecifiedUnits](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#valueinspecifiedunits)

### Methods

- [convertToSpecifiedUnits](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#converttospecifiedunits)
- [newValueSpecifiedUnits](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGLength#newvaluespecifiedunits)

## Properties

### SVG\_LENGTHTYPE\_CM

• `Readonly` **SVG\_LENGTHTYPE\_CM**: ``6``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20076

___

### SVG\_LENGTHTYPE\_EMS

• `Readonly` **SVG\_LENGTHTYPE\_EMS**: ``3``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20073

___

### SVG\_LENGTHTYPE\_EXS

• `Readonly` **SVG\_LENGTHTYPE\_EXS**: ``4``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20074

___

### SVG\_LENGTHTYPE\_IN

• `Readonly` **SVG\_LENGTHTYPE\_IN**: ``8``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20078

___

### SVG\_LENGTHTYPE\_MM

• `Readonly` **SVG\_LENGTHTYPE\_MM**: ``7``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20077

___

### SVG\_LENGTHTYPE\_NUMBER

• `Readonly` **SVG\_LENGTHTYPE\_NUMBER**: ``1``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20071

___

### SVG\_LENGTHTYPE\_PC

• `Readonly` **SVG\_LENGTHTYPE\_PC**: ``10``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20080

___

### SVG\_LENGTHTYPE\_PERCENTAGE

• `Readonly` **SVG\_LENGTHTYPE\_PERCENTAGE**: ``2``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20072

___

### SVG\_LENGTHTYPE\_PT

• `Readonly` **SVG\_LENGTHTYPE\_PT**: ``9``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20079

___

### SVG\_LENGTHTYPE\_PX

• `Readonly` **SVG\_LENGTHTYPE\_PX**: ``5``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20075

___

### SVG\_LENGTHTYPE\_UNKNOWN

• `Readonly` **SVG\_LENGTHTYPE\_UNKNOWN**: ``0``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20070

___

### unitType

• `Readonly` **unitType**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20064

___

### value

• **value**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20065

___

### valueAsString

• **valueAsString**: `string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20066

___

### valueInSpecifiedUnits

• **valueInSpecifiedUnits**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20067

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

node_modules/typescript/lib/lib.dom.d.ts:20068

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

node_modules/typescript/lib/lib.dom.d.ts:20069
