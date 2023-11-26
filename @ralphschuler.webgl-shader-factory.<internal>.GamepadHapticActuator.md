# Interface: GamepadHapticActuator

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).GamepadHapticActuator

This Gamepad API interface represents hardware in the controller designed to provide haptic feedback to the user (if available), most commonly vibration hardware.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/GamepadHapticActuator)

## Table of contents

### Properties

- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GamepadHapticActuator#type)

### Methods

- [playEffect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GamepadHapticActuator#playeffect)
- [reset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GamepadHapticActuator#reset)

## Properties

### type

• `Readonly` **type**: ``"vibration"``

[MDN Reference](https://developer.mozilla.org/docs/Web/API/GamepadHapticActuator/type)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8739

## Methods

### playEffect

▸ **playEffect**(`type`, `params?`): `Promise`\<[`GamepadHapticsResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#gamepadhapticsresult)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | ``"dual-rumble"`` |
| `params?` | [`GamepadEffectParameters`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GamepadEffectParameters) |

#### Returns

`Promise`\<[`GamepadHapticsResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#gamepadhapticsresult)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8740

___

### reset

▸ **reset**(): `Promise`\<[`GamepadHapticsResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#gamepadhapticsresult)\>

#### Returns

`Promise`\<[`GamepadHapticsResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#gamepadhapticsresult)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8741
