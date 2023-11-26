# Interface: Clipboard

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Clipboard

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Clipboard)

## Hierarchy

- `EventTarget`

  ↳ **`Clipboard`**

## Table of contents

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Clipboard#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Clipboard#dispatchevent)
- [read](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Clipboard#read)
- [readText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Clipboard#readtext)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Clipboard#removeeventlistener)
- [write](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Clipboard#write)
- [writeText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Clipboard#writetext)

## Methods

### addEventListener

▸ **addEventListener**(`type`, `callback`, `options?`): `void`

Appends an event listener for events whose type attribute value is type. The callback argument sets the callback that will be invoked when the event is dispatched.

The options argument sets listener-specific options. For compatibility this can be a boolean, in which case the method behaves exactly as if the value was specified as options's capture.

When set to true, options's capture prevents callback from being invoked when the event's eventPhase attribute value is BUBBLING_PHASE. When false (or not present), callback will not be invoked when event's eventPhase attribute value is CAPTURING_PHASE. Either way, callback will be invoked if event's eventPhase attribute value is AT_TARGET.

When set to true, options's passive indicates that the callback will not cancel the event by invoking preventDefault(). This is used to enable performance optimizations described in § 2.8 Observing event listeners.

When set to true, options's once indicates that the callback will only be invoked once after which the event listener will be removed.

If an AbortSignal is passed for options's signal, then the event listener will be removed when signal is aborted.

The event listener is appended to target's event listener list and is not appended if it has the same type, callback, and capture.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/addEventListener)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `callback` | ``null`` \| [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Inherited from

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8211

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

### read

▸ **read**(): `Promise`\<[`ClipboardItems`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#clipboarditems)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Clipboard/read)

#### Returns

`Promise`\<[`ClipboardItems`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#clipboarditems)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5635

___

### readText

▸ **readText**(): `Promise`\<`string`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Clipboard/readText)

#### Returns

`Promise`\<`string`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5637

___

### removeEventListener

▸ **removeEventListener**(`type`, `callback`, `options?`): `void`

Removes the event listener in target's event listener list with the same type, callback, and options.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/removeEventListener)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `callback` | ``null`` \| [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Inherited from

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8223

___

### write

▸ **write**(`data`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Clipboard/write)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | [`ClipboardItems`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#clipboarditems) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5639

___

### writeText

▸ **writeText**(`data`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Clipboard/writeText)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5641
