# Interface: CharacterData

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CharacterData

The CharacterData abstract interface represents a Node object that contains characters. This is an abstract interface, meaning there aren't any object of type CharacterData: it is implemented by other interfaces, like Text, Comment, or ProcessingInstruction which aren't abstract.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData)

## Hierarchy

- [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

- [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

- [`NonDocumentTypeChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NonDocumentTypeChildNode)

  ↳ **`CharacterData`**

## Table of contents

### Properties

- [ATTRIBUTE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#attribute_node)
- [CDATA\_SECTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#cdata_section_node)
- [COMMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#comment_node)
- [DOCUMENT\_FRAGMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#document_fragment_node)
- [DOCUMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#document_node)
- [DOCUMENT\_POSITION\_CONTAINED\_BY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#document_position_contained_by)
- [DOCUMENT\_POSITION\_CONTAINS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#document_position_contains)
- [DOCUMENT\_POSITION\_DISCONNECTED](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#document_position_disconnected)
- [DOCUMENT\_POSITION\_FOLLOWING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#document_position_following)
- [DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#document_position_implementation_specific)
- [DOCUMENT\_POSITION\_PRECEDING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#document_position_preceding)
- [DOCUMENT\_TYPE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#document_type_node)
- [ELEMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#element_node)
- [ENTITY\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#entity_node)
- [ENTITY\_REFERENCE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#entity_reference_node)
- [NOTATION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#notation_node)
- [PROCESSING\_INSTRUCTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#processing_instruction_node)
- [TEXT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#text_node)
- [baseURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#baseuri)
- [childNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#childnodes)
- [data](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#data)
- [firstChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#firstchild)
- [isConnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#isconnected)
- [lastChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#lastchild)
- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#length)
- [nextElementSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#nextelementsibling)
- [nextSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#nextsibling)
- [nodeName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#nodename)
- [nodeType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#nodetype)
- [nodeValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#nodevalue)
- [ownerDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#ownerdocument)
- [parentElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#parentelement)
- [parentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#parentnode)
- [previousElementSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#previouselementsibling)
- [previousSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#previoussibling)
- [textContent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#textcontent)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#addeventlistener)
- [after](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#after)
- [appendChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#appendchild)
- [appendData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#appenddata)
- [before](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#before)
- [cloneNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#clonenode)
- [compareDocumentPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#comparedocumentposition)
- [contains](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#contains)
- [deleteData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#deletedata)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#dispatchevent)
- [getRootNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#getrootnode)
- [hasChildNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#haschildnodes)
- [insertBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#insertbefore)
- [insertData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#insertdata)
- [isDefaultNamespace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#isdefaultnamespace)
- [isEqualNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#isequalnode)
- [isSameNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#issamenode)
- [lookupNamespaceURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#lookupnamespaceuri)
- [lookupPrefix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#lookupprefix)
- [normalize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#normalize)
- [remove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#remove)
- [removeChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#removechild)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#removeeventlistener)
- [replaceChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#replacechild)
- [replaceData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#replacedata)
- [replaceWith](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#replacewith)
- [substringData](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CharacterData#substringdata)

## Properties

### ATTRIBUTE\_NODE

• `Readonly` **ATTRIBUTE\_NODE**: ``2``

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[ATTRIBUTE_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#attribute_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16205

___

### CDATA\_SECTION\_NODE

• `Readonly` **CDATA\_SECTION\_NODE**: ``4``

node is a CDATASection node.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[CDATA_SECTION_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#cdata_section_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16209

___

### COMMENT\_NODE

• `Readonly` **COMMENT\_NODE**: ``8``

node is a Comment node.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[COMMENT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#comment_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16215

___

### DOCUMENT\_FRAGMENT\_NODE

• `Readonly` **DOCUMENT\_FRAGMENT\_NODE**: ``11``

node is a DocumentFragment node.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[DOCUMENT_FRAGMENT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#document_fragment_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16221

___

### DOCUMENT\_NODE

• `Readonly` **DOCUMENT\_NODE**: ``9``

node is a document.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[DOCUMENT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#document_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16217

___

### DOCUMENT\_POSITION\_CONTAINED\_BY

• `Readonly` **DOCUMENT\_POSITION\_CONTAINED\_BY**: ``16``

Set when other is a descendant of node.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[DOCUMENT_POSITION_CONTAINED_BY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#document_position_contained_by)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16232

___

### DOCUMENT\_POSITION\_CONTAINS

• `Readonly` **DOCUMENT\_POSITION\_CONTAINS**: ``8``

Set when other is an ancestor of node.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[DOCUMENT_POSITION_CONTAINS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#document_position_contains)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16230

___

### DOCUMENT\_POSITION\_DISCONNECTED

• `Readonly` **DOCUMENT\_POSITION\_DISCONNECTED**: ``1``

Set when node and other are not in the same tree.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[DOCUMENT_POSITION_DISCONNECTED](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#document_position_disconnected)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16224

___

### DOCUMENT\_POSITION\_FOLLOWING

• `Readonly` **DOCUMENT\_POSITION\_FOLLOWING**: ``4``

Set when other is following node.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[DOCUMENT_POSITION_FOLLOWING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#document_position_following)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16228

___

### DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC

• `Readonly` **DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC**: ``32``

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[DOCUMENT_POSITION_IMPLEMENTATION_SPECIFIC](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#document_position_implementation_specific)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16233

___

### DOCUMENT\_POSITION\_PRECEDING

• `Readonly` **DOCUMENT\_POSITION\_PRECEDING**: ``2``

Set when other is preceding node.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[DOCUMENT_POSITION_PRECEDING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#document_position_preceding)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16226

___

### DOCUMENT\_TYPE\_NODE

• `Readonly` **DOCUMENT\_TYPE\_NODE**: ``10``

node is a doctype.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[DOCUMENT_TYPE_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#document_type_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16219

___

### ELEMENT\_NODE

• `Readonly` **ELEMENT\_NODE**: ``1``

node is an element.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[ELEMENT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#element_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16204

___

### ENTITY\_NODE

• `Readonly` **ENTITY\_NODE**: ``6``

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[ENTITY_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#entity_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16211

___

### ENTITY\_REFERENCE\_NODE

• `Readonly` **ENTITY\_REFERENCE\_NODE**: ``5``

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[ENTITY_REFERENCE_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#entity_reference_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16210

___

### NOTATION\_NODE

• `Readonly` **NOTATION\_NODE**: ``12``

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[NOTATION_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#notation_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16222

___

### PROCESSING\_INSTRUCTION\_NODE

• `Readonly` **PROCESSING\_INSTRUCTION\_NODE**: ``7``

node is a ProcessingInstruction node.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[PROCESSING_INSTRUCTION_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#processing_instruction_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16213

___

### TEXT\_NODE

• `Readonly` **TEXT\_NODE**: ``3``

node is a Text node.

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[TEXT_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#text_node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16207

___

### baseURI

• `Readonly` **baseURI**: `string`

Returns node's node document's document base URL.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/baseURI)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[baseURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#baseuri)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16074

___

### childNodes

• `Readonly` **childNodes**: [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)\>

Returns the children.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/childNodes)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[childNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#childnodes)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16080

___

### data

• **data**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/data)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5570

___

### firstChild

• `Readonly` **firstChild**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the first child.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/firstChild)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[firstChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#firstchild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16086

___

### isConnected

• `Readonly` **isConnected**: `boolean`

Returns true if node is connected and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/isConnected)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[isConnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#isconnected)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16092

___

### lastChild

• `Readonly` **lastChild**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the last child.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/lastChild)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[lastChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#lastchild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16098

___

### length

• `Readonly` **length**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5572

___

### nextElementSibling

• `Readonly` **nextElementSibling**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the first following sibling that is an element, and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/nextElementSibling)

#### Inherited from

[NonDocumentTypeChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NonDocumentTypeChildNode).[nextElementSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NonDocumentTypeChildNode#nextelementsibling)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16354

___

### nextSibling

• `Readonly` **nextSibling**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the next sibling.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nextSibling)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[nextSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#nextsibling)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16104

___

### nodeName

• `Readonly` **nodeName**: `string`

Returns a string appropriate for the type of node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeName)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[nodeName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#nodename)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16110

___

### nodeType

• `Readonly` **nodeType**: `number`

Returns the type of node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeType)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[nodeType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#nodetype)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16116

___

### nodeValue

• **nodeValue**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeValue)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[nodeValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#nodevalue)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16118

___

### ownerDocument

• `Readonly` **ownerDocument**: [`Document`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#document)

Returns the node document. Returns null for documents.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/ownerDocument)

#### Overrides

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[ownerDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#ownerdocument)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5573

___

### parentElement

• `Readonly` **parentElement**: ``null`` \| [`HTMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlelement)

Returns the parent element.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/parentElement)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[parentElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#parentelement)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16130

___

### parentNode

• `Readonly` **parentNode**: ``null`` \| [`ParentNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode)

Returns the parent.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/parentNode)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[parentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#parentnode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16136

___

### previousElementSibling

• `Readonly` **previousElementSibling**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the first preceding sibling that is an element, and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/previousElementSibling)

#### Inherited from

[NonDocumentTypeChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NonDocumentTypeChildNode).[previousElementSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NonDocumentTypeChildNode#previouselementsibling)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16360

___

### previousSibling

• `Readonly` **previousSibling**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the previous sibling.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/previousSibling)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[previousSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#previoussibling)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16142

___

### textContent

• **textContent**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/textContent)

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[textContent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#textcontent)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#addeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8211

___

### after

▸ **after**(`...nodes`): `void`

Inserts nodes just after node, while replacing strings in nodes with equivalent Text nodes.

Throws a "HierarchyRequestError" DOMException if the constraints of the node tree are violated.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/after)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...nodes` | (`string` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node))[] |

#### Returns

`void`

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[after](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#after)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5599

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[appendChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#appendchild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16146

___

### appendData

▸ **appendData**(`data`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/appendData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5575

___

### before

▸ **before**(`...nodes`): `void`

Inserts nodes just before node, while replacing strings in nodes with equivalent Text nodes.

Throws a "HierarchyRequestError" DOMException if the constraints of the node tree are violated.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/before)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...nodes` | (`string` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node))[] |

#### Returns

`void`

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[before](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#before)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5607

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[cloneNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#clonenode)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[compareDocumentPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#comparedocumentposition)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[contains](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#contains)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16164

___

### deleteData

▸ **deleteData**(`offset`, `count`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/deleteData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `offset` | `number` |
| `count` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5577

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#dispatchevent)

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

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[getRootNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#getrootnode)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[hasChildNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#haschildnodes)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[insertBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#insertbefore)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16178

___

### insertData

▸ **insertData**(`offset`, `data`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/insertData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `offset` | `number` |
| `data` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5579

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[isDefaultNamespace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#isdefaultnamespace)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[isEqualNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#isequalnode)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[isSameNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#issamenode)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[lookupNamespaceURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#lookupnamespaceuri)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[lookupPrefix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#lookupprefix)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[normalize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#normalize)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16198

___

### remove

▸ **remove**(): `void`

Removes node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/remove)

#### Returns

`void`

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[remove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#remove)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5613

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[removeChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#removechild)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#removeeventlistener)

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

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[replaceChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#replacechild)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16202

___

### replaceData

▸ **replaceData**(`offset`, `count`, `data`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/replaceData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `offset` | `number` |
| `count` | `number` |
| `data` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5581

___

### replaceWith

▸ **replaceWith**(`...nodes`): `void`

Replaces node with nodes, while replacing strings in nodes with equivalent Text nodes.

Throws a "HierarchyRequestError" DOMException if the constraints of the node tree are violated.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/replaceWith)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...nodes` | (`string` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node))[] |

#### Returns

`void`

#### Inherited from

[ChildNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode).[replaceWith](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode#replacewith)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5621

___

### substringData

▸ **substringData**(`offset`, `count`): `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/substringData)

#### Parameters

| Name | Type |
| :------ | :------ |
| `offset` | `number` |
| `count` | `number` |

#### Returns

`string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5583
