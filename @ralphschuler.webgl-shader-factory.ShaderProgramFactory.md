# Class: ShaderProgramFactory\<U, A\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).ShaderProgramFactory

## Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends [`Record`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#record)\<`string`, [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation)\> |
| `A` | extends [`Record`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#record)\<`string`, `number`\> |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory#constructor)

### Properties

- [gl](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory#gl)
- [program](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory#program)

### Methods

- [getAttributeLocations](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory#getattributelocations)
- [getUniformLocations](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory#getuniformlocations)
- [initShaderProgram](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory#initshaderprogram)
- [loadShader](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory#loadshader)
- [use](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory#use)

## Constructors

### constructor

• **new ShaderProgramFactory**\<`U`, `A`\>(`gl`, `vertexSrc`, `fragmentSrc`): [`ShaderProgramFactory`](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory)\<`U`, `A`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends [`Record`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#record)\<`string`, [`WebGLUniformLocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgluniformlocation)\> |
| `A` | extends [`Record`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#record)\<`string`, `number`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `gl` | [`WebGLRenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webglrenderingcontext) |
| `vertexSrc` | `string` |
| `fragmentSrc` | `string` |

#### Returns

[`ShaderProgramFactory`](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory)\<`U`, `A`\>

#### Defined in

[packages/webgl-shader-factory/src/index.ts:12](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/webgl-shader-factory/src/index.ts#L12)

## Properties

### gl

• `Private` **gl**: [`WebGLRenderingContext`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webglrenderingcontext)

#### Defined in

[packages/webgl-shader-factory/src/index.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/webgl-shader-factory/src/index.ts#L9)

___

### program

• `Private` **program**: [`WebGLProgram`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webglprogram)

#### Defined in

[packages/webgl-shader-factory/src/index.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/webgl-shader-factory/src/index.ts#L10)

## Methods

### getAttributeLocations

▸ **getAttributeLocations**(`attributeNames`): `A`

#### Parameters

| Name | Type |
| :------ | :------ |
| `attributeNames` | keyof `A`[] |

#### Returns

`A`

#### Defined in

[packages/webgl-shader-factory/src/index.ts:79](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/webgl-shader-factory/src/index.ts#L79)

___

### getUniformLocations

▸ **getUniformLocations**(`uniformNames`): `U`

#### Parameters

| Name | Type |
| :------ | :------ |
| `uniformNames` | keyof `U`[] |

#### Returns

`U`

#### Defined in

[packages/webgl-shader-factory/src/index.ts:66](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/webgl-shader-factory/src/index.ts#L66)

___

### initShaderProgram

▸ **initShaderProgram**(`vertexSrc`, `fragmentSrc`): [`WebGLProgram`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webglprogram)

#### Parameters

| Name | Type |
| :------ | :------ |
| `vertexSrc` | `string` |
| `fragmentSrc` | `string` |

#### Returns

[`WebGLProgram`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webglprogram)

#### Defined in

[packages/webgl-shader-factory/src/index.ts:36](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/webgl-shader-factory/src/index.ts#L36)

___

### loadShader

▸ **loadShader**(`type`, `source`): ``null`` \| [`WebGLShader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webglshader)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`ShaderType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#shadertype) |
| `source` | `string` |

#### Returns

``null`` \| [`WebGLShader`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webglshader)

#### Defined in

[packages/webgl-shader-factory/src/index.ts:21](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/webgl-shader-factory/src/index.ts#L21)

___

### use

▸ **use**(): `void`

#### Returns

`void`

#### Defined in

[packages/webgl-shader-factory/src/index.ts:92](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/webgl-shader-factory/src/index.ts#L92)
