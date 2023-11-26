# Interface: Location

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Location

The location (URL) of the object it is linked to. Changes done on it are reflected on the object it relates to. Both the Document and Window interface have such a linked Location, accessible via Document.location and Window.location respectively.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location)

## Table of contents

### Properties

- [ancestorOrigins](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#ancestororigins)
- [hash](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#hash)
- [host](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#host)
- [hostname](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#hostname)
- [href](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#href)
- [origin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#origin)
- [pathname](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#pathname)
- [port](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#port)
- [protocol](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#protocol)
- [search](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#search)

### Methods

- [assign](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#assign)
- [reload](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#reload)
- [replace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#replace)
- [toString](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Location#tostring)

## Properties

### ancestorOrigins

• `Readonly` **ancestorOrigins**: [`DOMStringList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domstringlist)

Returns a DOMStringList object listing the origins of the ancestor browsing contexts, from the parent browsing context to the top-level browsing context.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/ancestorOrigins)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14468

___

### hash

• **hash**: `string`

Returns the Location object's URL's fragment (includes leading "#" if non-empty).

Can be set, to navigate to the same URL with a changed fragment (ignores leading "#").

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/hash)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14476

___

### host

• **host**: `string`

Returns the Location object's URL's host and port (if different from the default port for the scheme).

Can be set, to navigate to the same URL with a changed host and port.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/host)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14484

___

### hostname

• **hostname**: `string`

Returns the Location object's URL's host.

Can be set, to navigate to the same URL with a changed host.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/hostname)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14492

___

### href

• **href**: `string`

Returns the Location object's URL.

Can be set, to navigate to the given URL.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/href)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14500

___

### origin

• `Readonly` **origin**: `string`

Returns the Location object's URL's origin.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/origin)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14507

___

### pathname

• **pathname**: `string`

Returns the Location object's URL's path.

Can be set, to navigate to the same URL with a changed path.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/pathname)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14515

___

### port

• **port**: `string`

Returns the Location object's URL's port.

Can be set, to navigate to the same URL with a changed port.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/port)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14523

___

### protocol

• **protocol**: `string`

Returns the Location object's URL's scheme.

Can be set, to navigate to the same URL with a changed scheme.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/protocol)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14531

___

### search

• **search**: `string`

Returns the Location object's URL's query (includes leading "?" if non-empty).

Can be set, to navigate to the same URL with a changed query (ignores leading "?").

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/search)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14539

## Methods

### assign

▸ **assign**(`url`): `void`

Navigates to the given URL.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/assign)

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` \| `URL` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14545

___

### reload

▸ **reload**(): `void`

Reloads the current page.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/reload)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14551

___

### replace

▸ **replace**(`url`): `void`

Removes the current page from the session history and navigates to the given URL.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Location/replace)

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` \| `URL` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14557

___

### toString

▸ **toString**(): `string`

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14501
