# Module: @ralphschuler/mixin-class-factory

## Table of contents

### Modules

- [\<internal\>](../wiki/@ralphschuler.mixin-class-factory.%3Cinternal%3E)

### Functions

- [ConfigProperty](../wiki/@ralphschuler.mixin-class-factory#configproperty)
- [InterfaceMethod](../wiki/@ralphschuler.mixin-class-factory#interfacemethod)
- [createClass](../wiki/@ralphschuler.mixin-class-factory#createclass)

## Functions

### ConfigProperty

▸ **ConfigProperty**(`type`, `defaultValue`): (`target`: `any`, `propertyKey`: `any`) => `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `defaultValue` | `any` |

#### Returns

`fn`

▸ (`target`, `propertyKey`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `propertyKey` | `any` |

##### Returns

`void`

#### Defined in

[index.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/mixin-class-factory/src/index.ts#L6)

___

### InterfaceMethod

▸ **InterfaceMethod**(): (`target`: `any`, `propertyKey`: `any`) => `void`

#### Returns

`fn`

▸ (`target`, `propertyKey`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `propertyKey` | `any` |

##### Returns

`void`

#### Defined in

[index.ts:16](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/mixin-class-factory/src/index.ts#L16)

___

### createClass

▸ **createClass**\<`T`\>(`...mixins`): `Promise`\<(`config`: [`UnifiedConfig`](../wiki/@ralphschuler.mixin-class-factory.%3Cinternal%3E#unifiedconfig)\<`T`\>) => `any`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends (`config`: `any`) => `any`[] |

#### Parameters

| Name | Type |
| :------ | :------ |
| `...mixins` | `T` |

#### Returns

`Promise`\<(`config`: [`UnifiedConfig`](../wiki/@ralphschuler.mixin-class-factory.%3Cinternal%3E#unifiedconfig)\<`T`\>) => `any`\>

#### Defined in

[index.ts:57](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/mixin-class-factory/src/index.ts#L57)
