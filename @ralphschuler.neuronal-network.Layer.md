# Class: Layer\<T\>

[@ralphschuler/neuronal-network](../wiki/@ralphschuler.neuronal-network).Layer

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.neuronal-network.Layer#constructor)

### Properties

- [neurons](../wiki/@ralphschuler.neuronal-network.Layer#neurons)

### Methods

- [connect](../wiki/@ralphschuler.neuronal-network.Layer#connect)
- [toObject](../wiki/@ralphschuler.neuronal-network.Layer#toobject)

## Constructors

### constructor

• **new Layer**\<`T`\>(`length`, `createNeuron`): [`Layer`](../wiki/@ralphschuler.neuronal-network.Layer)\<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |
| `createNeuron` | (`bias`: `number`) => [`Neuron`](../wiki/@ralphschuler.neuronal-network.Neuron)\<`T`\> |

#### Returns

[`Layer`](../wiki/@ralphschuler.neuronal-network.Layer)\<`T`\>

#### Defined in

[index.ts:52](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/neuronal-network/src/index.ts#L52)

## Properties

### neurons

• **neurons**: [`Neuron`](../wiki/@ralphschuler.neuronal-network.Neuron)\<`T`\>[] = `[]`

#### Defined in

[index.ts:50](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/neuronal-network/src/index.ts#L50)

## Methods

### connect

▸ **connect**(`layer`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `layer` | [`Layer`](../wiki/@ralphschuler.neuronal-network.Layer)\<`T`\> |

#### Returns

`void`

#### Defined in

[index.ts:58](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/neuronal-network/src/index.ts#L58)

___

### toObject

▸ **toObject**(): `object`

#### Returns

`object`

#### Defined in

[index.ts:66](https://github.com/ralphschuler/ts-libs/blob/b6d3a7c/packages/neuronal-network/src/index.ts#L66)
