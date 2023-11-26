# Class: Parser\<T, E, D\>

[@ralphschuler/parser-combinator](../wiki/@ralphschuler.parser-combinator).[parser](../wiki/@ralphschuler.parser-combinator.parser).Parser

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `E` | `string` |
| `D` | `any` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.parser-combinator.parser.Parser#constructor)

### Properties

- [p](../wiki/@ralphschuler.parser-combinator.parser.Parser#p)

### Methods

- [ap](../wiki/@ralphschuler.parser-combinator.parser.Parser#ap)
- [chain](../wiki/@ralphschuler.parser-combinator.parser.Parser#chain)
- [chainFromData](../wiki/@ralphschuler.parser-combinator.parser.Parser#chainfromdata)
- [errorChain](../wiki/@ralphschuler.parser-combinator.parser.Parser#errorchain)
- [errorMap](../wiki/@ralphschuler.parser-combinator.parser.Parser#errormap)
- [fork](../wiki/@ralphschuler.parser-combinator.parser.Parser#fork)
- [map](../wiki/@ralphschuler.parser-combinator.parser.Parser#map)
- [mapData](../wiki/@ralphschuler.parser-combinator.parser.Parser#mapdata)
- [mapFromData](../wiki/@ralphschuler.parser-combinator.parser.Parser#mapfromdata)
- [run](../wiki/@ralphschuler.parser-combinator.parser.Parser#run)
- [of](../wiki/@ralphschuler.parser-combinator.parser.Parser#of)

## Constructors

### constructor

• **new Parser**\<`T`, `E`, `D`\>(`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T`, `E`, `D`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `E` | `string` |
| `D` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `p` | [`StateTransformerFunction`](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E#statetransformerfunction)\<`T`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:92](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L92)

## Properties

### p

• **p**: [`StateTransformerFunction`](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E#statetransformerfunction)\<`T`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:90](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L90)

## Methods

### ap

▸ **ap**\<`T2`\>(`parserOfFunction`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parserOfFunction` | [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<(`x`: `T`) => `T2`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:158](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L158)

___

### chain

▸ **chain**\<`T2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`x?`: `T`) => [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:146](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L146)

___

### chainFromData

▸ **chainFromData**\<`T2`, `E2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E2`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |
| `E2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`data`: \{ `data`: `D` ; `result`: `T`  }) => [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E2`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E2`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:233](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L233)

___

### errorChain

▸ **errorChain**\<`T2`, `E2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E2`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |
| `E2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`error`: [`Err`](../wiki/@ralphschuler.parser-combinator.parser#err)\<`E`, `D`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E2`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E2`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:195](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L195)

___

### errorMap

▸ **errorMap**\<`E2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T`, `E2`, `D`\>

#### Type parameters

| Name |
| :------ |
| `E2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`error`: [`Err`](../wiki/@ralphschuler.parser-combinator.parser#err)\<`E`, `D`\>) => `E2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T`, `E2`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:174](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L174)

___

### fork

▸ **fork**\<`F`\>(`target`, `errorFn`, `successFn`): `F`

#### Type parameters

| Name |
| :------ |
| `F` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`InputType`](../wiki/@ralphschuler.parser-combinator.inputTypes#inputtype) |
| `errorFn` | (`errorMsg`: `E`, `parsingState`: [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D`\>) => `F` |
| `successFn` | (`result`: `T`, `parsingState`: [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D`\>) => `F` |

#### Returns

`F`

#### Defined in

[packages/parser-combinator/src/parser.ts:120](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L120)

___

### map

▸ **map**\<`T2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`x`: `T`) => `T2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:134](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L134)

___

### mapData

▸ **mapData**\<`D2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T`, `E`, `D2`\>

#### Type parameters

| Name |
| :------ |
| `D2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`data`: `D`) => `D2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T`, `E`, `D2`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:247](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L247)

___

### mapFromData

▸ **mapFromData**\<`T2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`data`: [`Ok`](../wiki/@ralphschuler.parser-combinator.parser#ok)\<`T`, `D`\>) => `T2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T2`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:213](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L213)

___

### run

▸ **run**(`target`): [`ResultType`](../wiki/@ralphschuler.parser-combinator.parser#resulttype)\<`T`, `E`, `D`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`InputType`](../wiki/@ralphschuler.parser-combinator.inputTypes#inputtype) |

#### Returns

[`ResultType`](../wiki/@ralphschuler.parser-combinator.parser#resulttype)\<`T`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:97](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L97)

___

### of

▸ **of**\<`T`, `E`, `D`\>(`x`): [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T`, `E`, `D`\>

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

[`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`T`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:256](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L256)
