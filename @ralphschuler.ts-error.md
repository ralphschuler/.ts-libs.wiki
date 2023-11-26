# Module: @ralphschuler/ts-error

## Table of contents

### Classes

- [NormalizedError](../wiki/@ralphschuler.ts-error.NormalizedError)

### Type Aliases

- [NoThrowResult](../wiki/@ralphschuler.ts-error#nothrowresult)

### Variables

- [default](../wiki/@ralphschuler.ts-error#default)

### Functions

- [aggregateErrors](../wiki/@ralphschuler.ts-error#aggregateerrors)
- [isError](../wiki/@ralphschuler.ts-error#iserror)
- [noThrow](../wiki/@ralphschuler.ts-error#nothrow)
- [toNormalizedError](../wiki/@ralphschuler.ts-error#tonormalizederror)

## Type Aliases

### NoThrowResult

Ƭ **NoThrowResult**\<`A`\>: `A` extends `Promise`\<infer U\> ? `Promise`\<`U` \| [`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError)\> : `A` \| [`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError)

#### Type parameters

| Name |
| :------ |
| `A` |

#### Defined in

[packages/ts-error/src/types/NoThrowResult.type.ts:3](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/types/NoThrowResult.type.ts#L3)

## Variables

### default

• **default**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `NormalizedError` | typeof [`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError) |
| `aggregateErrors` | (`errors`: `Error`[]) => [`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError) |
| `isError` | (`value`: `unknown`) => value is Error |
| `noThrow` | \<A\>(`action`: () => `A`) => [`NoThrowResult`](../wiki/@ralphschuler.ts-error#nothrowresult)\<`A`\> |
| `toNormalizedError` | (`value`: `unknown`) => [`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError) |

#### Defined in

[packages/ts-error/src/index.ts:17](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/index.ts#L17)

## Functions

### aggregateErrors

▸ **aggregateErrors**(`errors`): [`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `errors` | `Error`[] |

#### Returns

[`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError)

#### Defined in

[packages/ts-error/src/utils/aggregateErrors.util.ts:3](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/utils/aggregateErrors.util.ts#L3)

___

### isError

▸ **isError**(`value`): value is Error

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `unknown` |

#### Returns

value is Error

#### Defined in

[packages/ts-error/src/utils/isError.util.ts:1](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/utils/isError.util.ts#L1)

___

### noThrow

▸ **noThrow**\<`A`\>(`action`): [`NoThrowResult`](../wiki/@ralphschuler.ts-error#nothrowresult)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `action` | () => `A` |

#### Returns

[`NoThrowResult`](../wiki/@ralphschuler.ts-error#nothrowresult)\<`A`\>

#### Defined in

[packages/ts-error/src/utils/noThrow.util.ts:4](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/utils/noThrow.util.ts#L4)

___

### toNormalizedError

▸ **toNormalizedError**(`value`): [`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `unknown` |

#### Returns

[`NormalizedError`](../wiki/@ralphschuler.ts-error.NormalizedError)

#### Defined in

[packages/ts-error/src/utils/toNormalizedError.util.ts:4](https://github.com/ralphschuler/ts-libs/blob/8e065a0/packages/ts-error/src/utils/toNormalizedError.util.ts#L4)
