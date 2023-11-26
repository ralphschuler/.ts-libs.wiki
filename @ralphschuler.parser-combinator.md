# Module: @ralphschuler/parser-combinator

## Table of contents

### Enumerations

- [InputTypes](../wiki/@ralphschuler.parser-combinator.InputTypes)

### Classes

- [Parser](../wiki/@ralphschuler.parser-combinator.Parser)

### Type Aliases

- [Err](../wiki/@ralphschuler.parser-combinator#err)
- [InputType](../wiki/@ralphschuler.parser-combinator#inputtype)
- [Ok](../wiki/@ralphschuler.parser-combinator#ok)
- [ParserState](../wiki/@ralphschuler.parser-combinator#parserstate)
- [ResultType](../wiki/@ralphschuler.parser-combinator#resulttype)

### Variables

- [anyChar](../wiki/@ralphschuler.parser-combinator#anychar)
- [decoder](../wiki/@ralphschuler.parser-combinator#decoder)
- [digit](../wiki/@ralphschuler.parser-combinator#digit)
- [digits](../wiki/@ralphschuler.parser-combinator#digits)
- [encoder](../wiki/@ralphschuler.parser-combinator#encoder)
- [endOfInput](../wiki/@ralphschuler.parser-combinator#endofinput)
- [getData](../wiki/@ralphschuler.parser-combinator#getdata)
- [letter](../wiki/@ralphschuler.parser-combinator#letter)
- [letters](../wiki/@ralphschuler.parser-combinator#letters)
- [optionalWhitespace](../wiki/@ralphschuler.parser-combinator#optionalwhitespace)
- [peek](../wiki/@ralphschuler.parser-combinator#peek)
- [startOfInput](../wiki/@ralphschuler.parser-combinator#startofinput)
- [whitespace](../wiki/@ralphschuler.parser-combinator#whitespace)

### Functions

- [anyCharExcept](../wiki/@ralphschuler.parser-combinator#anycharexcept)
- [anyOfString](../wiki/@ralphschuler.parser-combinator#anyofstring)
- [anythingExcept](../wiki/@ralphschuler.parser-combinator#anythingexcept)
- [between](../wiki/@ralphschuler.parser-combinator#between)
- [char](../wiki/@ralphschuler.parser-combinator#char)
- [choice](../wiki/@ralphschuler.parser-combinator#choice)
- [composeParsers](../wiki/@ralphschuler.parser-combinator#composeparsers)
- [coroutine](../wiki/@ralphschuler.parser-combinator#coroutine)
- [decide](../wiki/@ralphschuler.parser-combinator#decide)
- [either](../wiki/@ralphschuler.parser-combinator#either)
- [errorMapTo](../wiki/@ralphschuler.parser-combinator#errormapto)
- [everyCharUntil](../wiki/@ralphschuler.parser-combinator#everycharuntil)
- [everythingUntil](../wiki/@ralphschuler.parser-combinator#everythinguntil)
- [exactly](../wiki/@ralphschuler.parser-combinator#exactly)
- [fail](../wiki/@ralphschuler.parser-combinator#fail)
- [getCharacterLength](../wiki/@ralphschuler.parser-combinator#getcharacterlength)
- [getNextCharWidth](../wiki/@ralphschuler.parser-combinator#getnextcharwidth)
- [getString](../wiki/@ralphschuler.parser-combinator#getstring)
- [getUtf8Char](../wiki/@ralphschuler.parser-combinator#getutf8char)
- [lookAhead](../wiki/@ralphschuler.parser-combinator#lookahead)
- [many](../wiki/@ralphschuler.parser-combinator#many)
- [many1](../wiki/@ralphschuler.parser-combinator#many1)
- [mapData](../wiki/@ralphschuler.parser-combinator#mapdata)
- [mapTo](../wiki/@ralphschuler.parser-combinator#mapto)
- [namedSequenceOf](../wiki/@ralphschuler.parser-combinator#namedsequenceof)
- [parse](../wiki/@ralphschuler.parser-combinator#parse)
- [pipeParsers](../wiki/@ralphschuler.parser-combinator#pipeparsers)
- [possibly](../wiki/@ralphschuler.parser-combinator#possibly)
- [recursiveParser](../wiki/@ralphschuler.parser-combinator#recursiveparser)
- [regex](../wiki/@ralphschuler.parser-combinator#regex)
- [sepBy](../wiki/@ralphschuler.parser-combinator#sepby)
- [sepBy1](../wiki/@ralphschuler.parser-combinator#sepby1)
- [sequenceOf](../wiki/@ralphschuler.parser-combinator#sequenceof)
- [setData](../wiki/@ralphschuler.parser-combinator#setdata)
- [skip](../wiki/@ralphschuler.parser-combinator#skip)
- [str](../wiki/@ralphschuler.parser-combinator#str)
- [succeedWith](../wiki/@ralphschuler.parser-combinator#succeedwith)
- [takeLeft](../wiki/@ralphschuler.parser-combinator#takeleft)
- [takeRight](../wiki/@ralphschuler.parser-combinator#takeright)
- [tapParser](../wiki/@ralphschuler.parser-combinator#tapparser)
- [toPromise](../wiki/@ralphschuler.parser-combinator#topromise)
- [toValue](../wiki/@ralphschuler.parser-combinator#tovalue)
- [updateData](../wiki/@ralphschuler.parser-combinator#updatedata)
- [updateError](../wiki/@ralphschuler.parser-combinator#updateerror)
- [updateParserState](../wiki/@ralphschuler.parser-combinator#updateparserstate)
- [updateResult](../wiki/@ralphschuler.parser-combinator#updateresult)
- [withData](../wiki/@ralphschuler.parser-combinator#withdata)

## Type Aliases

### Err

Ƭ **Err**\<`E`, `D`\>: `Object`

#### Type parameters

| Name |
| :------ |
| `E` |
| `D` |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | `D` |
| `error` | `E` |
| `index` | `number` |
| `isError` | ``true`` |

#### Defined in

[parser.ts:75](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/parser.ts#L75)

___

### InputType

Ƭ **InputType**: `string` \| `ArrayBuffer` \| `DataView` \| `TypedArray`

#### Defined in

[inputTypes.ts:12](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/inputTypes.ts#L12)

___

### Ok

Ƭ **Ok**\<`T`, `D`\>: `Object`

#### Type parameters

| Name |
| :------ |
| `T` |
| `D` |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | `D` |
| `index` | `number` |
| `isError` | ``false`` |
| `result` | `T` |

#### Defined in

[parser.ts:82](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/parser.ts#L82)

___

### ParserState

Ƭ **ParserState**\<`T`, `E`, `D`\>: \{ `dataView`: `DataView` ; `inputType`: [`InputType`](../wiki/@ralphschuler.parser-combinator#inputtype)  } & `InternalResultType`\<`T`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Defined in

[parser.ts:60](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/parser.ts#L60)

___

### ResultType

Ƭ **ResultType**\<`T`, `E`, `D`\>: [`Err`](../wiki/@ralphschuler.parser-combinator#err)\<`E`, `D`\> \| [`Ok`](../wiki/@ralphschuler.parser-combinator#ok)\<`T`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Defined in

[parser.ts:73](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/parser.ts#L73)

## Variables

### anyChar

• `Const` **anyChar**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Defined in

[index.ts:314](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L314)

___

### decoder

• `Const` **decoder**: `TextDecoder`

#### Defined in

[unicode.ts:17](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/unicode.ts#L17)

___

### digit

• `Const` **digit**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Defined in

[index.ts:414](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L414)

___

### digits

• `Const` **digits**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Defined in

[index.ts:439](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L439)

___

### encoder

• `Const` **encoder**: `TextEncoder`

#### Defined in

[unicode.ts:16](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/unicode.ts#L16)

___

### endOfInput

• `Const` **endOfInput**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<``null``, `string`, `any`\>

#### Defined in

[index.ts:802](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L802)

___

### getData

• `Const` **getData**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `any`, `any`\>

#### Defined in

[index.ts:16](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L16)

___

### letter

• `Const` **letter**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Defined in

[index.ts:444](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L444)

___

### letters

• `Const` **letters**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Defined in

[index.ts:469](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L469)

___

### optionalWhitespace

• `Const` **optionalWhitespace**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string` \| ``null``\>

#### Defined in

[index.ts:828](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L828)

___

### peek

• `Const` **peek**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`number`\>

#### Defined in

[index.ts:332](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L332)

___

### startOfInput

• `Const` **startOfInput**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<``null``, `string`, `any`\>

#### Defined in

[index.ts:788](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L788)

___

### whitespace

• `Const` **whitespace**: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Defined in

[index.ts:820](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L820)

## Functions

### anyCharExcept

▸ **anyCharExcept**(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`number`, `string`, `any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `string`, `any`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`number`, `string`, `any`\>

#### Defined in

[index.ts:728](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L728)

___

### anyOfString

▸ **anyOfString**(`s`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `s` | `string` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Defined in

[index.ts:474](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L474)

___

### anythingExcept

▸ **anythingExcept**(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`number`, `string`, `any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `string`, `any`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`number`, `string`, `any`\>

#### Defined in

[index.ts:710](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L710)

___

### between

▸ **between**\<`L`, `T`, `R`\>(`leftParser`): (`rightParser`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`R`\>) => (`parser`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>

#### Type parameters

| Name |
| :------ |
| `L` |
| `T` |
| `R` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `leftParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`L`, `string`, `any`\> |

#### Returns

`fn`

▸ (`rightParser`): (`parser`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `rightParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`R`\> |

##### Returns

`fn`

▸ (`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>

#### Defined in

[index.ts:662](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L662)

___

### char

▸ **char**(`c`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`, `string`, `any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `c` | `string` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`, `string`, `any`\>

#### Defined in

[index.ts:283](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L283)

___

### choice

▸ **choice**\<`A`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:623](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L623)

▸ **choice**\<`A`, `B`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B`\>

#### Defined in

[index.ts:624](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L624)

▸ **choice**\<`A`, `B`, `C`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C`\>

#### Defined in

[index.ts:625](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L625)

▸ **choice**\<`A`, `B`, `C`, `D`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D`\>

#### Defined in

[index.ts:626](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L626)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E`\>

#### Defined in

[index.ts:627](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L627)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F`\>

#### Defined in

[index.ts:628](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L628)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G`\>

#### Defined in

[index.ts:629](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L629)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H`\>

#### Defined in

[index.ts:630](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L630)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`I`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I`\>

#### Defined in

[index.ts:631](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L631)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J`\>

#### Defined in

[index.ts:632](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L632)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K`\>

#### Defined in

[index.ts:633](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L633)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K` \| `L`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K` \| `L`\>

#### Defined in

[index.ts:634](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L634)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K` \| `L` \| `M`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K` \| `L` \| `M`\>

#### Defined in

[index.ts:635](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L635)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K` \| `L` \| `M` \| `N`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |
| `N` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K` \| `L` \| `M` \| `N`\>

#### Defined in

[index.ts:636](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L636)

▸ **choice**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`, `O`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K` \| `L` \| `M` \| `N` \| `O`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |
| `N` |
| `O` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A` \| `B` \| `C` \| `D` \| `E` \| `F` \| `G` \| `H` \| `I` \| `J` \| `K` \| `L` \| `M` \| `N` \| `O`\>

#### Defined in

[index.ts:637](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L637)

▸ **choice**(`parsers`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `parsers` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `string`, `any`\>[] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`\>

#### Defined in

[index.ts:638](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L638)

___

### composeParsers

▸ **composeParsers**\<`A`, `B`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:72](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L72)

▸ **composeParsers**\<`A`, `B`, `C`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:73](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L73)

▸ **composeParsers**\<`A`, `B`, `C`, `D`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:74](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L74)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:75](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L75)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:76](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L76)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:77](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L77)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:78](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L78)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`I`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:79](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L79)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:80](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L80)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:81](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L81)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:82](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L82)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:83](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L83)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |
| `N` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:84](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L84)

▸ **composeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`, `O`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |
| `N` |
| `O` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:85](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L85)

▸ **composeParsers**(`parsers`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `parsers` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `string`, `any`\>[] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`\>

#### Defined in

[index.ts:86](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L86)

___

### coroutine

▸ **coroutine**\<`T`\>(`parserFn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parserFn` | `ParserFn`\<`T`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>

#### Defined in

[index.ts:147](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L147)

___

### decide

▸ **decide**\<`T`, `T2`, `E2`, `D2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E2`, `D2`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `T2` |
| `E2` |
| `D2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`value`: `T`) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E2`, `D2`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E2`, `D2`\>

#### Defined in

[index.ts:109](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L109)

___

### either

▸ **either**\<`T`\>(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<\{ `isError`: `boolean` ; `value`: `T`  }\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `string`, `any`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<\{ `isError`: `boolean` ; `value`: `T`  }\>

#### Defined in

[index.ts:129](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L129)

___

### errorMapTo

▸ **errorMapTo**\<`E`, `E2`, `D`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `E` |
| `E2` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`error`: `E`, `index`: `number`, `data`: `D`) => `E2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `E`, `D`\>

#### Defined in

[index.ts:275](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L275)

___

### everyCharUntil

▸ **everyCharUntil**(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`, `string`, `any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `string`, `any`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`, `string`, `any`\>

#### Defined in

[index.ts:706](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L706)

___

### everythingUntil

▸ **everythingUntil**(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`number`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `string`, `any`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`number`[]\>

#### Defined in

[index.ts:671](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L671)

___

### exactly

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``1`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`]\>

#### Defined in

[index.ts:182](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L182)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``2`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`]\>

#### Defined in

[index.ts:183](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L183)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``3`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`]\>

#### Defined in

[index.ts:184](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L184)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``4`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:185](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L185)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``5`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:186](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L186)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``6`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:187](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L187)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``7`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:188](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L188)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``8`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:189](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L189)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``9`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:190](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L190)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``10`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:191](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L191)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``11`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:192](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L192)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``12`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:193](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L193)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``13`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:194](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L194)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``14`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:195](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L195)

▸ **exactly**\<`T`, `N`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | extends ``15`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `N` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`, `T`]\>

#### Defined in

[index.ts:196](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L196)

▸ **exactly**\<`T`\>(`n`): (`p`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[]\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

`fn`

▸ (`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[]\>

#### Defined in

[index.ts:197](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L197)

___

### fail

▸ **fail**\<`E`, `D`\>(`errorMessage`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `errorMessage` | `E` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `E`, `D`\>

#### Defined in

[index.ts:118](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L118)

___

### getCharacterLength

▸ **getCharacterLength**(`str`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`number`

#### Defined in

[unicode.ts:43](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/unicode.ts#L43)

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

[unicode.ts:27](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/unicode.ts#L27)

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

[unicode.ts:19](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/unicode.ts#L19)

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

[unicode.ts:36](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/unicode.ts#L36)

___

### lookAhead

▸ **lookAhead**\<`T`, `E`, `D`\>(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Defined in

[index.ts:756](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L756)

___

### many

▸ **many**\<`T`\>(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[], `string`, `any`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `string`, `any`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[], `string`, `any`\>

#### Defined in

[index.ts:225](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L225)

___

### many1

▸ **many1**\<`T`\>(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[], `string`, `any`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `string`, `any`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[], `string`, `any`\>

#### Defined in

[index.ts:252](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L252)

___

### mapData

▸ **mapData**\<`T`, `E`, `D2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D2`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`data`: `any`) => `D2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D2`\>

#### Defined in

[index.ts:30](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L30)

___

### mapTo

▸ **mapTo**\<`T`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`x`: `any`) => `T` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`\>

#### Defined in

[index.ts:267](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L267)

___

### namedSequenceOf

▸ **namedSequenceOf**(`pairedParsers`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `pairedParsers` | [`string`, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `string`, `any`\>][] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`[]\>

#### Defined in

[index.ts:501](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L501)

___

### parse

▸ **parse**\<`T`, `E`, `D`\>(`parser`): (`target`: [`InputType`](../wiki/@ralphschuler.parser-combinator#inputtype)) => [`ResultType`](../wiki/@ralphschuler.parser-combinator#resulttype)\<`T`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\> |

#### Returns

`fn`

▸ (`target`): [`ResultType`](../wiki/@ralphschuler.parser-combinator#resulttype)\<`T`, `E`, `D`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`InputType`](../wiki/@ralphschuler.parser-combinator#inputtype) |

##### Returns

[`ResultType`](../wiki/@ralphschuler.parser-combinator#resulttype)\<`T`, `E`, `D`\>

#### Defined in

[index.ts:102](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L102)

___

### pipeParsers

▸ **pipeParsers**\<`A`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Type parameters

| Name |
| :------ |
| `A` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`\>

#### Defined in

[index.ts:45](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L45)

▸ **pipeParsers**\<`A`, `B`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`\>

#### Defined in

[index.ts:46](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L46)

▸ **pipeParsers**\<`A`, `B`, `C`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`\>

#### Defined in

[index.ts:47](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L47)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`\>

#### Defined in

[index.ts:48](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L48)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`\>

#### Defined in

[index.ts:49](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L49)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`\>

#### Defined in

[index.ts:50](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L50)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`\>

#### Defined in

[index.ts:51](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L51)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`\>

#### Defined in

[index.ts:52](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L52)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`I`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`I`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`I`\>

#### Defined in

[index.ts:53](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L53)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`J`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`J`\>

#### Defined in

[index.ts:54](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L54)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`K`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`K`\>

#### Defined in

[index.ts:55](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L55)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`L`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`L`\>

#### Defined in

[index.ts:56](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L56)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`M`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`M`\>

#### Defined in

[index.ts:57](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L57)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`N`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |
| `N` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`N`\>

#### Defined in

[index.ts:58](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L58)

▸ **pipeParsers**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`, `O`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`O`\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |
| `N` |
| `O` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`O`\>

#### Defined in

[index.ts:59](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L59)

▸ **pipeParsers**(`parsers`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `parsers` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `string`, `any`\>[] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`\>

#### Defined in

[index.ts:60](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L60)

___

### possibly

▸ **possibly**\<`T`, `E`, `D`\>(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T` \| ``null``, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T` \| ``null``, `E`, `D`\>

#### Defined in

[index.ts:767](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L767)

___

### recursiveParser

▸ **recursiveParser**\<`T`, `E`, `D`\>(`parserThunk`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parserThunk` | () => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Defined in

[index.ts:831](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L831)

___

### regex

▸ **regex**(`re`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `re` | `RegExp` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Defined in

[index.ts:377](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L377)

___

### sepBy

▸ **sepBy**\<`S`, `T`, `E`, `D`\>(`sepParser`): (`valueParser`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[]\>

#### Type parameters

| Name |
| :------ |
| `S` |
| `T` |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `sepParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`S`, `E`, `D`\> |

#### Returns

`fn`

▸ (`valueParser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `valueParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[]\>

#### Defined in

[index.ts:563](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L563)

___

### sepBy1

▸ **sepBy1**\<`S`, `T`\>(`sepParser`): (`valueParser`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `string`, `any`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[], `string`, `any`\>

#### Type parameters

| Name |
| :------ |
| `S` |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `sepParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`S`, `string`, `any`\> |

#### Returns

`fn`

▸ (`valueParser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[], `string`, `any`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `valueParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `string`, `any`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`[], `string`, `any`\>

#### Defined in

[index.ts:604](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L604)

___

### sequenceOf

▸ **sequenceOf**\<`A`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`]\>

#### Type parameters

| Name |
| :------ |
| `A` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`]\>

#### Defined in

[index.ts:523](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L523)

▸ **sequenceOf**\<`A`, `B`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`]\>

#### Defined in

[index.ts:524](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L524)

▸ **sequenceOf**\<`A`, `B`, `C`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`]\>

#### Defined in

[index.ts:525](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L525)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`]\>

#### Defined in

[index.ts:526](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L526)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`]\>

#### Defined in

[index.ts:527](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L527)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`]\>

#### Defined in

[index.ts:528](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L528)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`]\>

#### Defined in

[index.ts:529](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L529)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`]\>

#### Defined in

[index.ts:530](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L530)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`H`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`I`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`]\>

#### Defined in

[index.ts:531](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L531)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`]\>

#### Defined in

[index.ts:532](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L532)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`]\>

#### Defined in

[index.ts:533](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L533)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`]\>

#### Defined in

[index.ts:534](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L534)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`]\>

#### Defined in

[index.ts:535](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L535)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |
| `N` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`]\>

#### Defined in

[index.ts:536](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L536)

▸ **sequenceOf**\<`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`, `O`\>(`«destructured»`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`, `O`]\>

#### Type parameters

| Name |
| :------ |
| `A` |
| `B` |
| `C` |
| `D` |
| `E` |
| `F` |
| `G` |
| `H` |
| `I` |
| `J` |
| `K` |
| `L` |
| `M` |
| `N` |
| `O` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | [[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`A`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`B`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`C`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`D`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`E`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`F`, `string`, `any`\>, [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`G`, `string`, `any`\>] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<[`A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `I`, `J`, `K`, `L`, `M`, `N`, `O`]\>

#### Defined in

[index.ts:537](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L537)

▸ **sequenceOf**(`parsers`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `parsers` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `string`, `any`\>[] |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`[]\>

#### Defined in

[index.ts:538](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L538)

___

### setData

▸ **setData**\<`T`, `E`, `D2`\>(`data`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D2`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `D2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D2`\>

#### Defined in

[index.ts:22](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L22)

___

### skip

▸ **skip**\<`E`, `D`\>(`parser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<``null``, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`any`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<``null``, `E`, `D`\>

#### Defined in

[index.ts:777](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L777)

___

### str

▸ **str**(`s`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `s` | `string` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`string`\>

#### Defined in

[index.ts:346](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L346)

___

### succeedWith

▸ **succeedWith**\<`T`, `E`, `D`\>(`x`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `E` | `any` |
| `D` | ``null`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `T` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Defined in

[parser.ts:256](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/parser.ts#L256)

___

### takeLeft

▸ **takeLeft**\<`L`, `R`\>(`leftParser`): (`rightParser`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`R`, `string`, `any`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`undefined` \| `L`, `string`, `any`\>

#### Type parameters

| Name |
| :------ |
| `L` |
| `R` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `leftParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`L`, `string`, `any`\> |

#### Returns

`fn`

▸ (`rightParser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`undefined` \| `L`, `string`, `any`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `rightParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`R`, `string`, `any`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`undefined` \| `L`, `string`, `any`\>

#### Defined in

[index.ts:845](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L845)

___

### takeRight

▸ **takeRight**\<`L`, `R`\>(`leftParser`): (`rightParser`: [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`R`, `string`, `any`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`R`, `string`, `any`\>

#### Type parameters

| Name |
| :------ |
| `L` |
| `R` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `leftParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`L`, `string`, `any`\> |

#### Returns

`fn`

▸ (`rightParser`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`R`, `string`, `any`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `rightParser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`R`, `string`, `any`\> |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`R`, `string`, `any`\>

#### Defined in

[index.ts:838](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L838)

___

### tapParser

▸ **tapParser**\<`T`, `E`, `D`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`state`: [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E`, `D`\>) => `void` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Defined in

[index.ts:94](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L94)

___

### toPromise

▸ **toPromise**\<`T`, `E`, `D`\>(`result`): `Promise`\<`Awaited`\<`T`\>\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`ResultType`](../wiki/@ralphschuler.parser-combinator#resulttype)\<`T`, `E`, `D`\> |

#### Returns

`Promise`\<`Awaited`\<`T`\>\>

#### Defined in

[index.ts:852](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L852)

___

### toValue

▸ **toValue**\<`T`, `E`, `D`\>(`result`): `T`

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`ResultType`](../wiki/@ralphschuler.parser-combinator#resulttype)\<`T`, `E`, `D`\> |

#### Returns

`T`

#### Defined in

[index.ts:863](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L863)

___

### updateData

▸ **updateData**\<`T`, `E`, `D`, `D2`\>(`state`, `data`): [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E`, `D2`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |
| `D2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E`, `D`\> |
| `data` | `D2` |

#### Returns

[`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E`, `D2`\>

#### Defined in

[parser.ts:47](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/parser.ts#L47)

___

### updateError

▸ **updateError**\<`T`, `E`, `D`, `E2`\>(`state`, `error`): [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E2`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |
| `E2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E`, `D`\> |
| `error` | `E2` |

#### Returns

[`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E2`, `D`\>

#### Defined in

[parser.ts:41](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/parser.ts#L41)

___

### updateParserState

▸ **updateParserState**\<`T`, `E`, `D`, `T2`\>(`state`, `result`, `index`): [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E`, `D`\> |
| `result` | `T2` |
| `index` | `number` |

#### Returns

[`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T2`, `E`, `D`\>

#### Defined in

[parser.ts:50](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/parser.ts#L50)

___

### updateResult

▸ **updateResult**\<`T`, `E`, `D`, `T2`\>(`state`, `result`): [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `state` | [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E`, `D`\> |
| `result` | `T2` |

#### Returns

[`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T2`, `E`, `D`\>

#### Defined in

[parser.ts:44](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/parser.ts#L44)

___

### withData

▸ **withData**\<`T`, `E`, `D`\>(`parser`): (`data`: `D`) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parser` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `any`\> |

#### Returns

`fn`

▸ (`data`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `D` |

##### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Defined in

[index.ts:38](https://github.com/ralphschuler/ts-libs/blob/19a1b60/packages/parser-combinator/src/index.ts#L38)
