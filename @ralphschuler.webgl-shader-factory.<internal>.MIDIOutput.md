# Interface: MIDIOutput

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MIDIOutput

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIOutput)

## Hierarchy

- [`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport)

  ↳ **`MIDIOutput`**

## Table of contents

### Properties

- [connection](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#connection)
- [id](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#id)
- [manufacturer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#manufacturer)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#name)
- [onstatechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#onstatechange)
- [state](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#state)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#type)
- [version](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#version)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#addeventlistener)
- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#close)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#dispatchevent)
- [open](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#open)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#removeeventlistener)
- [send](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOutput#send)

## Properties

### connection

• `Readonly` **connection**: [`MIDIPortConnectionState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiportconnectionstate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/connection)

#### Inherited from

MIDIPort.connection

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14740

___

### id

• `Readonly` **id**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/id)

#### Inherited from

MIDIPort.id

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14742

___

### manufacturer

• `Readonly` **manufacturer**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/manufacturer)

#### Inherited from

MIDIPort.manufacturer

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14744

___

### name

• `Readonly` **name**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/name)

#### Inherited from

MIDIPort.name

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14746

___

### onstatechange

• **onstatechange**: ``null`` \| (`this`: [`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/statechange_event)

#### Inherited from

MIDIPort.onstatechange

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14748

___

### state

• `Readonly` **state**: [`MIDIPortDeviceState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiportdevicestate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/state)

#### Inherited from

MIDIPort.state

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14750

___

### type

• `Readonly` **type**: [`MIDIPortType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiporttype)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/type)

#### Inherited from

MIDIPort.type

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14752

___

### version

• `Readonly` **version**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/version)

#### Inherited from

MIDIPort.version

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
| `listener` | (`this`: [`MIDIOutput`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midioutput), `ev`: [`MIDIPortEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPortEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

MIDIPort.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14704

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

MIDIPort.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14705

___

### close

▸ **close**(): `Promise`\<[`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/close)

#### Returns

`Promise`\<[`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport)\>

#### Inherited from

MIDIPort.close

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

MIDIPort.dispatchEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8217

___

### open

▸ **open**(): `Promise`\<[`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIPort/open)

#### Returns

`Promise`\<[`MIDIPort`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiport)\>

#### Inherited from

MIDIPort.open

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
| `listener` | (`this`: [`MIDIOutput`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midioutput), `ev`: [`MIDIPortEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIPortEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

MIDIPort.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14706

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

MIDIPort.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14707

___

### send

▸ **send**(`data`, `timestamp?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MIDIOutput/send)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `number`[] |
| `timestamp?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14703
