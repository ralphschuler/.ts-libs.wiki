# Module: \<internal\>

## Table of contents

### Type Aliases

- [Awaited](../wiki/@ralphschuler.parser-combinator.index.%3Cinternal%3E#awaited)
- [ParserFn](../wiki/@ralphschuler.parser-combinator.index.%3Cinternal%3E#parserfn)

## Type Aliases

### Awaited

Ƭ **Awaited**\<`T`\>: `T` extends ``null`` \| `undefined` ? `T` : `T` extends `object` & \{ `then`: (`onfulfilled`: `F`, ...`args`: `_`) => `any`  } ? `F` extends (`value`: infer V, ...`args`: infer \_) => `any` ? [`Awaited`](../wiki/@ralphschuler.parser-combinator.index.%3Cinternal%3E#awaited)\<`V`\> : `never` : `T`

Recursively unwraps the "awaited type" of a type. Non-promise "thenables" should resolve to `never`. This emulates the behavior of `await`.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1562

___

### ParserFn

Ƭ **ParserFn**\<`T`\>: (`_yield`: \<K\>(`parser`: [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`K`\>) => `K`) => `T`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Type declaration

▸ (`_yield`): `T`

##### Parameters

| Name | Type |
| :------ | :------ |
| `_yield` | \<K\>(`parser`: [`Parser`](../wiki/@ralphschuler.parser-combinator.parser.Parser)\<`K`\>) => `K` |

##### Returns

`T`

#### Defined in

[packages/parser-combinator/src/index.ts:145](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/parser-combinator/src/index.ts#L145)
