# Interface: DOMTokenList

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).DOMTokenList

A set of space-separated tokens. Such a set is returned by Element.classList, HTMLLinkElement.relList, HTMLAnchorElement.relList, HTMLAreaElement.relList, HTMLIframeElement.sandbox, or HTMLOutputElement.htmlFor. It is indexed beginning with 0 as with JavaScript Array objects. DOMTokenList is always case-sensitive.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList)

## Indexable

▪ [index: `number`]: `string`

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#length)
- [value](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#value)

### Methods

- [add](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#add)
- [contains](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#contains)
- [forEach](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#foreach)
- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#item)
- [remove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#remove)
- [replace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#replace)
- [supports](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#supports)
- [toString](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#tostring)
- [toggle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMTokenList#toggle)

## Properties

### length

• `Readonly` **length**: `number`

Returns the number of tokens.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6384

___

### value

• **value**: `string`

Returns the associated set as string.

Can be set, to change the associated attribute.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList/value)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6392

## Methods

### add

▸ **add**(`...tokens`): `void`

Adds all arguments passed, except those already present.

Throws a "SyntaxError" DOMException if one of the arguments is the empty string.

Throws an "InvalidCharacterError" DOMException if one of the arguments contains any ASCII whitespace.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList/add)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...tokens` | `string`[] |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6403

___

### contains

▸ **contains**(`token`): `boolean`

Returns true if token is present, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList/contains)

#### Parameters

| Name | Type |
| :------ | :------ |
| `token` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6409

___

### forEach

▸ **forEach**(`callbackfn`, `thisArg?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `callbackfn` | (`value`: `string`, `key`: `number`, `parent`: [`DOMTokenList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domtokenlist)) => `void` |
| `thisArg?` | `any` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6458

___

### item

▸ **item**(`index`): ``null`` \| `string`

Returns the token with index index.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList/item)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

``null`` \| `string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6415

___

### remove

▸ **remove**(`...tokens`): `void`

Removes arguments passed, if they are present.

Throws a "SyntaxError" DOMException if one of the arguments is the empty string.

Throws an "InvalidCharacterError" DOMException if one of the arguments contains any ASCII whitespace.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList/remove)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...tokens` | `string`[] |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6425

___

### replace

▸ **replace**(`token`, `newToken`): `boolean`

Replaces token with newToken.

Returns true if token was replaced with newToken, and false otherwise.

Throws a "SyntaxError" DOMException if one of the arguments is the empty string.

Throws an "InvalidCharacterError" DOMException if one of the arguments contains any ASCII whitespace.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList/replace)

#### Parameters

| Name | Type |
| :------ | :------ |
| `token` | `string` |
| `newToken` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6437

___

### supports

▸ **supports**(`token`): `boolean`

Returns true if token is in the associated attribute's supported tokens. Returns false otherwise.

Throws a TypeError if the associated attribute has no supported tokens defined.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList/supports)

#### Parameters

| Name | Type |
| :------ | :------ |
| `token` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6445

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6393

___

### toggle

▸ **toggle**(`token`, `force?`): `boolean`

If force is not given, "toggles" token, removing it if it's present and adding it if it's not present. If force is true, adds token (same as add()). If force is false, removes token (same as remove()).

Returns true if token is now present, and false otherwise.

Throws a "SyntaxError" DOMException if token is empty.

Throws an "InvalidCharacterError" DOMException if token contains any spaces.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMTokenList/toggle)

#### Parameters

| Name | Type |
| :------ | :------ |
| `token` | `string` |
| `force?` | `boolean` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6457
