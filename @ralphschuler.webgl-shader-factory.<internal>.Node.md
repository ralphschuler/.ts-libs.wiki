# Interface: Node

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Node

Node is an interface from which a number of DOM API object types inherit. It allows those types to be treated similarly; for example, inheriting the same set of methods, or being tested in the same way.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node)

## Hierarchy

- `EventTarget`

  ↳ **`Node`**

## Table of contents

### Properties

- [ATTRIBUTE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#attribute_node)
- [CDATA\_SECTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#cdata_section_node)
- [COMMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#comment_node)
- [DOCUMENT\_FRAGMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#document_fragment_node)
- [DOCUMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#document_node)
- [DOCUMENT\_POSITION\_CONTAINED\_BY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#document_position_contained_by)
- [DOCUMENT\_POSITION\_CONTAINS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#document_position_contains)
- [DOCUMENT\_POSITION\_DISCONNECTED](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#document_position_disconnected)
- [DOCUMENT\_POSITION\_FOLLOWING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#document_position_following)
- [DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#document_position_implementation_specific)
- [DOCUMENT\_POSITION\_PRECEDING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#document_position_preceding)
- [DOCUMENT\_TYPE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#document_type_node)
- [ELEMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#element_node)
- [ENTITY\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#entity_node)
- [ENTITY\_REFERENCE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#entity_reference_node)
- [NOTATION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#notation_node)
- [PROCESSING\_INSTRUCTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#processing_instruction_node)
- [TEXT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#text_node)
- [baseURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#baseuri)
- [childNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#childnodes)
- [firstChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#firstchild)
- [isConnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#isconnected)
- [lastChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#lastchild)
- [nextSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#nextsibling)
- [nodeName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#nodename)
- [nodeType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#nodetype)
- [nodeValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#nodevalue)
- [ownerDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#ownerdocument)
- [parentElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#parentelement)
- [parentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#parentnode)
- [previousSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#previoussibling)
- [textContent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#textcontent)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#addeventlistener)
- [appendChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#appendchild)
- [cloneNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#clonenode)
- [compareDocumentPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#comparedocumentposition)
- [contains](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#contains)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#dispatchevent)
- [getRootNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#getrootnode)
- [hasChildNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#haschildnodes)
- [insertBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#insertbefore)
- [isDefaultNamespace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#isdefaultnamespace)
- [isEqualNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#isequalnode)
- [isSameNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#issamenode)
- [lookupNamespaceURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#lookupnamespaceuri)
- [lookupPrefix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#lookupprefix)
- [normalize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#normalize)
- [removeChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#removechild)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#removeeventlistener)
- [replaceChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Node#replacechild)

## Properties

### ATTRIBUTE\_NODE

• `Readonly` **ATTRIBUTE\_NODE**: ``2``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16205

___

### CDATA\_SECTION\_NODE

• `Readonly` **CDATA\_SECTION\_NODE**: ``4``

node is a CDATASection node.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16209

___

### COMMENT\_NODE

• `Readonly` **COMMENT\_NODE**: ``8``

node is a Comment node.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16215

___

### DOCUMENT\_FRAGMENT\_NODE

• `Readonly` **DOCUMENT\_FRAGMENT\_NODE**: ``11``

node is a DocumentFragment node.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16221

___

### DOCUMENT\_NODE

• `Readonly` **DOCUMENT\_NODE**: ``9``

node is a document.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16217

___

### DOCUMENT\_POSITION\_CONTAINED\_BY

• `Readonly` **DOCUMENT\_POSITION\_CONTAINED\_BY**: ``16``

Set when other is a descendant of node.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16232

___

### DOCUMENT\_POSITION\_CONTAINS

• `Readonly` **DOCUMENT\_POSITION\_CONTAINS**: ``8``

Set when other is an ancestor of node.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16230

___

### DOCUMENT\_POSITION\_DISCONNECTED

• `Readonly` **DOCUMENT\_POSITION\_DISCONNECTED**: ``1``

Set when node and other are not in the same tree.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16224

___

### DOCUMENT\_POSITION\_FOLLOWING

• `Readonly` **DOCUMENT\_POSITION\_FOLLOWING**: ``4``

Set when other is following node.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16228

___

### DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC

• `Readonly` **DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC**: ``32``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16233

___

### DOCUMENT\_POSITION\_PRECEDING

• `Readonly` **DOCUMENT\_POSITION\_PRECEDING**: ``2``

Set when other is preceding node.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16226

___

### DOCUMENT\_TYPE\_NODE

• `Readonly` **DOCUMENT\_TYPE\_NODE**: ``10``

node is a doctype.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16219

___

### ELEMENT\_NODE

• `Readonly` **ELEMENT\_NODE**: ``1``

node is an element.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16204

___

### ENTITY\_NODE

• `Readonly` **ENTITY\_NODE**: ``6``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16211

___

### ENTITY\_REFERENCE\_NODE

• `Readonly` **ENTITY\_REFERENCE\_NODE**: ``5``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16210

___

### NOTATION\_NODE

• `Readonly` **NOTATION\_NODE**: ``12``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16222

___

### PROCESSING\_INSTRUCTION\_NODE

• `Readonly` **PROCESSING\_INSTRUCTION\_NODE**: ``7``

node is a ProcessingInstruction node.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16213

___

### TEXT\_NODE

• `Readonly` **TEXT\_NODE**: ``3``

node is a Text node.

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16207

___

### baseURI

• `Readonly` **baseURI**: `string`

Returns node's node document's document base URL.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/baseURI)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16074

___

### childNodes

• `Readonly` **childNodes**: [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)\>

Returns the children.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/childNodes)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16080

___

### firstChild

• `Readonly` **firstChild**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the first child.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/firstChild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16086

___

### isConnected

• `Readonly` **isConnected**: `boolean`

Returns true if node is connected and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/isConnected)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16092

___

### lastChild

• `Readonly` **lastChild**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the last child.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/lastChild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16098

___

### nextSibling

• `Readonly` **nextSibling**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the next sibling.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nextSibling)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16104

___

### nodeName

• `Readonly` **nodeName**: `string`

Returns a string appropriate for the type of node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeName)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16110

___

### nodeType

• `Readonly` **nodeType**: `number`

Returns the type of node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeType)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16116

___

### nodeValue

• **nodeValue**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeValue)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16118

___

### ownerDocument

• `Readonly` **ownerDocument**: ``null`` \| [`Document`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#document)

Returns the node document. Returns null for documents.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/ownerDocument)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16124

___

### parentElement

• `Readonly` **parentElement**: ``null`` \| [`HTMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlelement)

Returns the parent element.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/parentElement)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16130

___

### parentNode

• `Readonly` **parentNode**: ``null`` \| [`ParentNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode)

Returns the parent.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/parentNode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16136

___

### previousSibling

• `Readonly` **previousSibling**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the previous sibling.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/previousSibling)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16142

___

### textContent

• **textContent**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/textContent)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16144

## Methods

### addEventListener

▸ **addEventListener**(`type`, `callback`, `options?`): `void`

Appends an event listener for events whose type attribute value is type. The callback argument sets the callback that will be invoked when the event is dispatched.

The options argument sets listener-specific options. For compatibility this can be a boolean, in which case the method behaves exactly as if the value was specified as options's capture.

When set to true, options's capture prevents callback from being invoked when the event's eventPhase attribute value is BUBBLING_PHASE. When false (or not present), callback will not be invoked when event's eventPhase attribute value is CAPTURING_PHASE. Either way, callback will be invoked if event's eventPhase attribute value is AT_TARGET.

When set to true, options's passive indicates that the callback will not cancel the event by invoking preventDefault(). This is used to enable performance optimizations described in § 2.8 Observing event listeners.

When set to true, options's once indicates that the callback will only be invoked once after which the event listener will be removed.

If an AbortSignal is passed for options's signal, then the event listener will be removed when signal is aborted.

The event listener is appended to target's event listener list and is not appended if it has the same type, callback, and capture.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/addEventListener)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `callback` | ``null`` \| [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Inherited from

EventTarget.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8211

___

### appendChild

▸ **appendChild**\<`T`\>(`node`): `T`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/appendChild)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | `T` |

#### Returns

`T`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16146

___

### cloneNode

▸ **cloneNode**(`deep?`): [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

Returns a copy of node. If deep is true, the copy also includes the node's descendants.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/cloneNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `deep?` | `boolean` |

#### Returns

[`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16152

___

### compareDocumentPosition

▸ **compareDocumentPosition**(`other`): `number`

Returns a bitmask indicating the position of other relative to node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/compareDocumentPosition)

#### Parameters

| Name | Type |
| :------ | :------ |
| `other` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16158

___

### contains

▸ **contains**(`other`): `boolean`

Returns true if other is an inclusive descendant of node, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/contains)

#### Parameters

| Name | Type |
| :------ | :------ |
| `other` | ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16164

___

### dispatchEvent

▸ **dispatchEvent**(`event`): `boolean`

Dispatches a synthetic event event to target and returns true if either event's cancelable attribute value is false or its preventDefault() method was not invoked, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/dispatchEvent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `Event` |

#### Returns

`boolean`

#### Inherited from

EventTarget.dispatchEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8217

___

### getRootNode

▸ **getRootNode**(`options?`): [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

Returns node's root.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/getRootNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`GetRootNodeOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GetRootNodeOptions) |

#### Returns

[`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16170

___

### hasChildNodes

▸ **hasChildNodes**(): `boolean`

Returns whether node has children.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/hasChildNodes)

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16176

___

### insertBefore

▸ **insertBefore**\<`T`\>(`node`, `child`): `T`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/insertBefore)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | `T` |
| `child` | ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`T`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16178

___

### isDefaultNamespace

▸ **isDefaultNamespace**(`namespace`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/isDefaultNamespace)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16180

___

### isEqualNode

▸ **isEqualNode**(`otherNode`): `boolean`

Returns whether node and otherNode have the same properties.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/isEqualNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `otherNode` | ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16186

___

### isSameNode

▸ **isSameNode**(`otherNode`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/isSameNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `otherNode` | ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16188

___

### lookupNamespaceURI

▸ **lookupNamespaceURI**(`prefix`): ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/lookupNamespaceURI)

#### Parameters

| Name | Type |
| :------ | :------ |
| `prefix` | ``null`` \| `string` |

#### Returns

``null`` \| `string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16190

___

### lookupPrefix

▸ **lookupPrefix**(`namespace`): ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/lookupPrefix)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |

#### Returns

``null`` \| `string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16192

___

### normalize

▸ **normalize**(): `void`

Removes empty exclusive Text nodes and concatenates the data of remaining contiguous exclusive Text nodes into the first of their nodes.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/normalize)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16198

___

### removeChild

▸ **removeChild**\<`T`\>(`child`): `T`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/removeChild)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `child` | `T` |

#### Returns

`T`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16200

___

### removeEventListener

▸ **removeEventListener**(`type`, `callback`, `options?`): `void`

Removes the event listener in target's event listener list with the same type, callback, and options.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/removeEventListener)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `callback` | ``null`` \| [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Inherited from

EventTarget.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8223

___

### replaceChild

▸ **replaceChild**\<`T`\>(`node`, `child`): `T`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/replaceChild)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `child` | `T` |

#### Returns

`T`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16202
