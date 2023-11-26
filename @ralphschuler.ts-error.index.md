# Module: index

## Table of contents

### References

- [NoThrowResult](../wiki/@ralphschuler.ts-error.index#nothrowresult)
- [NormalizedError](../wiki/@ralphschuler.ts-error.index#normalizederror)
- [aggregateErrors](../wiki/@ralphschuler.ts-error.index#aggregateerrors)
- [isError](../wiki/@ralphschuler.ts-error.index#iserror)
- [noThrow](../wiki/@ralphschuler.ts-error.index#nothrow)
- [toNormalizedError](../wiki/@ralphschuler.ts-error.index#tonormalizederror)

### Variables

- [index](../wiki/@ralphschuler.ts-error.index#index)

## References

### NoThrowResult

Re-exports [NoThrowResult](../wiki/@ralphschuler.ts-error.types.NoThrowResult.type#nothrowresult)

___

### NormalizedError

Re-exports [NormalizedError](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.NormalizedError)

___

### aggregateErrors

Re-exports [aggregateErrors](../wiki/@ralphschuler.ts-error.utils.aggregateErrors.util#aggregateerrors)

___

### isError

Re-exports [isError](../wiki/@ralphschuler.ts-error.utils.isError.util#iserror)

___

### noThrow

Re-exports [noThrow](../wiki/@ralphschuler.ts-error.utils.noThrow.util#nothrow)

___

### toNormalizedError

Re-exports [toNormalizedError](../wiki/@ralphschuler.ts-error.utils.toNormalizedError.util#tonormalizederror)

## Variables

### index

• **index**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `NormalizedError` | typeof [`NormalizedError`](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.NormalizedError) |
| `aggregateErrors` | (`errors`: [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)[]) => [`NormalizedError`](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.NormalizedError) |
| `isError` | (`value`: `unknown`) => value is Error |
| `noThrow` | \<A\>(`action`: () => `A`) => [`NoThrowResult`](../wiki/@ralphschuler.ts-error.types.NoThrowResult.type#nothrowresult)\<`A`\> |
| `toNormalizedError` | (`value`: `unknown`) => [`NormalizedError`](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.NormalizedError) |

#### Defined in

[packages/ts-error/src/index.ts:17](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ts-error/src/index.ts#L17)
