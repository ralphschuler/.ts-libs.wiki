# Interface: MIDIAccess

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MIDIAccess

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIAccess)

## Hierarchy

- `EventTarget`

  ↳ **`MIDIAccess`**

## Table of contents

### Properties

- [inputs](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIAccess#inputs)
- [onstatechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIAccess#onstatechange)
- [outputs](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIAccess#outputs)
- [sysexEnabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIAccess#sysexenabled)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIAccess#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIAccess#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIAccess#removeeventlistener)

## Properties

### inputs

• `Readonly` **inputs**: [`MIDIInputMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiinputmap)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIAccess/inputs)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14611

___

### onstatechange

• **onstatechange**: ``null`` \| (`this`: [`MIDIAccess`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiaccess), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIAccess/statechange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14613

___

### outputs

• `Readonly` **outputs**: [`MIDIOutputMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midioutputmap)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIAccess/outputs)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14615

___

### sysexEnabled

• `Readonly` **sysexEnabled**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIAccess/sysexEnabled)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14617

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
| `listener` | (`this`: [`MIDIAccess`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiaccess), `ev`: [`MIDIAccessEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIAccessEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14618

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

node_modules/typescript/lib/lib.dom.d.ts:14619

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
| `listener` | (`this`: [`MIDIAccess`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiaccess), `ev`: [`MIDIAccessEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIAccessEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14620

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

node_modules/typescript/lib/lib.dom.d.ts:14621
