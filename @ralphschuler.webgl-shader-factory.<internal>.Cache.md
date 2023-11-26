# Interface: Cache

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Cache

Provides a storage mechanism for Request / Response object pairs that are cached, for example as part of the ServiceWorker life cycle. Note that the Cache interface is exposed to windowed scopes as well as workers. You don't have to use it in conjunction with service workers, even though it is defined in the service worker spec.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Cache)

## Table of contents

### Methods

- [add](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Cache#add)
- [addAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Cache#addall)
- [delete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Cache#delete)
- [keys](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Cache#keys)
- [match](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Cache#match)
- [matchAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Cache#matchall)
- [put](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Cache#put)

## Methods

### add

▸ **add**(`request`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Cache/add)

#### Parameters

| Name | Type |
| :------ | :------ |
| `request` | [`RequestInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#requestinfo) \| `URL` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5232

___

### addAll

▸ **addAll**(`requests`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Cache/addAll)

#### Parameters

| Name | Type |
| :------ | :------ |
| `requests` | [`RequestInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#requestinfo)[] |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5234

___

### delete

▸ **delete**(`request`, `options?`): `Promise`\<`boolean`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Cache/delete)

#### Parameters

| Name | Type |
| :------ | :------ |
| `request` | [`RequestInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#requestinfo) \| `URL` |
| `options?` | [`CacheQueryOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CacheQueryOptions) |

#### Returns

`Promise`\<`boolean`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5236

___

### keys

▸ **keys**(`request?`, `options?`): `Promise`\<readonly `Request`[]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Cache/keys)

#### Parameters

| Name | Type |
| :------ | :------ |
| `request?` | [`RequestInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#requestinfo) \| `URL` |
| `options?` | [`CacheQueryOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CacheQueryOptions) |

#### Returns

`Promise`\<readonly `Request`[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5238

___

### match

▸ **match**(`request`, `options?`): `Promise`\<`undefined` \| `Response`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Cache/match)

#### Parameters

| Name | Type |
| :------ | :------ |
| `request` | [`RequestInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#requestinfo) \| `URL` |
| `options?` | [`CacheQueryOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CacheQueryOptions) |

#### Returns

`Promise`\<`undefined` \| `Response`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5240

___

### matchAll

▸ **matchAll**(`request?`, `options?`): `Promise`\<readonly `Response`[]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Cache/matchAll)

#### Parameters

| Name | Type |
| :------ | :------ |
| `request?` | [`RequestInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#requestinfo) \| `URL` |
| `options?` | [`CacheQueryOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CacheQueryOptions) |

#### Returns

`Promise`\<readonly `Response`[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5242

___

### put

▸ **put**(`request`, `response`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Cache/put)

#### Parameters

| Name | Type |
| :------ | :------ |
| `request` | [`RequestInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#requestinfo) \| `URL` |
| `response` | `Response` |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5244
