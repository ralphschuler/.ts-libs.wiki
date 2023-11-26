# Class: BaseAnimation

[@ralphschuler/logger](../wiki/@ralphschuler.logger).[animations/BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation).BaseAnimation

## Hierarchy

- **`BaseAnimation`**

  ↳ [`BallonAnimation`](../wiki/@ralphschuler.logger.animations.BallonAnimation.BallonAnimation)

  ↳ [`BombAnimation`](../wiki/@ralphschuler.logger.animations.BombAnimation.BombAnimation)

  ↳ [`BouncingBallAnimation`](../wiki/@ralphschuler.logger.animations.BouncingBallAnimation.BouncingBallAnimation)

  ↳ [`ClockAnimation`](../wiki/@ralphschuler.logger.animations.ClockAnimation.ClockAnimation)

  ↳ [`DotsAnimation`](../wiki/@ralphschuler.logger.animations.DotsAnimation.DotsAnimation)

  ↳ [`HorizontalBarAnimation`](../wiki/@ralphschuler.logger.animations.HorizontalBarAnimation.HorizontalBarAnimation)

  ↳ [`PongAnimation`](../wiki/@ralphschuler.logger.animations.PongAnimation.PongAnimation)

  ↳ [`ProgressAnimation`](../wiki/@ralphschuler.logger.animations.ProgressAnimation.ProgressAnimation)

  ↳ [`ProgressBarAnimation`](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation)

  ↳ [`SpinnerAnimation`](../wiki/@ralphschuler.logger.animations.SpinnerAnimation.SpinnerAnimation)

  ↳ [`VerticalBarAnimation`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.VerticalBarAnimation)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#constructor)

### Properties

- [currentFrameIndex](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#currentframeindex)
- [frameDelay](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#framedelay)
- [frames](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#frames)
- [interval](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#interval)
- [isAnimating](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#isanimating)
- [message](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#message)
- [proxy](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#proxy)

### Methods

- [clearCurrentLine](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#clearcurrentline)
- [moveToNextFrame](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#movetonextframe)
- [printCurrentFrame](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#printcurrentframe)
- [setMessage](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#setmessage)
- [start](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#start)
- [stop](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#stop)

## Constructors

### constructor

• **new BaseAnimation**(`writeFn`, `frames`, `frameDelay?`): [`BaseAnimation`](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation)

#### Parameters

| Name | Type |
| :------ | :------ |
| `writeFn` | (`message`: `string`) => [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage) |
| `frames` | `string`[] |
| `frameDelay?` | `number` |

#### Returns

[`BaseAnimation`](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:12](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L12)

## Properties

### currentFrameIndex

• `Protected` **currentFrameIndex**: `number` = `0`

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:5](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L5)

___

### frameDelay

• `Protected` **frameDelay**: `number`

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L8)

___

### frames

• `Protected` **frames**: `string`[]

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L4)

___

### interval

• `Protected` **interval**: ``null`` \| [`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout) = `null`

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:6](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L6)

___

### isAnimating

• `Protected` **isAnimating**: `boolean` = `false`

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:7](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L7)

___

### message

• `Protected` **message**: `string`

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L10)

___

### proxy

• `Protected` **proxy**: [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L9)

## Methods

### clearCurrentLine

▸ **clearCurrentLine**(): `void`

#### Returns

`void`

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:27](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L27)

___

### moveToNextFrame

▸ **moveToNextFrame**(): `void`

#### Returns

`void`

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:39](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L39)

___

### printCurrentFrame

▸ **printCurrentFrame**(): `void`

#### Returns

`void`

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

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:58](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L58)
