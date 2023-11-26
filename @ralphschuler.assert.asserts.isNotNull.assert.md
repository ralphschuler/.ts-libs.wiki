# Module: asserts/isNotNull.assert

## Table of contents

### Functions

- [isNotNull](../wiki/@ralphschuler.assert.asserts.isNotNull.assert#isnotnull)

## Functions

### isNotNull

▸ **isNotNull**\<`T`\>(`value`, `message?`): asserts value is NonNullable\<T\>

Asserts that a value is not null.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | ``null`` \| `T` | `undefined` | The value to check. |
| `message` | `string` | `"Value should not be null"` | Optional message to display on failure. |

#### Returns

asserts value is NonNullable\<T\>

#### Defined in

[packages/assert/src/asserts/isNotNull.assert.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/assert/src/asserts/isNotNull.assert.ts#L8)
