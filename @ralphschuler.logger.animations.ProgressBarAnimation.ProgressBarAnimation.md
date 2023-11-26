# Class: ProgressBarAnimation

[@ralphschuler/logger](../wiki/@ralphschuler.logger).[animations/ProgressBarAnimation](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation).ProgressBarAnimation

## Hierarchy

- [`BaseAnimation`](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation)

  ↳ **`ProgressBarAnimation`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#constructor)

### Properties

- [currentFrameIndex](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#currentframeindex)
- [currentStep](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#currentstep)
- [frameDelay](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#framedelay)
- [frames](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#frames)
- [interval](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#interval)
- [isAnimating](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#isanimating)
- [message](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#message)
- [originalMessage](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#originalmessage)
- [proxy](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#proxy)
- [totalSteps](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#totalsteps)

### Methods

- [clearCurrentLine](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#clearcurrentline)
- [generateProgressBarFrames](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#generateprogressbarframes)
- [moveToNextFrame](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#movetonextframe)
- [patchMessage](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#patchmessage)
- [printCurrentFrame](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#printcurrentframe)
- [setMessage](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#setmessage)
- [setProgress](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#setprogress)
- [start](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#start)
- [stop](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation#stop)

## Constructors

### constructor

• **new ProgressBarAnimation**(`totalSteps`): [`ProgressBarAnimation`](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation)

#### Parameters

| Name | Type |
| :------ | :------ |
| `totalSteps` | `number` |

#### Returns

[`ProgressBarAnimation`](../wiki/@ralphschuler.logger.animations.ProgressBarAnimation.ProgressBarAnimation)

#### Overrides

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[constructor](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#constructor)

#### Defined in

[packages/logger/src/animations/ProgressBarAnimation.ts:11](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressBarAnimation.ts#L11)

## Properties

### currentFrameIndex

• `Protected` **currentFrameIndex**: `number` = `0`

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[currentFrameIndex](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#currentframeindex)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:5](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L5)

___

### currentStep

• `Private` **currentStep**: `number` = `0`

#### Defined in

[packages/logger/src/animations/ProgressBarAnimation.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressBarAnimation.ts#L8)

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

### originalMessage

• `Private` **originalMessage**: `string` = `""`

#### Defined in

[packages/logger/src/animations/ProgressBarAnimation.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressBarAnimation.ts#L9)

___

### proxy

• `Protected` **proxy**: [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Inherited from

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[proxy](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#proxy)

#### Defined in

[packages/logger/src/animations/BaseAnimation.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/BaseAnimation.ts#L9)

___

### totalSteps

• `Private` **totalSteps**: `number`

#### Defined in

[packages/logger/src/animations/ProgressBarAnimation.ts:7](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressBarAnimation.ts#L7)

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

### generateProgressBarFrames

▸ **generateProgressBarFrames**(): `string`[]

#### Returns

`string`[]

#### Defined in

[packages/logger/src/animations/ProgressBarAnimation.ts:46](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressBarAnimation.ts#L46)

___

### moveToNextFrame

▸ **moveToNextFrame**(): `void`

#### Returns

`void`

#### Overrides

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[moveToNextFrame](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#movetonextframe)

#### Defined in

[packages/logger/src/animations/ProgressBarAnimation.ts:39](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressBarAnimation.ts#L39)

___

### patchMessage

▸ **patchMessage**(): `void`

#### Returns

`void`

#### Defined in

[packages/logger/src/animations/ProgressBarAnimation.ts:17](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressBarAnimation.ts#L17)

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

#### Overrides

[BaseAnimation](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation).[setMessage](../wiki/@ralphschuler.logger.animations.BaseAnimation.BaseAnimation#setmessage)

#### Defined in

[packages/logger/src/animations/ProgressBarAnimation.ts:34](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressBarAnimation.ts#L34)

___

### setProgress

▸ **setProgress**(`step`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `step` | `number` |

#### Returns

`void`

#### Defined in

[packages/logger/src/animations/ProgressBarAnimation.ts:65](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/animations/ProgressBarAnimation.ts#L65)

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
