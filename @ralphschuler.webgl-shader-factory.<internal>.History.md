# Interface: History

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).History

Allows manipulation of the browser session history, that is the pages visited in the tab or frame that the current page is loaded in.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/History)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.History#length)
- [scrollRestoration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.History#scrollrestoration)
- [state](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.History#state)

### Methods

- [back](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.History#back)
- [forward](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.History#forward)
- [go](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.History#go)
- [pushState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.History#pushstate)
- [replaceState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.History#replacestate)

## Properties

### length

• `Readonly` **length**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/History/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13469

___

### scrollRestoration

• **scrollRestoration**: [`ScrollRestoration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#scrollrestoration)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/History/scrollRestoration)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13471

___

### state

• `Readonly` **state**: `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/History/state)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13473

## Methods

### back

▸ **back**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/History/back)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13475

___

### forward

▸ **forward**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/History/forward)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13477

___

### go

▸ **go**(`delta?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/History/go)

#### Parameters

| Name | Type |
| :------ | :------ |
| `delta?` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13479

___

### pushState

▸ **pushState**(`data`, `unused`, `url?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/History/pushState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |
| `unused` | `string` |
| `url?` | ``null`` \| `string` \| `URL` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13481

___

### replaceState

▸ **replaceState**(`data`, `unused`, `url?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/History/replaceState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `any` |
| `unused` | `string` |
| `url?` | ``null`` \| `string` \| `URL` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:13483
