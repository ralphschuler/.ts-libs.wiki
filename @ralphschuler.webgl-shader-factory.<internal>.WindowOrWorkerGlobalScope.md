# Interface: WindowOrWorkerGlobalScope

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).WindowOrWorkerGlobalScope

## Hierarchy

- **`WindowOrWorkerGlobalScope`**

  ↳ [`Window`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Window)

## Table of contents

### Properties

- [caches](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#caches)
- [crossOriginIsolated](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#crossoriginisolated)
- [crypto](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#crypto)
- [indexedDB](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#indexeddb)
- [isSecureContext](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#issecurecontext)
- [origin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#origin)
- [performance](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#performance)

### Methods

- [atob](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#atob)
- [btoa](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#btoa)
- [clearInterval](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#clearinterval)
- [clearTimeout](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#cleartimeout)
- [createImageBitmap](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#createimagebitmap)
- [fetch](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#fetch)
- [queueMicrotask](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#queuemicrotask)
- [reportError](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#reporterror)
- [setInterval](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#setinterval)
- [setTimeout](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#settimeout)
- [structuredClone](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowOrWorkerGlobalScope#structuredclone)

## Properties

### caches

• `Readonly` **caches**: [`CacheStorage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cachestorage)

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/caches)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25914

___

### crossOriginIsolated

• `Readonly` **crossOriginIsolated**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/crossOriginIsolated)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25916

___

### crypto

• `Readonly` **crypto**: [`Crypto`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#crypto)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/crypto_property)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25918

___

### indexedDB

• `Readonly` **indexedDB**: [`IDBFactory`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#idbfactory)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/indexedDB)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25920

___

### isSecureContext

• `Readonly` **isSecureContext**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/isSecureContext)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25922

___

### origin

• `Readonly` **origin**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/origin)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25924

___

### performance

• `Readonly` **performance**: [`Performance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#performance)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/performance_property)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25926

## Methods

### atob

▸ **atob**(`data`): `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/atob)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25928

___

### btoa

▸ **btoa**(`data`): `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/btoa)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25930

___

### clearInterval

▸ **clearInterval**(`id`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/clearInterval)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `undefined` \| `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25932

___

### clearTimeout

▸ **clearTimeout**(`id`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/clearTimeout)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `undefined` \| `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25934

___

### createImageBitmap

▸ **createImageBitmap**(`image`, `options?`): `Promise`\<[`ImageBitmap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmap)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/createImageBitmap)

#### Parameters

| Name | Type |
| :------ | :------ |
| `image` | [`ImageBitmapSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmapsource) |
| `options?` | [`ImageBitmapOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageBitmapOptions) |

#### Returns

`Promise`\<[`ImageBitmap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmap)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25936

▸ **createImageBitmap**(`image`, `sx`, `sy`, `sw`, `sh`, `options?`): `Promise`\<[`ImageBitmap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmap)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `image` | [`ImageBitmapSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmapsource) |
| `sx` | `number` |
| `sy` | `number` |
| `sw` | `number` |
| `sh` | `number` |
| `options?` | [`ImageBitmapOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ImageBitmapOptions) |

#### Returns

`Promise`\<[`ImageBitmap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#imagebitmap)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25937

___

### fetch

▸ **fetch**(`input`, `init?`): `Promise`\<`Response`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/fetch)

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | [`RequestInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#requestinfo) \| `URL` |
| `init?` | `RequestInit` |

#### Returns

`Promise`\<`Response`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25939

___

### queueMicrotask

▸ **queueMicrotask**(`callback`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/queueMicrotask)

#### Parameters

| Name | Type |
| :------ | :------ |
| `callback` | [`VoidFunction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.VoidFunction) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25941

___

### reportError

▸ **reportError**(`e`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/reportError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `e` | `any` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25943

___

### setInterval

▸ **setInterval**(`handler`, `timeout?`, `...arguments`): `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/setInterval)

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`TimerHandler`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#timerhandler) |
| `timeout?` | `number` |
| `...arguments` | `any`[] |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25945

___

### setTimeout

▸ **setTimeout**(`handler`, `timeout?`, `...arguments`): `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/setTimeout)

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | [`TimerHandler`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#timerhandler) |
| `timeout?` | `number` |
| `...arguments` | `any`[] |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25947

___

### structuredClone

▸ **structuredClone**\<`T`\>(`value`, `options?`): `T`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/structuredClone)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |
| `options?` | [`StructuredSerializeOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.StructuredSerializeOptions) |

#### Returns

`T`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25949
