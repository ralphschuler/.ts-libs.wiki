# Interface: DocumentOrShadowRoot

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).DocumentOrShadowRoot

## Hierarchy

- **`DocumentOrShadowRoot`**

  ↳ [`Document`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Document)

  ↳ [`ShadowRoot`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ShadowRoot)

## Table of contents

### Properties

- [activeElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentOrShadowRoot#activeelement)
- [adoptedStyleSheets](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentOrShadowRoot#adoptedstylesheets)
- [fullscreenElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentOrShadowRoot#fullscreenelement)
- [pictureInPictureElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentOrShadowRoot#pictureinpictureelement)
- [pointerLockElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentOrShadowRoot#pointerlockelement)
- [styleSheets](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentOrShadowRoot#stylesheets)

### Methods

- [elementFromPoint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentOrShadowRoot#elementfrompoint)
- [elementsFromPoint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentOrShadowRoot#elementsfrompoint)
- [getAnimations](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentOrShadowRoot#getanimations)

## Properties

### activeElement

• `Readonly` **activeElement**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the deepest element in the document through which or to which key events are being routed. This is, roughly speaking, the focused element in the document.

For the purposes of this API, when a child browsing context is focused, its container is focused in the parent browsing context. For example, if the user moves the focus to a text control in an iframe, the iframe is the element returned by the activeElement API in the iframe's node document.

Similarly, when the focused element is in a different node tree than documentOrShadowRoot, the element returned will be the host that's located in the same node tree as documentOrShadowRoot if documentOrShadowRoot is a shadow-including inclusive ancestor of the focused element, and null if not.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/activeElement)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7405

___

### adoptedStyleSheets

• **adoptedStyleSheets**: [`CSSStyleSheet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylesheet)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/adoptedStyleSheets)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7407

___

### fullscreenElement

• `Readonly` **fullscreenElement**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns document's fullscreen element.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/fullscreenElement)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7413

___

### pictureInPictureElement

• `Readonly` **pictureInPictureElement**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/pictureInPictureElement)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7415

___

### pointerLockElement

• `Readonly` **pointerLockElement**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/pointerLockElement)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7417

___

### styleSheets

• `Readonly` **styleSheets**: [`StyleSheetList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylesheetlist)

Retrieves a collection of styleSheet objects representing the style sheets that correspond to each instance of a link or style object in the document.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/styleSheets)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7423

## Methods

### elementFromPoint

▸ **elementFromPoint**(`x`, `y`): ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the element for the specified x coordinate and the specified y coordinate.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The x-offset |
| `y` | `number` | The y-offset |

#### Returns

``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7429

___

### elementsFromPoint

▸ **elementsFromPoint**(`x`, `y`): [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Returns

[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7430

___

### getAnimations

▸ **getAnimations**(): [`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/getAnimations)

#### Returns

[`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation)[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7432
