# Class: Parser\<T, E, D\>

[@ralphschuler/parser-combinator](../wiki/@ralphschuler.parser-combinator).Parser

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `E` | `string` |
| `D` | `any` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.parser-combinator.Parser#constructor)

### Properties

- [p](../wiki/@ralphschuler.parser-combinator.Parser#p)

### Methods

- [ap](../wiki/@ralphschuler.parser-combinator.Parser#ap)
- [chain](../wiki/@ralphschuler.parser-combinator.Parser#chain)
- [chainFromData](../wiki/@ralphschuler.parser-combinator.Parser#chainfromdata)
- [errorChain](../wiki/@ralphschuler.parser-combinator.Parser#errorchain)
- [errorMap](../wiki/@ralphschuler.parser-combinator.Parser#errormap)
- [fork](../wiki/@ralphschuler.parser-combinator.Parser#fork)
- [map](../wiki/@ralphschuler.parser-combinator.Parser#map)
- [mapData](../wiki/@ralphschuler.parser-combinator.Parser#mapdata)
- [mapFromData](../wiki/@ralphschuler.parser-combinator.Parser#mapfromdata)
- [run](../wiki/@ralphschuler.parser-combinator.Parser#run)
- [of](../wiki/@ralphschuler.parser-combinator.Parser#of)

## Constructors

### constructor

• **new Parser**\<`T`, `E`, `D`\>(`p`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `E` | `string` |
| `D` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `p` | `StateTransformerFunction`\<`T`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

#### Defined in

[parser.ts:92](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L92)

## Properties

### p

• **p**: `StateTransformerFunction`\<`T`, `E`, `D`\>

#### Defined in

[parser.ts:90](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L90)

## Methods

### ap

▸ **ap**\<`T2`\>(`parserOfFunction`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `parserOfFunction` | [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<(`x`: `T`) => `T2`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E`, `D`\>

#### Defined in

[parser.ts:158](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L158)

___

### chain

▸ **chain**\<`T2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`x?`: `T`) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E`, `D`\>

#### Defined in

[parser.ts:146](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L146)

___

### chainFromData

▸ **chainFromData**\<`T2`, `E2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E2`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |
| `E2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`data`: \{ `data`: `D` ; `result`: `T`  }) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E2`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E2`, `D`\>

#### Defined in

[parser.ts:233](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L233)

___

### errorChain

▸ **errorChain**\<`T2`, `E2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E2`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |
| `E2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`error`: [`Err`](../wiki/@ralphschuler.parser-combinator#err)\<`E`, `D`\>) => [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E2`, `D`\> |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E2`, `D`\>

#### Defined in

[parser.ts:195](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L195)

___

### errorMap

▸ **errorMap**\<`E2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E2`, `D`\>

#### Type parameters

| Name |
| :------ |
| `E2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`error`: [`Err`](../wiki/@ralphschuler.parser-combinator#err)\<`E`, `D`\>) => `E2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E2`, `D`\>

#### Defined in

[parser.ts:174](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L174)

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
| `target` | [`InputType`](../wiki/@ralphschuler.parser-combinator#inputtype) |
| `errorFn` | (`errorMsg`: `E`, `parsingState`: [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E`, `D`\>) => `F` |
| `successFn` | (`result`: `T`, `parsingState`: [`ParserState`](../wiki/@ralphschuler.parser-combinator#parserstate)\<`T`, `E`, `D`\>) => `F` |

#### Returns

`F`

#### Defined in

[parser.ts:120](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L120)

___

### map

▸ **map**\<`T2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`x`: `T`) => `T2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E`, `D`\>

#### Defined in

[parser.ts:134](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L134)

___

### mapData

▸ **mapData**\<`D2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D2`\>

#### Type parameters

| Name |
| :------ |
| `D2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`data`: `D`) => `D2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D2`\>

#### Defined in

[parser.ts:247](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L247)

___

### mapFromData

▸ **mapFromData**\<`T2`\>(`fn`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E`, `D`\>

#### Type parameters

| Name |
| :------ |
| `T2` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `fn` | (`data`: [`Ok`](../wiki/@ralphschuler.parser-combinator#ok)\<`T`, `D`\>) => `T2` |

#### Returns

[`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T2`, `E`, `D`\>

#### Defined in

[parser.ts:213](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L213)

___

### run

▸ **run**(`target`): [`ResultType`](../wiki/@ralphschuler.parser-combinator#resulttype)\<`T`, `E`, `D`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | [`InputType`](../wiki/@ralphschuler.parser-combinator#inputtype) |

#### Returns

[`ResultType`](../wiki/@ralphschuler.parser-combinator#resulttype)\<`T`, `E`, `D`\>

#### Defined in

[parser.ts:97](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L97)

___

### of

▸ **of**\<`T`, `E`, `D`\>(`x`): [`Parser`](../wiki/@ralphschuler.parser-combinator.Parser)\<`T`, `E`, `D`\>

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

[parser.ts:256](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/parser-combinator/src/parser.ts#L256)
