# Interface: MIDIPort

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MIDIPort

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort)

## Hierarchy

- `EventTarget`

  ↳ **`MIDIPort`**

## Table of contents

### Properties

- [connection](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#connection)
- [id](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#id)
- [manufacturer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#manufacturer)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#name)
- [onstatechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#onstatechange)
- [state](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#state)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#type)
- [version](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#version)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#addeventlistener)
- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#close)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#dispatchevent)
- [open](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#open)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPort#removeeventlistener)

## Properties

### connection

• `Readonly` **connection**: [`MIDIPortConnectionState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiportconnectionstate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/connection)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14740

___

### id

• `Readonly` **id**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/id)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14742

___

### manufacturer

• `Readonly` **manufacturer**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/manufacturer)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14744

___

### name

• `Readonly` **name**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/name)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14746

___

### onstatechange

• **onstatechange**: ``null`` \| (`this`: [`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/statechange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14748

___

### state

• `Readonly` **state**: [`MIDIPortDeviceState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiportdevicestate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/state)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14750

___

### type

• `Readonly` **type**: [`MIDIPortType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiporttype)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/type)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14752

___

### version

• `Readonly` **version**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/version)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14754

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"statechange"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport), `ev`: [`MIDIPortEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPortEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14759

▸ **addEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14760

___

### close

▸ **close**(): `Promise`\<[`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/close)

#### Returns

`Promise`\<[`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14756

___

### dispatchEvent

▸ **dispatchEvent**(`event`): `boolean`

Dispatches a synthetic event event to target and returns true if either event's cancelable attribute value is false or its preventDefault() method was not invoked, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/dispatchEvent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |

#### Returns

`boolean`

#### Inherited from

EventTarget.dispatchEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8217

___

### open

▸ **open**(): `Promise`\<[`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/open)

#### Returns

`Promise`\<[`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14758

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"statechange"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport), `ev`: [`MIDIPortEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPortEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14761

▸ **removeEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14762
