# Module: index

## Table of contents

### References

- [AssertionError](../wiki/@ralphschuler.assert.index#assertionerror)
- [arrayContains](../wiki/@ralphschuler.assert.index#arraycontains)
- [arrayNotEmpty](../wiki/@ralphschuler.assert.index#arraynotempty)
- [assert](../wiki/@ralphschuler.assert.index#assert)
- [equals](../wiki/@ralphschuler.assert.index#equals)
- [greaterThan](../wiki/@ralphschuler.assert.index#greaterthan)
- [instanceOf](../wiki/@ralphschuler.assert.index#instanceof)
- [isBoolean](../wiki/@ralphschuler.assert.index#isboolean)
- [isDefined](../wiki/@ralphschuler.assert.index#isdefined)
- [isNotNull](../wiki/@ralphschuler.assert.index#isnotnull)
- [isNumber](../wiki/@ralphschuler.assert.index#isnumber)
- [isString](../wiki/@ralphschuler.assert.index#isstring)
- [lessThan](../wiki/@ralphschuler.assert.index#lessthan)
- [notEquals](../wiki/@ralphschuler.assert.index#notequals)
- [throws](../wiki/@ralphschuler.assert.index#throws)

### Modules

- [\<internal\>](../wiki/@ralphschuler.assert.index.%3Cinternal%3E)

### Variables

- [index](../wiki/@ralphschuler.assert.index#index)

## References

### AssertionError

Re-exports [AssertionError](../wiki/@ralphschuler.assert.errors.AssertionError.error.AssertionError)

___

### arrayContains

Re-exports [arrayContains](../wiki/@ralphschuler.assert.asserts.arrayContains.assert#arraycontains)

___

### arrayNotEmpty

Re-exports [arrayNotEmpty](../wiki/@ralphschuler.assert.asserts.arrayNotEmpty.assert#arraynotempty)

___

### assert

Renames and re-exports [__type](../wiki/@ralphschuler.assert.index#__type)

___

### equals

Re-exports [equals](../wiki/@ralphschuler.assert.asserts.equals.assert#equals)

___

### greaterThan

Re-exports [greaterThan](../wiki/@ralphschuler.assert.asserts.greaterThan.assert#greaterthan)

___

### instanceOf

Re-exports [instanceOf](../wiki/@ralphschuler.assert.asserts.instanceOf.assert#instanceof)

___

### isBoolean

Re-exports [isBoolean](../wiki/@ralphschuler.assert.asserts.isBoolean.assert#isboolean)

___

### isDefined

Re-exports [isDefined](../wiki/@ralphschuler.assert.asserts.isDefined.assert#isdefined)

___

### isNotNull

Re-exports [isNotNull](../wiki/@ralphschuler.assert.asserts.isNotNull.assert#isnotnull)

___

### isNumber

Re-exports [isNumber](../wiki/@ralphschuler.assert.asserts.isNumber.assert#isnumber)

___

### isString

Re-exports [isString](../wiki/@ralphschuler.assert.asserts.isString.assert#isstring)

___

### lessThan

Re-exports [lessThan](../wiki/@ralphschuler.assert.asserts.lessThan.assert#lessthan)

___

### notEquals

Re-exports [notEquals](../wiki/@ralphschuler.assert.asserts.notEquals.assert#notequals)

___

### throws

Re-exports [throws](../wiki/@ralphschuler.assert.asserts.throws.assert#throws)

## Variables

### index

• **index**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `AssertionError` | typeof [`AssertionError`](../wiki/@ralphschuler.assert.errors.AssertionError.error.AssertionError) |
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

[packages/assert/src/index.ts:35](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/assert/src/index.ts#L35)
