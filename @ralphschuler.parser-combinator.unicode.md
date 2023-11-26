# Module: unicode

## Table of contents

### Modules

- [\<internal\>](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E)

### Variables

- [decoder](../wiki/@ralphschuler.parser-combinator.unicode#decoder)
- [encoder](../wiki/@ralphschuler.parser-combinator.unicode#encoder)

### Functions

- [getCharacterLength](../wiki/@ralphschuler.parser-combinator.unicode#getcharacterlength)
- [getNextCharWidth](../wiki/@ralphschuler.parser-combinator.unicode#getnextcharwidth)
- [getString](../wiki/@ralphschuler.parser-combinator.unicode#getstring)
- [getUtf8Char](../wiki/@ralphschuler.parser-combinator.unicode#getutf8char)

## Variables

### decoder

• `Const` **decoder**: [`TextDecoder`](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.TextDecoder)

#### Defined in

[packages/parser-combinator/src/unicode.ts:17](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/unicode.ts#L17)

___

### encoder

• `Const` **encoder**: [`TextEncoder`](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.TextEncoder)

#### Defined in

[packages/parser-combinator/src/unicode.ts:16](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/unicode.ts#L16)

## Functions

### getCharacterLength

▸ **getCharacterLength**(`str`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`number`

#### Defined in

[packages/parser-combinator/src/unicode.ts:43](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/unicode.ts#L43)

___

### getNextCharWidth

▸ **getNextCharWidth**(`index`, `dataView`): ``1`` \| ``2`` \| ``3`` \| ``4``

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `dataView` | `DataView` |

#### Returns

``1`` \| ``2`` \| ``3`` \| ``4``

#### Defined in

[packages/parser-combinator/src/unicode.ts:27](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/unicode.ts#L27)

___

### getString

▸ **getString**(`index`, `length`, `dataView`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `length` | `number` |
| `dataView` | `DataView` |

#### Returns

`string`

#### Defined in

[packages/parser-combinator/src/unicode.ts:19](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/unicode.ts#L19)

___

### getUtf8Char

▸ **getUtf8Char**(`index`, `length`, `dataView`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `length` | `number` |
| `dataView` | `DataView` |

#### Returns

`string`

#### Defined in

[packages/parser-combinator/src/unicode.ts:36](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/unicode.ts#L36)
