# Module: types/NoThrowResult.type

## Table of contents

### Type Aliases

- [NoThrowResult](../wiki/@ralphschuler.ts-error.types.NoThrowResult.type#nothrowresult)

## Type Aliases

### NoThrowResult

Ƭ **NoThrowResult**\<`A`\>: `A` extends `Promise`\<infer U\> ? `Promise`\<`U` \| [`NormalizedError`](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.NormalizedError)\> : `A` \| [`NormalizedError`](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.NormalizedError)

#### Type parameters

| Name |
| :------ |
| `A` |

#### Defined in

[packages/ts-error/src/types/NoThrowResult.type.ts:3](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ts-error/src/types/NoThrowResult.type.ts#L3)
