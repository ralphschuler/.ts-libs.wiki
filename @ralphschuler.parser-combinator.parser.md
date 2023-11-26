# Module: parser

## Table of contents

### Modules

- [\<internal\>](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E)

### Classes

- [Parser](../wiki/@ralphschuler.parser-combinator.parser.Parser)

### Type Aliases

- [Err](../wiki/@ralphschuler.parser-combinator.parser#err)
- [FnReturingParserIterator](../wiki/@ralphschuler.parser-combinator.parser#fnreturingparseriterator)
- [InternalResultType](../wiki/@ralphschuler.parser-combinator.parser#internalresulttype)
- [Ok](../wiki/@ralphschuler.parser-combinator.parser#ok)
- [ParserState](../wiki/@ralphschuler.parser-combinator.parser#parserstate)
- [ResultType](../wiki/@ralphschuler.parser-combinator.parser#resulttype)

### Functions

- [updateData](../wiki/@ralphschuler.parser-combinator.parser#updatedata)
- [updateError](../wiki/@ralphschuler.parser-combinator.parser#updateerror)
- [updateParserState](../wiki/@ralphschuler.parser-combinator.parser#updateparserstate)
- [updateResult](../wiki/@ralphschuler.parser-combinator.parser#updateresult)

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

[packages/parser-combinator/src/parser.ts:75](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L75)

___

### FnReturingParserIterator

Ƭ **FnReturingParserIterator**\<`T`\>: () => [`Iterator`](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E.Iterator)\<[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`any`\>, `T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

▸ (): [`Iterator`](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E.Iterator)\<[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`any`\>, `T`\>

##### Returns

[`Iterator`](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E.Iterator)\<[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`any`\>, `T`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:58](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L58)

___

### InternalResultType

Ƭ **InternalResultType**\<`T`, `E`, `D`\>: `Object`

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `data` | `D` |
| `error` | `E` |
| `index` | `number` |
| `isError` | `boolean` |
| `result` | `T` |

#### Defined in

[packages/parser-combinator/src/parser.ts:65](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L65)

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

[packages/parser-combinator/src/parser.ts:82](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L82)

___

### ParserState

Ƭ **ParserState**\<`T`, `E`, `D`\>: \{ `dataView`: `DataView` ; `inputType`: [`InputType`](../wiki/@ralphschuler.parser-combinator.inputTypes#inputtype)  } & [`InternalResultType`](../wiki/@ralphschuler.parser-combinator.parser#internalresulttype)\<`T`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Defined in

[packages/parser-combinator/src/parser.ts:60](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L60)

___

### ResultType

Ƭ **ResultType**\<`T`, `E`, `D`\>: [`Err`](../wiki/@ralphschuler.parser-combinator.parser#err)\<`E`, `D`\> \| [`Ok`](../wiki/@ralphschuler.parser-combinator.parser#ok)\<`T`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T` |
| `E` |
| `D` |

#### Defined in

[packages/parser-combinator/src/parser.ts:73](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L73)

## Functions

### updateData

▸ **updateData**\<`T`, `E`, `D`, `D2`\>(`state`, `data`): [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D2`\>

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
| `state` | [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D`\> |
| `data` | `D2` |

#### Returns

[`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D2`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:47](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L47)

___

### updateError

▸ **updateError**\<`T`, `E`, `D`, `E2`\>(`state`, `error`): [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E2`, `D`\>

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
| `state` | [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D`\> |
| `error` | `E2` |

#### Returns

[`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E2`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:41](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L41)

___

### updateParserState

▸ **updateParserState**\<`T`, `E`, `D`, `T2`\>(`state`, `result`, `index`): [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T2`, `E`, `D`\>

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
| `state` | [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D`\> |
| `result` | `T2` |
| `index` | `number` |

#### Returns

[`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T2`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:50](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L50)

___

### updateResult

▸ **updateResult**\<`T`, `E`, `D`, `T2`\>(`state`, `result`): [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T2`, `E`, `D`\>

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
| `state` | [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D`\> |
| `result` | `T2` |

#### Returns

[`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T2`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:44](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L44)
