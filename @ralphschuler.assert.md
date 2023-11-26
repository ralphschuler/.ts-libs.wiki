# Module: @ralphschuler/assert

## Table of contents

### References

- [arrayContains](../wiki/@ralphschuler.assert#arraycontains)
- [arrayNotEmpty](../wiki/@ralphschuler.assert#arraynotempty)
- [assert](../wiki/@ralphschuler.assert#assert)
- [equals](../wiki/@ralphschuler.assert#equals)
- [greaterThan](../wiki/@ralphschuler.assert#greaterthan)
- [instanceOf](../wiki/@ralphschuler.assert#instanceof)
- [isBoolean](../wiki/@ralphschuler.assert#isboolean)
- [isDefined](../wiki/@ralphschuler.assert#isdefined)
- [isNotNull](../wiki/@ralphschuler.assert#isnotnull)
- [isNumber](../wiki/@ralphschuler.assert#isnumber)
- [isString](../wiki/@ralphschuler.assert#isstring)
- [lessThan](../wiki/@ralphschuler.assert#lessthan)
- [notEquals](../wiki/@ralphschuler.assert#notequals)
- [throws](../wiki/@ralphschuler.assert#throws)

### Classes

- [AssertionError](../wiki/@ralphschuler.assert.AssertionError)

### Variables

- [default](../wiki/@ralphschuler.assert#default)

## References

### arrayContains

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### arrayNotEmpty

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### assert

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### equals

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### greaterThan

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### instanceOf

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### isBoolean

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### isDefined

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### isNotNull

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### isNumber

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### isString

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### lessThan

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### notEquals

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

___

### throws

Renames and re-exports [__type](../wiki/@ralphschuler.assert#__type)

## Variables

### default

• **default**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `AssertionError` | typeof [`AssertionError`](../wiki/@ralphschuler.assert.AssertionError) |
| `arrayContains` | \<T\>(`array`: `T`[], `item`: `T`, `message`: `string`) => `void` |
| `arrayNotEmpty` | \<T\>(`array`: `T`[], `message`: `string`) => `void` |
| `assert` | (`condition`: `boolean`, `message`: `string`) => asserts condition |
| `equals` | \<T\>(`actual`: `T`, `expected`: `T`, `message`: `string`) => `void` |
| `greaterThan` | (`actual`: `number`, `expected`: `number`, `message`: `string`) => `void` |
| `instanceOf` | \<T\>(`object`: `unknown`, `constructor`: (...`args`: `unknown`[]) => `T`, `message`: `string`) => `void` |
| `isBoolean` | (`value`: `unknown`, `message`: `string`) => asserts value is boolean |
| `isDefined` | \<T\>(`value`: `undefined` \| `T`, `message`: `string`) => asserts value is NonNullable\<T\> |
| `isNotNull` | \<T\>(`value`: ``null`` \| `T`, `message`: `string`) => asserts value is NonNullable\<T\> |
| `isNumber` | (`value`: `unknown`, `message`: `string`) => asserts value is number |
| `isString` | (`value`: `unknown`, `message`: `string`) => asserts value is string |
| `lessThan` | (`actual`: `number`, `expected`: `number`, `message`: `string`) => `void` |
| `notEquals` | \<T\>(`actual`: `T`, `expected`: `T`, `message`: `string`) => `void` |
| `throws` | (`block`: () => `void`, `message`: `string`) => `void` |

#### Defined in

[packages/assert/src/index.ts:35](https://github.com/ralphschuler/ts-libs/blob/029ba0e/packages/assert/src/index.ts#L35)
