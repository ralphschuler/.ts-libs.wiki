# Module: asserts/isDefined.assert

## Table of contents

### Functions

- [isDefined](../wiki/@ralphschuler.assert.asserts.isDefined.assert#isdefined)

## Functions

### isDefined

▸ **isDefined**\<`T`\>(`value`, `message?`): asserts value is NonNullable\<T\>

Asserts that a value is defined.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `undefined` \| `T` | `undefined` | The value to check. |
| `message` | `string` | `"Value should be defined"` | Optional message to display on failure. |

#### Returns

asserts value is NonNullable\<T\>

#### Defined in

[packages/assert/src/asserts/isDefined.assert.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/assert/src/asserts/isDefined.assert.ts#L8)
