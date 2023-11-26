# Class: ProgressAnimation

[@ralphschuler/logger](../wiki/@ralphschuler.logger).[animations/ProgressAnimation](../wiki/@ralphschuler.logger.animations.ProgressAnimation).ProgressAnimation

## Hierarchy

- [`BaseAnimation`](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation)

  ↳ **`ProgressAnimation`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#constructor)

### Properties

- [currentFrameIndex](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#currentframeindex)
- [frameDelay](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#framedelay)
- [frames](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#frames)
- [interval](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#interval)
- [isAnimating](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#isanimating)
- [message](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#message)
- [proxy](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#proxy)

### Methods

- [clearCurrentLine](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#clearcurrentline)
- [moveToNextFrame](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#movetonextframe)
- [printCurrentFrame](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#printcurrentframe)
- [setMessage](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#setmessage)
- [start](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#start)
- [stop](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation#stop)

## Constructors

### constructor

• **new ProgressAnimation**(): [`ProgressAnimation`](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation)

#### Returns

[`ProgressAnimation`](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation)

#### Overrides

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[constructor](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#constructor)

#### Defined in

[packages/logger/src/animations/ProgressAnimation.ts:5](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressAnimation.ts#L5)

## Properties

### currentFrameIndex

• `Protected` **currentFrameIndex**: `number` = `0`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[currentFrameIndex](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#currentframeindex)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:5](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L5)

___

### frameDelay

• `Protected` **frameDelay**: `number`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[frameDelay](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#framedelay)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L8)

___

### frames

• `Protected` **frames**: `string`[]

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[frames](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#frames)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L4)

___

### interval

• `Protected` **interval**: ``null`` \| [`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout) = `null`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[interval](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#interval)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L6)

___

### isAnimating

• `Protected` **isAnimating**: `boolean` = `false`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[isAnimating](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#isanimating)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:7](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L7)

___

### message

• `Protected` **message**: `string`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[message](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#message)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L10)

___

### proxy

• `Protected` **proxy**: [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[proxy](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#proxy)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L9)

## Methods

### clearCurrentLine

▸ **clearCurrentLine**(): `void`

#### Returns

`void`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[clearCurrentLine](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#clearcurrentline)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:27](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L27)

___

### moveToNextFrame

▸ **moveToNextFrame**(): `void`

#### Returns

`void`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[moveToNextFrame](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#movetonextframe)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:39](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L39)

___

### printCurrentFrame

▸ **printCurrentFrame**(): `void`

#### Returns

`void`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[printCurrentFrame](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#printcurrentframe)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:32](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L32)

___

### setMessage

▸ **setMessage**(`message`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

`void`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[setMessage](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#setmessage)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:23](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L23)

___

### start

▸ **start**(`message?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |

#### Returns

`void`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[start](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#start)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:43](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L43)

___

### stop

▸ **stop**(`message?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `message?` | `string` |

#### Returns

`void`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[stop](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#stop)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:58](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L58)
