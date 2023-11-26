# Interface: LockManager

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).LockManager

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/LockManager)

## Table of contents

### Methods

- [query](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.LockManager#query)
- [request](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.LockManager#request)

## Methods

### query

▸ **query**(): `Promise`\<[`LockManagerSnapshot`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.LockManagerSnapshot)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/LockManager/query)

#### Returns

`Promise`\<[`LockManagerSnapshot`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.LockManagerSnapshot)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14589

___

### request

▸ **request**(`name`, `callback`): `Promise`\<`any`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/LockManager/request)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `callback` | [`LockGrantedCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.LockGrantedCallback) |

#### Returns

`Promise`\<`any`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14591

▸ **request**(`name`, `options`, `callback`): `Promise`\<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `options` | [`LockOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.LockOptions) |
| `callback` | [`LockGrantedCallback`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.LockGrantedCallback) |

#### Returns

`Promise`\<`any`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14592
