# Interface: MediaKeySession

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MediaKeySession

This EncryptedMediaExtensions API interface represents a context for message exchange with a content decryption module (CDM).
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession)

## Hierarchy

- `EventTarget`

  ↳ **`MediaKeySession`**

## Table of contents

### Properties

- [closed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#closed)
- [expiration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#expiration)
- [keyStatuses](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#keystatuses)
- [onkeystatuseschange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#onkeystatuseschange)
- [onmessage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#onmessage)
- [sessionId](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#sessionid)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#addeventlistener)
- [close](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#close)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#dispatchevent)
- [generateRequest](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#generaterequest)
- [load](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#load)
- [remove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#remove)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#removeeventlistener)
- [update](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySession#update)

## Properties

### closed

• `Readonly` **closed**: `Promise`\<[`MediaKeySessionClosedReason`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysessionclosedreason)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/closed)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14939

___

### expiration

• `Readonly` **expiration**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/expiration)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14941

___

### keyStatuses

• `Readonly` **keyStatuses**: [`MediaKeyStatusMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeystatusmap)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/keyStatuses)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14943

___

### onkeystatuseschange

• **onkeystatuseschange**: ``null`` \| (`this`: [`MediaKeySession`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysession), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/keystatuseschange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14945

___

### onmessage

• **onmessage**: ``null`` \| (`this`: [`MediaKeySession`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysession), `ev`: [`MediaKeyMessageEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeymessageevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/message_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14947

___

### sessionId

• `Readonly` **sessionId**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/sessionId)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14949

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MediaKeySessionEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySessionEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaKeySession`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysession), `ev`: [`MediaKeySessionEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySessionEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14960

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

node_modules/typescript/lib/lib.dom.d.ts:14961

___

### close

▸ **close**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/close)

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14951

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

### generateRequest

▸ **generateRequest**(`initDataType`, `initData`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/generateRequest)

#### Parameters

| Name | Type |
| :------ | :------ |
| `initDataType` | `string` |
| `initData` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14953

___

### load

▸ **load**(`sessionId`): `Promise`\<`boolean`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/load)

#### Parameters

| Name | Type |
| :------ | :------ |
| `sessionId` | `string` |

#### Returns

`Promise`\<`boolean`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14955

___

### remove

▸ **remove**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/remove)

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14957

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MediaKeySessionEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySessionEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`MediaKeySession`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysession), `ev`: [`MediaKeySessionEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySessionEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14962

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

node_modules/typescript/lib/lib.dom.d.ts:14963

___

### update

▸ **update**(`response`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MediaKeySession/update)

#### Parameters

| Name | Type |
| :------ | :------ |
| `response` | [`BufferSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#buffersource) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14959
