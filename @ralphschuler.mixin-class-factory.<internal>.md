# Module: \<internal\>

## Table of contents

### Type Aliases

- [ExtractConfig](../wiki/@ralphschuler.mixin-class-factory.%3Cinternal%3E#extractconfig)
- [UnifiedConfig](../wiki/@ralphschuler.mixin-class-factory.%3Cinternal%3E#unifiedconfig)

## Type Aliases

### ExtractConfig

Ƭ **ExtractConfig**\<`T`\>: `T` extends (`config`: infer Config) => `any` ? `Config` : `never`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[index.ts:50](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/mixin-class-factory/src/index.ts#L50)

___

### UnifiedConfig

Ƭ **UnifiedConfig**\<`T`\>: \{ [K in keyof T]: ExtractConfig\<T[K]\> }[`number`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `any`[] |

#### Defined in

[index.ts:53](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/mixin-class-factory/src/index.ts#L53)
