# Interface: WakeLockSentinel

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).WakeLockSentinel

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WakeLockSentinel)

## Hierarchy

- `EventTarget`

  ↳ **`WakeLockSentinel`**

## Table of contents

### Properties

- [onrelease](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WakeLockSentinel#onrelease)
- [released](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WakeLockSentinel#released)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WakeLockSentinel#type)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WakeLockSentinel#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WakeLockSentinel#dispatchevent)
- [release](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WakeLockSentinel#release)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WakeLockSentinel#removeeventlistener)

## Properties

### onrelease

• **onrelease**: ``null`` \| (`this`: [`WakeLockSentinel`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#wakelocksentinel), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WakeLockSentinel/release_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:23125

___

### released

• `Readonly` **released**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WakeLockSentinel/released)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:23127

___

### type

• `Readonly` **type**: ``"screen"``

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WakeLockSentinel/type)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:23129

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"release"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`WakeLockSentinel`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#wakelocksentinel), `ev`: [`WakeLockSentinelEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WakeLockSentinelEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:23132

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

node_modules/typescript/lib/lib.dom.d.ts:23133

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

### release

▸ **release**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/WakeLockSentinel/release)

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:23131

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"release"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`WakeLockSentinel`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#wakelocksentinel), `ev`: [`WakeLockSentinelEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WakeLockSentinelEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:23134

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

node_modules/typescript/lib/lib.dom.d.ts:23135
