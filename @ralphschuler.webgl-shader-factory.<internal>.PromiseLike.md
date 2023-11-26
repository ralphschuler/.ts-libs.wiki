# Interface: PromiseLike\<T\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).PromiseLike

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Methods

- [then](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike#then)

## Methods

### then

▸ **then**\<`TResult1`, `TResult2`\>(`onfulfilled?`, `onrejected?`): [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`TResult1` \| `TResult2`\>

Attaches callbacks for the resolution and/or rejection of the Promise.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TResult1` | `T` |
| `TResult2` | `never` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `onfulfilled?` | ``null`` \| (`value`: `T`) => `TResult1` \| [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`TResult1`\> | The callback to execute when the Promise is resolved. |
| `onrejected?` | ``null`` \| (`reason`: `any`) => `TResult2` \| [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`TResult2`\> | The callback to execute when the Promise is rejected. |

#### Returns

[`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<`TResult1` \| `TResult2`\>

A Promise for the completion of which ever callback is executed.

#### Defined in

node_modules/typescript/lib/lib.es5.d.ts:1536
