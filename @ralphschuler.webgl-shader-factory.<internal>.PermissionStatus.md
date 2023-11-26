# Interface: PermissionStatus

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).PermissionStatus

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PermissionStatus)

## Hierarchy

- `EventTarget`

  ↳ **`PermissionStatus`**

## Table of contents

### Properties

- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PermissionStatus#name)
- [onchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PermissionStatus#onchange)
- [state](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PermissionStatus#state)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PermissionStatus#addeventlistener)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PermissionStatus#dispatchevent)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PermissionStatus#removeeventlistener)

## Properties

### name

• `Readonly` **name**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PermissionStatus/name)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17425

___

### onchange

• **onchange**: ``null`` \| (`this`: [`PermissionStatus`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#permissionstatus), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PermissionStatus/change_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17427

___

### state

• `Readonly` **state**: [`PermissionState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#permissionstate)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PermissionStatus/state)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17429

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`PermissionStatus`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#permissionstatus), `ev`: [`PermissionStatusEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PermissionStatusEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17430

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

node_modules/typescript/lib/lib.dom.d.ts:17431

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
| `K` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`PermissionStatus`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#permissionstatus), `ev`: [`PermissionStatusEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PermissionStatusEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17432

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

node_modules/typescript/lib/lib.dom.d.ts:17433
