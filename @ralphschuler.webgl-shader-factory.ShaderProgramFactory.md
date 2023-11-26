# Class: ShaderProgramFactory\<U, A\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).ShaderProgramFactory

## Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends `Record`\<`string`, `WebGLUniformLocation`\> |
| `A` | extends `Record`\<`string`, `number`\> |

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
| `U` | extends `Record`\<`string`, `WebGLUniformLocation`\> |
| `A` | extends `Record`\<`string`, `number`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `gl` | `WebGLRenderingContext` |
| `vertexSrc` | `string` |
| `fragmentSrc` | `string` |

#### Returns

[`ShaderProgramFactory`](../wiki/@ralphschuler.webgl-shader-factory.ShaderProgramFactory)\<`U`, `A`\>

#### Defined in

[index.ts:12](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/webgl-shader-factory/src/index.ts#L12)

## Properties

### gl

• `Private` **gl**: `WebGLRenderingContext`

#### Defined in

[index.ts:9](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/webgl-shader-factory/src/index.ts#L9)

___

### program

• `Private` **program**: `WebGLProgram`

#### Defined in

[index.ts:10](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/webgl-shader-factory/src/index.ts#L10)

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

[index.ts:79](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/webgl-shader-factory/src/index.ts#L79)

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

[index.ts:66](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/webgl-shader-factory/src/index.ts#L66)

___

### initShaderProgram

▸ **initShaderProgram**(`vertexSrc`, `fragmentSrc`): `WebGLProgram`

#### Parameters

| Name | Type |
| :------ | :------ |
| `vertexSrc` | `string` |
| `fragmentSrc` | `string` |

#### Returns

`WebGLProgram`

#### Defined in

[index.ts:36](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/webgl-shader-factory/src/index.ts#L36)

___

### loadShader

▸ **loadShader**(`type`, `source`): ``null`` \| `WebGLShader`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `ShaderType` |
| `source` | `string` |

#### Returns

``null`` \| `WebGLShader`

#### Defined in

[index.ts:21](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/webgl-shader-factory/src/index.ts#L21)

___

### use

▸ **use**(): `void`

#### Returns

`void`

#### Defined in

[index.ts:92](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/webgl-shader-factory/src/index.ts#L92)
