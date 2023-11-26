# Interface: WebGL2RenderingContextOverloads

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).WebGL2RenderingContextOverloads

## Hierarchy

- **`WebGL2RenderingContextOverloads`**

  ↳ [`WebGL2RenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContext)

## Table of contents

### Methods

- [bufferData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#bufferdata)
- [bufferSubData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#buffersubdata)
- [compressedTexImage2D](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#compressedteximage2d)
- [compressedTexSubImage2D](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#compressedtexsubimage2d)
- [readPixels](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#readpixels)
- [texImage2D](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#teximage2d)
- [texSubImage2D](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#texsubimage2d)
- [uniform1fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniform1fv)
- [uniform1iv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniform1iv)
- [uniform2fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniform2fv)
- [uniform2iv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniform2iv)
- [uniform3fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniform3fv)
- [uniform3iv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniform3iv)
- [uniform4fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniform4fv)
- [uniform4iv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniform4iv)
- [uniformMatrix2fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniformmatrix2fv)
- [uniformMatrix3fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniformmatrix3fv)
- [uniformMatrix4fv](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WebGL2RenderingContextOverloads#uniformmatrix4fv)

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

node_modules/typescript/lib/lib.dom.d.ts:24179

▸ **bufferData**(`target`, `srcData`, `usage`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `srcData` | ``null`` \| [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |
| `usage` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24180

▸ **bufferData**(`target`, `srcData`, `usage`, `srcOffset`, `length?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `srcData` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |
| `usage` | `number` |
| `srcOffset` | `number` |
| `length?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24181

___

### bufferSubData

▸ **bufferSubData**(`target`, `dstByteOffset`, `srcData`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/bufferSubData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `dstByteOffset` | `number` |
| `srcData` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24183

▸ **bufferSubData**(`target`, `dstByteOffset`, `srcData`, `srcOffset`, `length?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `dstByteOffset` | `number` |
| `srcData` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |
| `srcOffset` | `number` |
| `length?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24184

___

### compressedTexImage2D

▸ **compressedTexImage2D**(`target`, `level`, `internalformat`, `width`, `height`, `border`, `imageSize`, `offset`): `void`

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
| `imageSize` | `number` |
| `offset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24186

▸ **compressedTexImage2D**(`target`, `level`, `internalformat`, `width`, `height`, `border`, `srcData`, `srcOffset?`, `srcLengthOverride?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `level` | `number` |
| `internalformat` | `number` |
| `width` | `number` |
| `height` | `number` |
| `border` | `number` |
| `srcData` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |
| `srcOffset?` | `number` |
| `srcLengthOverride?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24187

___

### compressedTexSubImage2D

▸ **compressedTexSubImage2D**(`target`, `level`, `xoffset`, `yoffset`, `width`, `height`, `format`, `imageSize`, `offset`): `void`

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
| `imageSize` | `number` |
| `offset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24189

▸ **compressedTexSubImage2D**(`target`, `level`, `xoffset`, `yoffset`, `width`, `height`, `format`, `srcData`, `srcOffset?`, `srcLengthOverride?`): `void`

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
| `srcData` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |
| `srcOffset?` | `number` |
| `srcLengthOverride?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24190

___

### readPixels

▸ **readPixels**(`x`, `y`, `width`, `height`, `format`, `type`, `dstData`): `void`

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
| `dstData` | ``null`` \| [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24192

▸ **readPixels**(`x`, `y`, `width`, `height`, `format`, `type`, `offset`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |
| `width` | `number` |
| `height` | `number` |
| `format` | `number` |
| `type` | `number` |
| `offset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24193

▸ **readPixels**(`x`, `y`, `width`, `height`, `format`, `type`, `dstData`, `dstOffset`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |
| `width` | `number` |
| `height` | `number` |
| `format` | `number` |
| `type` | `number` |
| `dstData` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |
| `dstOffset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24194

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

node_modules/typescript/lib/lib.dom.d.ts:24196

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

node_modules/typescript/lib/lib.dom.d.ts:24197

▸ **texImage2D**(`target`, `level`, `internalformat`, `width`, `height`, `border`, `format`, `type`, `pboOffset`): `void`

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
| `pboOffset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24198

▸ **texImage2D**(`target`, `level`, `internalformat`, `width`, `height`, `border`, `format`, `type`, `source`): `void`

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
| `source` | [`TexImageSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#teximagesource) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24199

▸ **texImage2D**(`target`, `level`, `internalformat`, `width`, `height`, `border`, `format`, `type`, `srcData`, `srcOffset`): `void`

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
| `srcData` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |
| `srcOffset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24200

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

node_modules/typescript/lib/lib.dom.d.ts:24202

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

node_modules/typescript/lib/lib.dom.d.ts:24203

▸ **texSubImage2D**(`target`, `level`, `xoffset`, `yoffset`, `width`, `height`, `format`, `type`, `pboOffset`): `void`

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
| `pboOffset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24204

▸ **texSubImage2D**(`target`, `level`, `xoffset`, `yoffset`, `width`, `height`, `format`, `type`, `source`): `void`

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
| `source` | [`TexImageSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#teximagesource) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24205

▸ **texSubImage2D**(`target`, `level`, `xoffset`, `yoffset`, `width`, `height`, `format`, `type`, `srcData`, `srcOffset`): `void`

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
| `srcData` | [`ArrayBufferView`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ArrayBufferView) |
| `srcOffset` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24206

___

### uniform1fv

▸ **uniform1fv**(`location`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `data` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24208

___

### uniform1iv

▸ **uniform1iv**(`location`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `data` | [`Int32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#int32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24210

___

### uniform2fv

▸ **uniform2fv**(`location`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `data` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24212

___

### uniform2iv

▸ **uniform2iv**(`location`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `data` | [`Int32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#int32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24214

___

### uniform3fv

▸ **uniform3fv**(`location`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `data` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24216

___

### uniform3iv

▸ **uniform3iv**(`location`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `data` | [`Int32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#int32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24218

___

### uniform4fv

▸ **uniform4fv**(`location`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `data` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24220

___

### uniform4iv

▸ **uniform4iv**(`location`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `data` | [`Int32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#int32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24222

___

### uniformMatrix2fv

▸ **uniformMatrix2fv**(`location`, `transpose`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniformMatrix)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `transpose` | `boolean` |
| `data` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24224

___

### uniformMatrix3fv

▸ **uniformMatrix3fv**(`location`, `transpose`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniformMatrix)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `transpose` | `boolean` |
| `data` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24226

___

### uniformMatrix4fv

▸ **uniformMatrix4fv**(`location`, `transpose`, `data`, `srcOffset?`, `srcLength?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext/uniformMatrix)

#### Parameters

| Name | Type |
| :------ | :------ |
| `location` | ``null`` \| [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation) |
| `transpose` | `boolean` |
| `data` | [`Float32List`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#float32list) |
| `srcOffset?` | `number` |
| `srcLength?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:24228
