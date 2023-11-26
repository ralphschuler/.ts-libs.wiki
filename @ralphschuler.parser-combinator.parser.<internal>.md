# Module: \<internal\>

## Table of contents

### Interfaces

- [Iterator](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E.Iterator)
- [IteratorReturnResult](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E.IteratorReturnResult)
- [IteratorYieldResult](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E.IteratorYieldResult)

### Type Aliases

- [IteratorResult](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E#iteratorresult)
- [StateTransformerFunction](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E#statetransformerfunction)

## Type Aliases

### IteratorResult

Ƭ **IteratorResult**\<`T`, `TReturn`\>: [`IteratorYieldResult`](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E.IteratorYieldResult)\<`T`\> \| [`IteratorReturnResult`](../wiki/@ralphschuler.parser-combinator.parser.%3Cinternal%3E.IteratorReturnResult)\<`TReturn`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `TReturn` | `any` |

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:39

___

### StateTransformerFunction

Ƭ **StateTransformerFunction**\<`T`, `E`, `D`\>: (`state`: [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`any`, `any`, `any`\>) => [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `E` | `any` |
| `D` | `any` |

#### Type declaration

▸ (`state`): [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `state` | [`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`any`, `any`, `any`\> |

##### Returns

[`ParserState`](../wiki/@ralphschuler.parser-combinator.parser#parserstate)\<`T`, `E`, `D`\>

#### Defined in

[packages/parser-combinator/src/parser.ts:57](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/parser.ts#L57)
