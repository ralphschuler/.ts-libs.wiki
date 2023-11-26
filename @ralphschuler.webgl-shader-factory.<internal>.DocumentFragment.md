# Interface: DocumentFragment

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).DocumentFragment

A minimal document object that has no parent. It is used as a lightweight version of Document that stores a segment of a document structure comprised of nodes just like a standard document. The key difference is that because the document fragment isn't part of the active document tree structure, changes made to the fragment don't affect the document, cause reflow, or incur any performance impact that can occur when changes are made.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DocumentFragment)

## Hierarchy

- [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

- [`NonElementParentNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NonElementParentNode)

- [`ParentNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode)

  ↳ **`DocumentFragment`**

## Table of contents

### Properties

- [ATTRIBUTE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#attribute_node)
- [CDATA\_SECTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#cdata_section_node)
- [COMMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#comment_node)
- [DOCUMENT\_FRAGMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#document_fragment_node)
- [DOCUMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#document_node)
- [DOCUMENT\_POSITION\_CONTAINED\_BY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#document_position_contained_by)
- [DOCUMENT\_POSITION\_CONTAINS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#document_position_contains)
- [DOCUMENT\_POSITION\_DISCONNECTED](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#document_position_disconnected)
- [DOCUMENT\_POSITION\_FOLLOWING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#document_position_following)
- [DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#document_position_implementation_specific)
- [DOCUMENT\_POSITION\_PRECEDING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#document_position_preceding)
- [DOCUMENT\_TYPE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#document_type_node)
- [ELEMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#element_node)
- [ENTITY\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#entity_node)
- [ENTITY\_REFERENCE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#entity_reference_node)
- [NOTATION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#notation_node)
- [PROCESSING\_INSTRUCTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#processing_instruction_node)
- [TEXT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#text_node)
- [baseURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#baseuri)
- [childElementCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#childelementcount)
- [childNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#childnodes)
- [children](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#children)
- [firstChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#firstchild)
- [firstElementChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#firstelementchild)
- [isConnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#isconnected)
- [lastChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#lastchild)
- [lastElementChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#lastelementchild)
- [nextSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#nextsibling)
- [nodeName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#nodename)
- [nodeType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#nodetype)
- [nodeValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#nodevalue)
- [ownerDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#ownerdocument)
- [parentElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#parentelement)
- [parentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#parentnode)
- [previousSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#previoussibling)
- [textContent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#textcontent)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#addeventlistener)
- [append](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#append)
- [appendChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#appendchild)
- [cloneNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#clonenode)
- [compareDocumentPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#comparedocumentposition)
- [contains](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#contains)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#dispatchevent)
- [getElementById](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#getelementbyid)
- [getRootNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#getrootnode)
- [hasChildNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#haschildnodes)
- [insertBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#insertbefore)
- [isDefaultNamespace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#isdefaultnamespace)
- [isEqualNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#isequalnode)
- [isSameNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#issamenode)
- [lookupNamespaceURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#lookupnamespaceuri)
- [lookupPrefix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#lookupprefix)
- [normalize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#normalize)
- [prepend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#prepend)
- [querySelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#queryselector)
- [querySelectorAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#queryselectorall)
- [removeChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#removechild)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#removeeventlistener)
- [replaceChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#replacechild)
- [replaceChildren](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DocumentFragment#replacechildren)

## Properties

### ATTRIBUTE\_NODE

• `Readonly` **ATTRIBUTE\_NODE**: ``2``

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[ATTRIBUTE_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#attribute_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16205

___

### CDATA\_SECTION\_NODE

• `Readonly` **CDATA\_SECTION\_NODE**: ``4``

node is a CDATASection node.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[CDATA_SECTION_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#cdata_section_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16209

___

### COMMENT\_NODE

• `Readonly` **COMMENT\_NODE**: ``8``

node is a Comment node.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[COMMENT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#comment_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16215

___

### DOCUMENT\_FRAGMENT\_NODE

• `Readonly` **DOCUMENT\_FRAGMENT\_NODE**: ``11``

node is a DocumentFragment node.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[DOCUMENT_FRAGMENT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#document_fragment_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16221

___

### DOCUMENT\_NODE

• `Readonly` **DOCUMENT\_NODE**: ``9``

node is a document.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[DOCUMENT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#document_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16217

___

### DOCUMENT\_POSITION\_CONTAINED\_BY

• `Readonly` **DOCUMENT\_POSITION\_CONTAINED\_BY**: ``16``

Set when other is a descendant of node.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[DOCUMENT_POSITION_CONTAINED_BY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#document_position_contained_by)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16232

___

### DOCUMENT\_POSITION\_CONTAINS

• `Readonly` **DOCUMENT\_POSITION\_CONTAINS**: ``8``

Set when other is an ancestor of node.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[DOCUMENT_POSITION_CONTAINS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#document_position_contains)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16230

___

### DOCUMENT\_POSITION\_DISCONNECTED

• `Readonly` **DOCUMENT\_POSITION\_DISCONNECTED**: ``1``

Set when node and other are not in the same tree.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[DOCUMENT_POSITION_DISCONNECTED](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#document_position_disconnected)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16224

___

### DOCUMENT\_POSITION\_FOLLOWING

• `Readonly` **DOCUMENT\_POSITION\_FOLLOWING**: ``4``

Set when other is following node.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[DOCUMENT_POSITION_FOLLOWING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#document_position_following)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16228

___

### DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC

• `Readonly` **DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC**: ``32``

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[DOCUMENT_POSITION_IMPLEMENTATION_SPECIFIC](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#document_position_implementation_specific)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16233

___

### DOCUMENT\_POSITION\_PRECEDING

• `Readonly` **DOCUMENT\_POSITION\_PRECEDING**: ``2``

Set when other is preceding node.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[DOCUMENT_POSITION_PRECEDING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#document_position_preceding)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16226

___

### DOCUMENT\_TYPE\_NODE

• `Readonly` **DOCUMENT\_TYPE\_NODE**: ``10``

node is a doctype.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[DOCUMENT_TYPE_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#document_type_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16219

___

### ELEMENT\_NODE

• `Readonly` **ELEMENT\_NODE**: ``1``

node is an element.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[ELEMENT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#element_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16204

___

### ENTITY\_NODE

• `Readonly` **ENTITY\_NODE**: ``6``

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[ENTITY_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#entity_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16211

___

### ENTITY\_REFERENCE\_NODE

• `Readonly` **ENTITY\_REFERENCE\_NODE**: ``5``

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[ENTITY_REFERENCE_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#entity_reference_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16210

___

### NOTATION\_NODE

• `Readonly` **NOTATION\_NODE**: ``12``

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[NOTATION_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#notation_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16222

___

### PROCESSING\_INSTRUCTION\_NODE

• `Readonly` **PROCESSING\_INSTRUCTION\_NODE**: ``7``

node is a ProcessingInstruction node.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[PROCESSING_INSTRUCTION_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#processing_instruction_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16213

___

### TEXT\_NODE

• `Readonly` **TEXT\_NODE**: ``3``

node is a Text node.

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[TEXT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#text_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16207

___

### baseURI

• `Readonly` **baseURI**: `string`

Returns node's node document's document base URL.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/baseURI)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[baseURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#baseuri)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16074

___

### childElementCount

• `Readonly` **childElementCount**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/childElementCount)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[childElementCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#childelementcount)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16763

___

### childNodes

• `Readonly` **childNodes**: [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)\>

Returns the children.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/childNodes)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[childNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#childnodes)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16080

___

### children

• `Readonly` **children**: [`HTMLCollection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlcollection)

Returns the child elements.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/children)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[children](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#children)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16769

___

### firstChild

• `Readonly` **firstChild**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the first child.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/firstChild)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[firstChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#firstchild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16086

___

### firstElementChild

• `Readonly` **firstElementChild**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the first child that is an element, and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/firstElementChild)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[firstElementChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#firstelementchild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16775

___

### isConnected

• `Readonly` **isConnected**: `boolean`

Returns true if node is connected and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/isConnected)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[isConnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#isconnected)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16092

___

### lastChild

• `Readonly` **lastChild**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the last child.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/lastChild)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[lastChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#lastchild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16098

___

### lastElementChild

• `Readonly` **lastElementChild**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the last child that is an element, and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/lastElementChild)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[lastElementChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#lastelementchild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16781

___

### nextSibling

• `Readonly` **nextSibling**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the next sibling.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nextSibling)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[nextSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#nextsibling)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16104

___

### nodeName

• `Readonly` **nodeName**: `string`

Returns a string appropriate for the type of node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeName)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[nodeName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#nodename)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16110

___

### nodeType

• `Readonly` **nodeType**: `number`

Returns the type of node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeType)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[nodeType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#nodetype)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16116

___

### nodeValue

• **nodeValue**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeValue)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[nodeValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#nodevalue)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16118

___

### ownerDocument

• `Readonly` **ownerDocument**: [`Document`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#document)

Returns the node document. Returns null for documents.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/ownerDocument)

#### Overrides

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[ownerDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#ownerdocument)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7386

___

### parentElement

• `Readonly` **parentElement**: ``null`` \| [`HTMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlelement)

Returns the parent element.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/parentElement)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[parentElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#parentelement)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16130

___

### parentNode

• `Readonly` **parentNode**: ``null`` \| [`ParentNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode)

Returns the parent.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/parentNode)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[parentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#parentnode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16136

___

### previousSibling

• `Readonly` **previousSibling**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the previous sibling.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/previousSibling)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[previousSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#previoussibling)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16142

___

### textContent

• **textContent**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/textContent)

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[textContent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#textcontent)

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

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#addeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8211

___

### append

▸ **append**(`...nodes`): `void`

Inserts nodes after the last child of node, while replacing strings in nodes with equivalent Text nodes.

Throws a "HierarchyRequestError" DOMException if the constraints of the node tree are violated.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/append)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...nodes` | (`string` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node))[] |

#### Returns

`void`

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[append](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#append)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16789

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[appendChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#appendchild)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[cloneNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#clonenode)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[compareDocumentPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#comparedocumentposition)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[contains](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#contains)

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

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#dispatchevent)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8217

___

### getElementById

▸ **getElementById**(`elementId`): ``null`` \| [`HTMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlelement)

Returns the first element within node's descendants whose ID is elementId.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/getElementById)

#### Parameters

| Name | Type |
| :------ | :------ |
| `elementId` | `string` |

#### Returns

``null`` \| [`HTMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlelement)

#### Overrides

[NonElementParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NonElementParentNode).[getElementById](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NonElementParentNode#getelementbyid)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7387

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[getRootNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#getrootnode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16170

___

### hasChildNodes

▸ **hasChildNodes**(): `boolean`

Returns whether node has children.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/hasChildNodes)

#### Returns

`boolean`

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[hasChildNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#haschildnodes)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[insertBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#insertbefore)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[isDefaultNamespace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#isdefaultnamespace)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[isEqualNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#isequalnode)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[isSameNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#issamenode)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[lookupNamespaceURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#lookupnamespaceuri)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[lookupPrefix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#lookupprefix)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16192

___

### normalize

▸ **normalize**(): `void`

Removes empty exclusive Text nodes and concatenates the data of remaining contiguous exclusive Text nodes into the first of their nodes.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/normalize)

#### Returns

`void`

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[normalize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#normalize)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16198

___

### prepend

▸ **prepend**(`...nodes`): `void`

Inserts nodes before the first child of node, while replacing strings in nodes with equivalent Text nodes.

Throws a "HierarchyRequestError" DOMException if the constraints of the node tree are violated.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/prepend)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...nodes` | (`string` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node))[] |

#### Returns

`void`

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[prepend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#prepend)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16797

___

### querySelector

▸ **querySelector**\<`K`\>(`selectors`): ``null`` \| [`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap)[`K`]

Returns the first element that is a descendant of node that matches selectors.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/querySelector)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `K` |

#### Returns

``null`` \| [`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap)[`K`]

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselector)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16803

▸ **querySelector**\<`K`\>(`selectors`): ``null`` \| [`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap)[`K`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `K` |

#### Returns

``null`` \| [`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap)[`K`]

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselector)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16804

▸ **querySelector**\<`K`\>(`selectors`): ``null`` \| [`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap)[`K`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `K` |

#### Returns

``null`` \| [`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap)[`K`]

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselector)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16805

▸ **querySelector**\<`K`\>(`selectors`): ``null`` \| [`HTMLElementDeprecatedTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementDeprecatedTagNameMap)[`K`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`HTMLElementDeprecatedTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementDeprecatedTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `K` |

#### Returns

``null`` \| [`HTMLElementDeprecatedTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementDeprecatedTagNameMap)[`K`]

**`Deprecated`**

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselector)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16807

▸ **querySelector**\<`E`\>(`selectors`): ``null`` \| `E`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) = [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `string` |

#### Returns

``null`` \| `E`

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselector)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16808

___

### querySelectorAll

▸ **querySelectorAll**\<`K`\>(`selectors`): [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap)[`K`]\>

Returns all element descendants of node that match selectors.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/querySelectorAll)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `K` |

#### Returns

[`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap)[`K`]\>

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelectorAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselectorall)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16814

▸ **querySelectorAll**\<`K`\>(`selectors`): [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap)[`K`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `K` |

#### Returns

[`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap)[`K`]\>

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelectorAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselectorall)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16815

▸ **querySelectorAll**\<`K`\>(`selectors`): [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap)[`K`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `K` |

#### Returns

[`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap)[`K`]\>

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelectorAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselectorall)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16816

▸ **querySelectorAll**\<`K`\>(`selectors`): [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`HTMLElementDeprecatedTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementDeprecatedTagNameMap)[`K`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`HTMLElementDeprecatedTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementDeprecatedTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `K` |

#### Returns

[`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`HTMLElementDeprecatedTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementDeprecatedTagNameMap)[`K`]\>

**`Deprecated`**

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelectorAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselectorall)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16818

▸ **querySelectorAll**\<`E`\>(`selectors`): [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<`E`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) = [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `string` |

#### Returns

[`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<`E`\>

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[querySelectorAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#queryselectorall)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16819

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[removeChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#removechild)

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

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#removeeventlistener)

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

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[replaceChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#replacechild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16202

___

### replaceChildren

▸ **replaceChildren**(`...nodes`): `void`

Replace all children of node with nodes, while replacing strings in nodes with equivalent Text nodes.

Throws a "HierarchyRequestError" DOMException if the constraints of the node tree are violated.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/replaceChildren)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...nodes` | (`string` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node))[] |

#### Returns

`void`

#### Inherited from

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[replaceChildren](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#replacechildren)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16827
