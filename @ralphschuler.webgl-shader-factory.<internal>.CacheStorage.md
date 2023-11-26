# Interface: CacheStorage

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CacheStorage

The storage for Cache objects.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CacheStorage)

## Table of contents

### Methods

- [delete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CacheStorage#delete)
- [has](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CacheStorage#has)
- [keys](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CacheStorage#keys)
- [match](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CacheStorage#match)
- [open](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CacheStorage#open)

## Methods

### delete

▸ **delete**(`cacheName`): `Promise`\<`boolean`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CacheStorage/delete)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cacheName` | `string` |

#### Returns

`Promise`\<`boolean`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5260

___

### has

▸ **has**(`cacheName`): `Promise`\<`boolean`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CacheStorage/has)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cacheName` | `string` |

#### Returns

`Promise`\<`boolean`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5262

___

### keys

▸ **keys**(): `Promise`\<`string`[]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CacheStorage/keys)

#### Returns

`Promise`\<`string`[]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5264

___

### match

▸ **match**(`request`, `options?`): `Promise`\<`undefined` \| `Response`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CacheStorage/match)

#### Parameters

| Name | Type |
| :------ | :------ |
| `request` | [`RequestInfo`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#requestinfo) \| `URL` |
| `options?` | [`MultiCacheQueryOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MultiCacheQueryOptions) |

#### Returns

`Promise`\<`undefined` \| `Response`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5266

___

### open

▸ **open**(`cacheName`): `Promise`\<[`Cache`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cache)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CacheStorage/open)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cacheName` | `string` |

#### Returns

`Promise`\<[`Cache`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cache)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5268
