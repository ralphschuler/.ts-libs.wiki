# Module: inputTypes

## Table of contents

### Enumerations

- [InputTypes](../wiki/@ralphschuler.parser-combinator.inputTypes.InputTypes)

### Type Aliases

- [InputType](../wiki/@ralphschuler.parser-combinator.inputTypes#inputtype)
- [TypedArray](../wiki/@ralphschuler.parser-combinator.inputTypes#typedarray)

### Functions

- [isTypedArray](../wiki/@ralphschuler.parser-combinator.inputTypes#istypedarray)

## Type Aliases

### InputType

Ƭ **InputType**: `string` \| `ArrayBuffer` \| `DataView` \| [`TypedArray`](../wiki/@ralphschuler.parser-combinator.inputTypes#typedarray)

#### Defined in

[packages/parser-combinator/src/inputTypes.ts:12](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/inputTypes.ts#L12)

___

### TypedArray

Ƭ **TypedArray**: `Int8Array` \| `Uint8Array` \| `Int16Array` \| `Uint16Array` \| `Int32Array` \| `Uint32Array` \| `Uint8ClampedArray` \| `Float32Array` \| `Float64Array`

#### Defined in

[packages/parser-combinator/src/inputTypes.ts:1](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/inputTypes.ts#L1)

## Functions

### isTypedArray

▸ **isTypedArray**(`x`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `any` |

#### Returns

`boolean`

#### Defined in

[packages/parser-combinator/src/inputTypes.ts:14](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/inputTypes.ts#L14)
