# Class: PagePromise\<PageClass, Item\>

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).PagePromise

This subclass of Promise will resolve to an instantiated Page once the request completes.

It also implements AsyncIterable to allow auto-paginating iteration on an unawaited list call, eg:

   for await (const item of client.items.list()) {
     console.log(item)
   }

## Type parameters

| Name | Type |
| :------ | :------ |
| `PageClass` | extends [`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\> |
| `Item` | [`ReturnType`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#returntype)\<`PageClass`[``"getPaginatedItems"``]\>[`number`] |

## Hierarchy

- [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`PageClass`\>

  ↳ **`PagePromise`**

## Implements

- [`AsyncIterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable)\<`Item`\>

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#constructor)

### Properties

- [[toStringTag]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#%5Btostringtag%5D)
- [[species]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#%5Bspecies%5D)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#%5Basynciterator%5D)
- [\_thenUnwrap](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#_thenunwrap)
- [asResponse](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#asresponse)
- [catch](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#catch)
- [finally](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#finally)
- [then](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#then)
- [withResponse](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#withresponse)
- [all](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#all)
- [allSettled](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#allsettled)
- [any](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#any)
- [race](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#race)
- [reject](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#reject)
- [resolve](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise#resolve)

## Constructors

### constructor

• **new PagePromise**\<`PageClass`, `Item`\>(`client`, `request`, `Page`): [`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<`PageClass`, `Item`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `PageClass` | extends [`AbstractPage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AbstractPage)\<`Item`\> |
| `Item` | [`ReturnType`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#returntype)\<`PageClass`[``"getPaginatedItems"``]\>[`number`] |

#### Parameters

| Name | Type |
| :------ | :------ |
| `client` | [`APIClient`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIClient) |
| `request` | `Promise`\<[`APIResponseProps`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#apiresponseprops)\> |
| `Page` | (...`args`: [client: APIClient, response: Response, body: unknown, options: FinalRequestOptions\<Readable \| Record\<string, unknown\>\>]) => `PageClass` |

#### Returns

[`PagePromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PagePromise)\<`PageClass`, `Item`\>

#### Overrides

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#constructor)

#### Defined in

node_modules/openai/core.d.ts:161

## Properties

### [toStringTag]

• `Readonly` **[toStringTag]**: `string`

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[[toStringTag]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#%5Btostringtag%5D)

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:176

___

### [species]

▪ `Static` `Readonly` **[species]**: `PromiseConstructor`

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[[species]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#%5Bspecies%5D)

#### Defined in

node_modules/typescript/lib/lib.es2015.symbol.wellknown.d.ts:180

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`Item`\>, `void`, `unknown`\>

Allow auto-paginating iteration on an unawaited list call, eg:

   for await (const item of client.items.list()) {
     console.log(item)
   }

#### Returns

[`AsyncGenerator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncGenerator)\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`Item`\>, `void`, `unknown`\>

#### Implementation of

[AsyncIterable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterable#%5Basynciterator%5D)

#### Defined in

node_modules/openai/core.d.ts:169

___

### \_thenUnwrap

▸ **_thenUnwrap**\<`U`\>(`transform`): [`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`U`\>

#### Type parameters

| Name |
| :------ |
| `U` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `transform` | (`data`: `PageClass`) => `U` |

#### Returns

[`APIPromise`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise)\<`U`\>

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[_thenUnwrap](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#_thenunwrap)

#### Defined in

node_modules/openai/core.d.ts:24

___

### asResponse

▸ **asResponse**(): `Promise`\<[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)\>

Gets the raw `Response` instance instead of parsing the response
data.

If you want to parse the response body but still get the `Response`
instance, you can use [()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#withresponse).

👋 Getting the wrong TypeScript type for `Response`?
Try setting `"moduleResolution": "NodeNext"` if you can,
or add one of these imports before your first `import … from 'openai'`:
- `import 'openai/shims/node'` (if you're running on Node)
- `import 'openai/shims/web'` (otherwise)

#### Returns

`Promise`\<[`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)\>

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[asResponse](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#asresponse)

#### Defined in

node_modules/openai/core.d.ts:38

___

### catch

▸ **catch**\<`TResult`\>(`onrejected?`): `Promise`\<`PageClass` \| `TResult`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TResult` | `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `onrejected?` | ``null`` \| (`reason`: `any`) => `TResult` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`TResult`\> |

#### Returns

`Promise`\<`PageClass` \| `TResult`\>

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[catch](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#catch)

#### Defined in

node_modules/openai/core.d.ts:58

___

### finally

▸ **finally**(`onfinally?`): `Promise`\<`PageClass`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `onfinally?` | ``null`` \| () => `void` |

#### Returns

`Promise`\<`PageClass`\>

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[finally](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#finally)

#### Defined in

node_modules/openai/core.d.ts:59

___

### then

▸ **then**\<`TResult1`, `TResult2`\>(`onfulfilled?`, `onrejected?`): `Promise`\<`TResult1` \| `TResult2`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TResult1` | `PageClass` |
| `TResult2` | `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `onfulfilled?` | ``null`` \| (`value`: `PageClass`) => `TResult1` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`TResult1`\> |
| `onrejected?` | ``null`` \| (`reason`: `any`) => `TResult2` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`TResult2`\> |

#### Returns

`Promise`\<`TResult1` \| `TResult2`\>

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[then](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#then)

#### Defined in

node_modules/openai/core.d.ts:57

___

### withResponse

▸ **withResponse**(): `Promise`\<\{ `data`: `PageClass` ; `response`: [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)  }\>

Gets the parsed response data and the raw `Response` instance.

If you just want to get the raw `Response` instance without parsing it,
you can use [()](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#asresponse).

👋 Getting the wrong TypeScript type for `Response`?
Try setting `"moduleResolution": "NodeNext"` if you can,
or add one of these imports before your first `import … from 'openai'`:
- `import 'openai/shims/node'` (if you're running on Node)
- `import 'openai/shims/web'` (otherwise)

#### Returns

`Promise`\<\{ `data`: `PageClass` ; `response`: [`Response`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Response)  }\>

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[withResponse](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#withresponse)

#### Defined in

node_modules/openai/core.d.ts:52

___

### all

▸ **all**\<`T`\>(`values`): `Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>[]\>

Creates a Promise that is resolved with an array of results when all of the provided Promises
resolve, or rejected when any Promise is rejected.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | [`Iterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable)\<`T` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`T`\>\> | An iterable of Promises. |

#### Returns

`Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>[]\>

A new Promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[all](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#all)

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:225

▸ **all**\<`T`\>(`values`): `Promise`\<\{ -readonly [P in string \| number \| symbol]: Awaited\<T[P]\> }\>

Creates a Promise that is resolved with an array of results when all of the provided Promises
resolve, or rejected when any Promise is rejected.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [] \| readonly `unknown`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `T` | An array of Promises. |

#### Returns

`Promise`\<\{ -readonly [P in string \| number \| symbol]: Awaited\<T[P]\> }\>

A new Promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[all](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#all)

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:39

___

### allSettled

▸ **allSettled**\<`T`\>(`values`): `Promise`\<\{ -readonly [P in string \| number \| symbol]: PromiseSettledResult\<Awaited\<T[P]\>\> }\>

Creates a Promise that is resolved with an array of results when all
of the provided Promises resolve or reject.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [] \| readonly `unknown`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `T` | An array of Promises. |

#### Returns

`Promise`\<\{ -readonly [P in string \| number \| symbol]: PromiseSettledResult\<Awaited\<T[P]\>\> }\>

A new Promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[allSettled](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#allsettled)

#### Defined in

node_modules/typescript/lib/lib.es2020.promise.d.ts:38

▸ **allSettled**\<`T`\>(`values`): `Promise`\<[`PromiseSettledResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#promisesettledresult)\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>[]\>

Creates a Promise that is resolved with an array of results when all
of the provided Promises resolve or reject.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | [`Iterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable)\<`T` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`T`\>\> | An array of Promises. |

#### Returns

`Promise`\<[`PromiseSettledResult`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#promisesettledresult)\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>[]\>

A new Promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[allSettled](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#allsettled)

#### Defined in

node_modules/typescript/lib/lib.es2020.promise.d.ts:46

___

### any

▸ **any**\<`T`\>(`values`): `Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`[`number`]\>\>

The any function returns a promise that is fulfilled by the first given promise to be fulfilled, or rejected with an AggregateError containing an array of rejection reasons if all of the given promises are rejected. It resolves all elements of the passed iterable to promises as it runs this algorithm.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [] \| readonly `unknown`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `T` | An array or iterable of Promises. |

#### Returns

`Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`[`number`]\>\>

A new Promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[any](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#any)

#### Defined in

node_modules/typescript/lib/lib.es2021.promise.d.ts:40

▸ **any**\<`T`\>(`values`): `Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>

The any function returns a promise that is fulfilled by the first given promise to be fulfilled, or rejected with an AggregateError containing an array of rejection reasons if all of the given promises are rejected. It resolves all elements of the passed iterable to promises as it runs this algorithm.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | [`Iterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable)\<`T` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`T`\>\> | An array or iterable of Promises. |

#### Returns

`Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>

A new Promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[any](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#any)

#### Defined in

node_modules/typescript/lib/lib.es2021.promise.d.ts:47

___

### race

▸ **race**\<`T`\>(`values`): `Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>

Creates a Promise that is resolved or rejected when any of the provided Promises are resolved
or rejected.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | [`Iterable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Iterable)\<`T` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`T`\>\> | An iterable of Promises. |

#### Returns

`Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>

A new Promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[race](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#race)

#### Defined in

node_modules/typescript/lib/lib.es2015.iterable.d.ts:233

▸ **race**\<`T`\>(`values`): `Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`[`number`]\>\>

Creates a Promise that is resolved or rejected when any of the provided Promises are resolved
or rejected.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [] \| readonly `unknown`[] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `T` | An array of Promises. |

#### Returns

`Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`[`number`]\>\>

A new Promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[race](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#race)

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:50

___

### reject

▸ **reject**\<`T`\>(`reason?`): `Promise`\<`T`\>

Creates a new rejected promise for the provided reason.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `never` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `reason?` | `any` | The reason the promise was rejected. |

#### Returns

`Promise`\<`T`\>

A new rejected Promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[reject](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#reject)

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:60

___

### resolve

▸ **resolve**(): `Promise`\<`void`\>

Creates a new resolved promise.

#### Returns

`Promise`\<`void`\>

A resolved promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[resolve](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#resolve)

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:66

▸ **resolve**\<`T`\>(`value`): `Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>

Creates a new resolved promise for the provided value.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `T` | A promise. |

#### Returns

`Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>

A promise whose internal state matches the provided promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[resolve](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#resolve)

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:72

▸ **resolve**\<`T`\>(`value`): `Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>

Creates a new resolved promise for the provided value.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `value` | `T` \| [`PromiseLike`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.PromiseLike)\<`T`\> | A promise. |

#### Returns

`Promise`\<[`Awaited`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#awaited)\<`T`\>\>

A promise whose internal state matches the provided promise.

#### Inherited from

[APIPromise](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise).[resolve](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.APIPromise#resolve)

#### Defined in

node_modules/typescript/lib/lib.es2015.promise.d.ts:78
