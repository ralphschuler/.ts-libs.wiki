# Class: Network\<T\>

[@ralphschuler/neuronal-network](../wiki/@ralphschuler.neuronal-network).Network

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.neuronal-network.Network#constructor)

### Properties

- [hiddenLayers](../wiki/@ralphschuler.neuronal-network.Network#hiddenlayers)
- [inputLayer](../wiki/@ralphschuler.neuronal-network.Network#inputlayer)
- [outputLayer](../wiki/@ralphschuler.neuronal-network.Network#outputlayer)

### Methods

- [activate](../wiki/@ralphschuler.neuronal-network.Network#activate)
- [connect](../wiki/@ralphschuler.neuronal-network.Network#connect)
- [propagate](../wiki/@ralphschuler.neuronal-network.Network#propagate)
- [toObject](../wiki/@ralphschuler.neuronal-network.Network#toobject)
- [train](../wiki/@ralphschuler.neuronal-network.Network#train)

## Constructors

### constructor

• **new Network**\<`T`\>(`inputLayerLength`, `hiddenLayerLengths`, `outputLayerLength`, `createNeuron`): [`Network`](../wiki/@ralphschuler.neuronal-network.Network)\<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `inputLayerLength` | `number` |
| `hiddenLayerLengths` | `number`[] |
| `outputLayerLength` | `number` |
| `createNeuron` | (`bias`: `number`) => [`Neuron`](../wiki/@ralphschuler.neuronal-network.Neuron)\<`T`\> |

#### Returns

[`Network`](../wiki/@ralphschuler.neuronal-network.Network)\<`T`\>

#### Defined in

[index.ts:78](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/neuronal-network/src/index.ts#L78)

## Properties

### hiddenLayers

• `Private` **hiddenLayers**: [`Layer`](../wiki/@ralphschuler.neuronal-network.Layer)\<`T`\>[] = `[]`

#### Defined in

[index.ts:75](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/neuronal-network/src/index.ts#L75)

___

### inputLayer

• `Private` **inputLayer**: [`Layer`](../wiki/@ralphschuler.neuronal-network.Layer)\<`T`\>

#### Defined in

[index.ts:74](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/neuronal-network/src/index.ts#L74)

___

### outputLayer

• `Private` **outputLayer**: [`Layer`](../wiki/@ralphschuler.neuronal-network.Layer)\<`T`\>

#### Defined in

[index.ts:76](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/neuronal-network/src/index.ts#L76)

## Methods

### activate

▸ **activate**(`input`): `T`[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `T`[] |

#### Returns

`T`[]

#### Defined in

[index.ts:99](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/neuronal-network/src/index.ts#L99)

___

### connect

▸ **connect**(): `void`

#### Returns

`void`

#### Defined in

[index.ts:91](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/neuronal-network/src/index.ts#L91)

___

### propagate

▸ **propagate**(`error`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `T`[] |

#### Returns

`void`

#### Defined in

[index.ts:108](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/neuronal-network/src/index.ts#L108)

___

### toObject

▸ **toObject**(): `object`

#### Returns

`object`

#### Defined in

[index.ts:125](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/neuronal-network/src/index.ts#L125)

___

### train

▸ **train**(`input`, `output`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `T`[] |
| `output` | `T`[] |

#### Returns

`void`

#### Defined in

[index.ts:117](https://github.com/ralphschuler/ts-libs/blob/aaca676/packages/neuronal-network/src/index.ts#L117)
