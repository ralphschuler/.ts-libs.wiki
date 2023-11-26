# Class: Neuron\<T\>

[@ralphschuler/neuronal-network](../wiki/@ralphschuler.neuronal-network).Neuron

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.neuronal-network.Neuron#constructor)

### Properties

- [bias](../wiki/@ralphschuler.neuronal-network.Neuron#bias)
- [incomingConnections](../wiki/@ralphschuler.neuronal-network.Neuron#incomingconnections)
- [outgoingConnections](../wiki/@ralphschuler.neuronal-network.Neuron#outgoingconnections)

### Methods

- [activate](../wiki/@ralphschuler.neuronal-network.Neuron#activate)
- [connect](../wiki/@ralphschuler.neuronal-network.Neuron#connect)
- [propagate](../wiki/@ralphschuler.neuronal-network.Neuron#propagate)
- [toObject](../wiki/@ralphschuler.neuronal-network.Neuron#toobject)

## Constructors

### constructor

• **new Neuron**\<`T`\>(`bias`): [`Neuron`](../wiki/@ralphschuler.neuronal-network.Neuron)\<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `bias` | `number` |

#### Returns

[`Neuron`](../wiki/@ralphschuler.neuronal-network.Neuron)\<`T`\>

#### Defined in

[index.ts:11](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/neuronal-network/src/index.ts#L11)

## Properties

### bias

• `Private` **bias**: `number`

#### Defined in

[index.ts:9](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/neuronal-network/src/index.ts#L9)

___

### incomingConnections

• `Private` **incomingConnections**: [`Connection`](../wiki/@ralphschuler.neuronal-network.Connection)\<`T`\>[] = `[]`

#### Defined in

[index.ts:7](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/neuronal-network/src/index.ts#L7)

___

### outgoingConnections

• `Private` **outgoingConnections**: [`Connection`](../wiki/@ralphschuler.neuronal-network.Connection)\<`T`\>[] = `[]`

#### Defined in

[index.ts:8](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/neuronal-network/src/index.ts#L8)

## Methods

### activate

▸ **activate**(`input`): `T`

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `T` |

#### Returns

`T`

#### Defined in

[index.ts:20](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/neuronal-network/src/index.ts#L20)

___

### connect

▸ **connect**(`neuron`, `weight`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `neuron` | [`Neuron`](../wiki/@ralphschuler.neuronal-network.Neuron)\<`T`\> |
| `weight` | `number` |

#### Returns

`void`

#### Defined in

[index.ts:15](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/neuronal-network/src/index.ts#L15)

___

### propagate

▸ **propagate**(`error`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `error` | `T` |

#### Returns

`void`

#### Defined in

[index.ts:28](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/neuronal-network/src/index.ts#L28)

___

### toObject

▸ **toObject**(): `object`

#### Returns

`object`

#### Defined in

[index.ts:34](https://github.com/ralphschuler/ts-libs/blob/62a394d/packages/neuronal-network/src/index.ts#L34)
