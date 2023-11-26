# Interface: WebGLRenderingContextOverloads

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).WebGLRenderingContextOverloads

## Hierarchy

- **`WebGLRenderingContextOverloads`**

  ↳ [`WebGLRenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContext)

## Table of contents

### Methods

- [bufferData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#bufferdata)
- [bufferSubData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#buffersubdata)
- [compressedTexImage2D](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#compressedteximage2d)
- [compressedTexSubImage2D](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#compressedtexsubimage2d)
- [readPixels](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#readpixels)
- [texImage2D](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#teximage2d)
- [texSubImage2D](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#texsubimage2d)
- [uniform1fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniform1fv)
- [uniform1iv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniform1iv)
- [uniform2fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniform2fv)
- [uniform2iv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniform2iv)
- [uniform3fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniform3fv)
- [uniform3iv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniform3iv)
- [uniform4fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniform4fv)
- [uniform4iv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniform4iv)
- [uniformMatrix2fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniformmatrix2fv)
- [uniformMatrix3fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniformmatrix3fv)
- [uniformMatrix4fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGLRenderingContextOverloads#uniformmatrix4fv)

## Methods

### bufferData

▸ **bufferData**(`target`, `size`, `usage`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/bufferData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `size` | `number` |
| `usage` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25212

▸ **bufferData**(`target`, `data`, `usage`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `data` | ``null`` \| [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |
| `usage` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25213

___

### bufferSubData

▸ **bufferSubData**(`target`, `offset`, `data`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/bufferSubData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `offset` | `number` |
| `data` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25215

___

### compressedTexImage2D

▸ **compressedTexImage2D**(`target`, `level`, `internalformat`, `width`, `height`, `border`, `data`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/compressedTexImage2D)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `level` | `number` |
| `internalformat` | `number` |
| `width` | `number` |
| `height` | `number` |
| `border` | `number` |
| `data` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25217

___

### compressedTexSubImage2D

▸ **compressedTexSubImage2D**(`target`, `level`, `xoffset`, `yoffset`, `width`, `height`, `format`, `data`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/compressedTexSubImage2D)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `level` | `number` |
| `xoffset` | `number` |
| `yoffset` | `number` |
| `width` | `number` |
| `height` | `number` |
| `format` | `number` |
| `data` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25219

___

### readPixels

▸ **readPixels**(`x`, `y`, `width`, `height`, `format`, `type`, `pixels`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/readPixels)

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |
| `width` | `number` |
| `height` | `number` |
| `format` | `number` |
| `type` | `number` |
| `pixels` | ``null`` \| [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25221

___

### texImage2D

▸ **texImage2D**(`target`, `level`, `internalformat`, `width`, `height`, `border`, `format`, `type`, `pixels`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/texImage2D)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `level` | `number` |
| `internalformat` | `number` |
| `width` | `number` |
| `height` | `number` |
| `border` | `number` |
| `format` | `number` |
| `type` | `number` |
| `pixels` | ``null`` \| [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25223

▸ **texImage2D**(`target`, `level`, `internalformat`, `format`, `type`, `source`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `level` | `number` |
| `internalformat` | `number` |
| `format` | `number` |
| `type` | `number` |
| `source` | [`TexImageSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#teximagesource) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25224

___

### texSubImage2D

▸ **texSubImage2D**(`target`, `level`, `xoffset`, `yoffset`, `width`, `height`, `format`, `type`, `pixels`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/texSubImage2D)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `level` | `number` |
| `xoffset` | `number` |
| `yoffset` | `number` |
| `width` | `number` |
| `height` | `number` |
| `format` | `number` |
| `type` | `number` |
| `pixels` | ``null`` \| [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25226

▸ **texSubImage2D**(`target`, `level`, `xoffset`, `yoffset`, `format`, `type`, `source`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `level` | `number` |
| `xoffset` | `number` |
| `yoffset` | `number` |
| `format` | `number` |
| `type` | `number` |
| `source` | [`TexImageSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#teximagesource) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25227

___

### uniform1fv

▸ **uniform1fv**(`location`, `v`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `v` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25229

___

### uniform1iv

▸ **uniform1iv**(`location`, `v`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `v` | [`Int32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#int32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25231

___

### uniform2fv

▸ **uniform2fv**(`location`, `v`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `v` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25233

___

### uniform2iv

▸ **uniform2iv**(`location`, `v`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `v` | [`Int32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#int32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25235

___

### uniform3fv

▸ **uniform3fv**(`location`, `v`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `v` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25237

___

### uniform3iv

▸ **uniform3iv**(`location`, `v`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `v` | [`Int32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#int32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25239

___

### uniform4fv

▸ **uniform4fv**(`location`, `v`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `v` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25241

___

### uniform4iv

▸ **uniform4iv**(`location`, `v`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `v` | [`Int32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#int32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25243

___

### uniformMatrix2fv

▸ **uniformMatrix2fv**(`location`, `transpose`, `value`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniformMatrix)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `transpose` | `boolean` |
| `value` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25245

___

### uniformMatrix3fv

▸ **uniformMatrix3fv**(`location`, `transpose`, `value`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniformMatrix)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `transpose` | `boolean` |
| `value` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25247

___

### uniformMatrix4fv

▸ **uniformMatrix4fv**(`location`, `transpose`, `value`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniformMatrix)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `transpose` | `boolean` |
| `value` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25249
