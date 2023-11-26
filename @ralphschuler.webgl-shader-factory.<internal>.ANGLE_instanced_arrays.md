# Interface: ANGLE\_instanced\_arrays

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).ANGLE_instanced_arrays

The ANGLE_instanced_arrays extension is part of the WebGL API and allows to draw the same object, or groups of similar objects multiple times, if they share the same vertex data, primitive count and type.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ANGLE_instanced_arrays)

## Table of contents

### Properties

- [VERTEX\_ATTRIB\_ARRAY\_DIVISOR\_ANGLE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ANGLE_instanced_arrays#vertex_attrib_array_divisor_angle)

### Methods

- [drawArraysInstancedANGLE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ANGLE_instanced_arrays#drawarraysinstancedangle)
- [drawElementsInstancedANGLE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ANGLE_instanced_arrays#drawelementsinstancedangle)
- [vertexAttribDivisorANGLE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ANGLE_instanced_arrays#vertexattribdivisorangle)

## Properties

### VERTEX\_ATTRIB\_ARRAY\_DIVISOR\_ANGLE

• `Readonly` **VERTEX\_ATTRIB\_ARRAY\_DIVISOR\_ANGLE**: ``35070``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2204

## Methods

### drawArraysInstancedANGLE

▸ **drawArraysInstancedANGLE**(`mode`, `first`, `count`, `primcount`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ANGLE_instanced_arrays/drawArraysInstancedANGLE)

#### Parameters

| Name | Type |
| :------ | :------ |
| `mode` | `number` |
| `first` | `number` |
| `count` | `number` |
| `primcount` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2199

___

### drawElementsInstancedANGLE

▸ **drawElementsInstancedANGLE**(`mode`, `count`, `type`, `offset`, `primcount`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ANGLE_instanced_arrays/drawElementsInstancedANGLE)

#### Parameters

| Name | Type |
| :------ | :------ |
| `mode` | `number` |
| `count` | `number` |
| `type` | `number` |
| `offset` | `number` |
| `primcount` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2201

___

### vertexAttribDivisorANGLE

▸ **vertexAttribDivisorANGLE**(`index`, `divisor`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/ANGLE_instanced_arrays/vertexAttribDivisorANGLE)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `divisor` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2203
