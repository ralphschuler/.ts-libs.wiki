# Module: asserts/instanceOf.assert

## Table of contents

### Functions

- [instanceOf](../wiki/@ralphschuler.assert.asserts.instanceOf.assert#instanceof)

## Functions

### instanceOf

▸ **instanceOf**\<`T`\>(`object`, `constructor`, `message?`): `void`

Asserts that an object is an instance of the specified class.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `object` | `unknown` | `undefined` | The object to check. |
| `constructor` | (...`args`: `unknown`[]) => `T` | `undefined` | The class to check for. |
| `message` | `string` | `"Object is not an instance of the specified class"` | Optional message to display on failure. |

#### Returns

`void`

#### Defined in

[packages/assert/src/asserts/instanceOf.assert.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/assert/src/asserts/instanceOf.assert.ts#L9)
