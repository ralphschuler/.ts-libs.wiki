# Interface: NodeIterator

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).NodeIterator

An iterator over the members of a list of the nodes in a subtree of the DOM. The nodes will be returned in document order.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeIterator)

## Table of contents

### Properties

- [filter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeIterator#filter)
- [pointerBeforeReferenceNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeIterator#pointerbeforereferencenode)
- [referenceNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeIterator#referencenode)
- [root](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeIterator#root)
- [whatToShow](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeIterator#whattoshow)

### Methods

- [detach](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeIterator#detach)
- [nextNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeIterator#nextnode)
- [previousNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeIterator#previousnode)

## Properties

### filter

• `Readonly` **filter**: ``null`` \| [`NodeFilter`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#nodefilter-1)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeIterator/filter)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16279

___

### pointerBeforeReferenceNode

• `Readonly` **pointerBeforeReferenceNode**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeIterator/pointerBeforeReferenceNode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16281

___

### referenceNode

• `Readonly` **referenceNode**: [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeIterator/referenceNode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16283

___

### root

• `Readonly` **root**: [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeIterator/root)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16285

___

### whatToShow

• `Readonly` **whatToShow**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeIterator/whatToShow)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16287

## Methods

### detach

▸ **detach**(): `void`

#### Returns

`void`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeIterator/detach)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16293

___

### nextNode

▸ **nextNode**(): ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeIterator/nextNode)

#### Returns

``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16295

___

### previousNode

▸ **previousNode**(): ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NodeIterator/previousNode)

#### Returns

``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16297
