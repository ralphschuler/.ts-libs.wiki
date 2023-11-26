# Interface: SourceBufferList

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SourceBufferList

A simple container list for multiple SourceBuffer objects.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBufferList)

## Hierarchy

- `EventTarget`

  ↳ **`SourceBufferList`**

## Indexable

▪ [index: `number`]: [`SourceBuffer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebuffer)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferList#length)
- [onaddsourcebuffer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferList#onaddsourcebuffer)
- [onremovesourcebuffer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferList#onremovesourcebuffer)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferList#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferList#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferList#removeeventlistener)

## Properties

### length

• `Readonly` **length**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBufferList/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21366

___

### onaddsourcebuffer

• **onaddsourcebuffer**: ``null`` \| (`this`: [`SourceBufferList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebufferlist), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBufferList/addsourcebuffer_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21368

___

### onremovesourcebuffer

• **onremovesourcebuffer**: ``null`` \| (`this`: [`SourceBufferList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebufferlist), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SourceBufferList/removesourcebuffer_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21370

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SourceBufferListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferListEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SourceBufferList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebufferlist), `ev`: [`SourceBufferListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferListEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21371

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

node_modules/typescript/lib/lib.dom.d.ts:21372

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
| `K` | extends keyof [`SourceBufferListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferListEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SourceBufferList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#sourcebufferlist), `ev`: [`SourceBufferListEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SourceBufferListEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21373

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

node_modules/typescript/lib/lib.dom.d.ts:21374
