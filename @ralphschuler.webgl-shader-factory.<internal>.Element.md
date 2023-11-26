# Interface: Element

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Element

Element is the most general base class from which all objects in a Document inherit. It only has methods and properties common to all kinds of elements. More specific classes inherit from Element.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element)

## Hierarchy

- [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

- [`ARIAMixin`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin)

- [`Animatable`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animatable)

- [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

- [`InnerHTML`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InnerHTML)

- [`NonDocumentTypeChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NonDocumentTypeChildNode)

- [`ParentNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode)

- [`Slottable`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Slottable)

  ↳ **`Element`**

## Table of contents

### Properties

- [ATTRIBUTE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#attribute_node)
- [CDATA\_SECTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#cdata_section_node)
- [COMMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#comment_node)
- [DOCUMENT\_FRAGMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#document_fragment_node)
- [DOCUMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#document_node)
- [DOCUMENT\_POSITION\_CONTAINED\_BY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#document_position_contained_by)
- [DOCUMENT\_POSITION\_CONTAINS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#document_position_contains)
- [DOCUMENT\_POSITION\_DISCONNECTED](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#document_position_disconnected)
- [DOCUMENT\_POSITION\_FOLLOWING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#document_position_following)
- [DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#document_position_implementation_specific)
- [DOCUMENT\_POSITION\_PRECEDING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#document_position_preceding)
- [DOCUMENT\_TYPE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#document_type_node)
- [ELEMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#element_node)
- [ENTITY\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#entity_node)
- [ENTITY\_REFERENCE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#entity_reference_node)
- [NOTATION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#notation_node)
- [PROCESSING\_INSTRUCTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#processing_instruction_node)
- [TEXT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#text_node)
- [ariaAtomic](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariaatomic)
- [ariaAutoComplete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariaautocomplete)
- [ariaBusy](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariabusy)
- [ariaChecked](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariachecked)
- [ariaColCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariacolcount)
- [ariaColIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariacolindex)
- [ariaColSpan](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariacolspan)
- [ariaCurrent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariacurrent)
- [ariaDisabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariadisabled)
- [ariaExpanded](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariaexpanded)
- [ariaHasPopup](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariahaspopup)
- [ariaHidden](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariahidden)
- [ariaInvalid](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariainvalid)
- [ariaKeyShortcuts](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariakeyshortcuts)
- [ariaLabel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#arialabel)
- [ariaLevel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#arialevel)
- [ariaLive](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#arialive)
- [ariaModal](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariamodal)
- [ariaMultiLine](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariamultiline)
- [ariaMultiSelectable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariamultiselectable)
- [ariaOrientation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariaorientation)
- [ariaPlaceholder](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariaplaceholder)
- [ariaPosInSet](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariaposinset)
- [ariaPressed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariapressed)
- [ariaReadOnly](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariareadonly)
- [ariaRequired](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariarequired)
- [ariaRoleDescription](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariaroledescription)
- [ariaRowCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariarowcount)
- [ariaRowIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariarowindex)
- [ariaRowSpan](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariarowspan)
- [ariaSelected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariaselected)
- [ariaSetSize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariasetsize)
- [ariaSort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariasort)
- [ariaValueMax](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariavaluemax)
- [ariaValueMin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariavaluemin)
- [ariaValueNow](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariavaluenow)
- [ariaValueText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ariavaluetext)
- [assignedSlot](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#assignedslot)
- [attributes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#attributes)
- [baseURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#baseuri)
- [childElementCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#childelementcount)
- [childNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#childnodes)
- [children](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#children)
- [classList](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#classlist)
- [className](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#classname)
- [clientHeight](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#clientheight)
- [clientLeft](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#clientleft)
- [clientTop](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#clienttop)
- [clientWidth](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#clientwidth)
- [firstChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#firstchild)
- [firstElementChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#firstelementchild)
- [id](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#id)
- [innerHTML](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#innerhtml)
- [isConnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#isconnected)
- [lastChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#lastchild)
- [lastElementChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#lastelementchild)
- [localName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#localname)
- [namespaceURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#namespaceuri)
- [nextElementSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#nextelementsibling)
- [nextSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#nextsibling)
- [nodeName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#nodename)
- [nodeType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#nodetype)
- [nodeValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#nodevalue)
- [onfullscreenchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#onfullscreenchange)
- [onfullscreenerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#onfullscreenerror)
- [outerHTML](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#outerhtml)
- [ownerDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#ownerdocument)
- [parentElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#parentelement)
- [parentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#parentnode)
- [part](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#part)
- [prefix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#prefix)
- [previousElementSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#previouselementsibling)
- [previousSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#previoussibling)
- [role](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#role)
- [scrollHeight](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#scrollheight)
- [scrollLeft](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#scrollleft)
- [scrollTop](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#scrolltop)
- [scrollWidth](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#scrollwidth)
- [shadowRoot](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#shadowroot)
- [slot](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#slot)
- [tagName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#tagname)
- [textContent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#textcontent)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#addeventlistener)
- [after](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#after)
- [animate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#animate)
- [append](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#append)
- [appendChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#appendchild)
- [attachShadow](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#attachshadow)
- [before](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#before)
- [checkVisibility](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#checkvisibility)
- [cloneNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#clonenode)
- [closest](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#closest)
- [compareDocumentPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#comparedocumentposition)
- [computedStyleMap](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#computedstylemap)
- [contains](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#contains)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#dispatchevent)
- [getAnimations](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getanimations)
- [getAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getattribute)
- [getAttributeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getattributens)
- [getAttributeNames](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getattributenames)
- [getAttributeNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getattributenode)
- [getAttributeNodeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getattributenodens)
- [getBoundingClientRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getboundingclientrect)
- [getClientRects](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getclientrects)
- [getElementsByClassName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getelementsbyclassname)
- [getElementsByTagName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getelementsbytagname)
- [getElementsByTagNameNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getelementsbytagnamens)
- [getRootNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#getrootnode)
- [hasAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#hasattribute)
- [hasAttributeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#hasattributens)
- [hasAttributes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#hasattributes)
- [hasChildNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#haschildnodes)
- [hasPointerCapture](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#haspointercapture)
- [insertAdjacentElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#insertadjacentelement)
- [insertAdjacentHTML](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#insertadjacenthtml)
- [insertAdjacentText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#insertadjacenttext)
- [insertBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#insertbefore)
- [isDefaultNamespace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#isdefaultnamespace)
- [isEqualNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#isequalnode)
- [isSameNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#issamenode)
- [lookupNamespaceURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#lookupnamespaceuri)
- [lookupPrefix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#lookupprefix)
- [matches](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#matches)
- [normalize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#normalize)
- [prepend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#prepend)
- [querySelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#queryselector)
- [querySelectorAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#queryselectorall)
- [releasePointerCapture](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#releasepointercapture)
- [remove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#remove)
- [removeAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#removeattribute)
- [removeAttributeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#removeattributens)
- [removeAttributeNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#removeattributenode)
- [removeChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#removechild)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#removeeventlistener)
- [replaceChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#replacechild)
- [replaceChildren](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#replacechildren)
- [replaceWith](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#replacewith)
- [requestFullscreen](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#requestfullscreen)
- [requestPointerLock](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#requestpointerlock)
- [scroll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#scroll)
- [scrollBy](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#scrollby)
- [scrollIntoView](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#scrollintoview)
- [scrollTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#scrollto)
- [setAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#setattribute)
- [setAttributeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#setattributens)
- [setAttributeNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#setattributenode)
- [setAttributeNodeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#setattributenodens)
- [setPointerCapture](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#setpointercapture)
- [toggleAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#toggleattribute)
- [webkitMatchesSelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Element#webkitmatchesselector)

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

### ariaAtomic

• **ariaAtomic**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaAtomic)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaAtomic](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariaatomic)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2209

___

### ariaAutoComplete

• **ariaAutoComplete**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaAutoComplete)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaAutoComplete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariaautocomplete)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2211

___

### ariaBusy

• **ariaBusy**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaBusy)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaBusy](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariabusy)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2213

___

### ariaChecked

• **ariaChecked**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaChecked)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaChecked](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariachecked)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2215

___

### ariaColCount

• **ariaColCount**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaColCount)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaColCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariacolcount)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2217

___

### ariaColIndex

• **ariaColIndex**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaColIndex)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaColIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariacolindex)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2219

___

### ariaColSpan

• **ariaColSpan**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaColSpan)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaColSpan](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariacolspan)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2221

___

### ariaCurrent

• **ariaCurrent**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaCurrent)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaCurrent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariacurrent)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2223

___

### ariaDisabled

• **ariaDisabled**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaDisabled)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaDisabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariadisabled)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2225

___

### ariaExpanded

• **ariaExpanded**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaExpanded)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaExpanded](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariaexpanded)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2227

___

### ariaHasPopup

• **ariaHasPopup**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaHasPopup)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaHasPopup](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariahaspopup)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2229

___

### ariaHidden

• **ariaHidden**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaHidden)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaHidden](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariahidden)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2231

___

### ariaInvalid

• **ariaInvalid**: ``null`` \| `string`

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaInvalid](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariainvalid)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2232

___

### ariaKeyShortcuts

• **ariaKeyShortcuts**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaKeyShortcuts)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaKeyShortcuts](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariakeyshortcuts)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2234

___

### ariaLabel

• **ariaLabel**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaLabel)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaLabel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#arialabel)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2236

___

### ariaLevel

• **ariaLevel**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaLevel)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaLevel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#arialevel)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2238

___

### ariaLive

• **ariaLive**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaLive)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaLive](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#arialive)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2240

___

### ariaModal

• **ariaModal**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaModal)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaModal](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariamodal)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2242

___

### ariaMultiLine

• **ariaMultiLine**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaMultiLine)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaMultiLine](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariamultiline)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2244

___

### ariaMultiSelectable

• **ariaMultiSelectable**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaMultiSelectable)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaMultiSelectable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariamultiselectable)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2246

___

### ariaOrientation

• **ariaOrientation**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaOrientation)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaOrientation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariaorientation)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2248

___

### ariaPlaceholder

• **ariaPlaceholder**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaPlaceholder)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaPlaceholder](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariaplaceholder)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2250

___

### ariaPosInSet

• **ariaPosInSet**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaPosInSet)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaPosInSet](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariaposinset)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2252

___

### ariaPressed

• **ariaPressed**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaPressed)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaPressed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariapressed)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2254

___

### ariaReadOnly

• **ariaReadOnly**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaReadOnly)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaReadOnly](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariareadonly)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2256

___

### ariaRequired

• **ariaRequired**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRequired)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaRequired](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariarequired)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2258

___

### ariaRoleDescription

• **ariaRoleDescription**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRoleDescription)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaRoleDescription](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariaroledescription)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2260

___

### ariaRowCount

• **ariaRowCount**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRowCount)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaRowCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariarowcount)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2262

___

### ariaRowIndex

• **ariaRowIndex**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRowIndex)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaRowIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariarowindex)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2264

___

### ariaRowSpan

• **ariaRowSpan**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRowSpan)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaRowSpan](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariarowspan)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2266

___

### ariaSelected

• **ariaSelected**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaSelected)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaSelected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariaselected)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2268

___

### ariaSetSize

• **ariaSetSize**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaSetSize)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaSetSize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariasetsize)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2270

___

### ariaSort

• **ariaSort**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaSort)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaSort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariasort)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2272

___

### ariaValueMax

• **ariaValueMax**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaValueMax)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaValueMax](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariavaluemax)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2274

___

### ariaValueMin

• **ariaValueMin**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaValueMin)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaValueMin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariavaluemin)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2276

___

### ariaValueNow

• **ariaValueNow**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaValueNow)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaValueNow](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariavaluenow)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2278

___

### ariaValueText

• **ariaValueText**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaValueText)

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[ariaValueText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#ariavaluetext)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2280

___

### assignedSlot

• `Readonly` **assignedSlot**: ``null`` \| [`HTMLSlotElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlslotelement)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/assignedSlot)

#### Inherited from

[Slottable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Slottable).[assignedSlot](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Slottable#assignedslot)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21296

___

### attributes

• `Readonly` **attributes**: [`NamedNodeMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#namednodemap)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/attributes)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7600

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

### classList

• `Readonly` **classList**: [`DOMTokenList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domtokenlist)

Allows for manipulation of element's class content attribute as a set of whitespace-separated tokens through a DOMTokenList object.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/classList)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7606

___

### className

• **className**: `string`

Returns the value of element's class content attribute. Can be set to change it.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/className)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7612

___

### clientHeight

• `Readonly` **clientHeight**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/clientHeight)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7614

___

### clientLeft

• `Readonly` **clientLeft**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/clientLeft)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7616

___

### clientTop

• `Readonly` **clientTop**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/clientTop)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7618

___

### clientWidth

• `Readonly` **clientWidth**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/clientWidth)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7620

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

### id

• **id**: `string`

Returns the value of element's id content attribute. Can be set to change it.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/id)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7626

___

### innerHTML

• **innerHTML**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/innerHTML)

#### Inherited from

[InnerHTML](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InnerHTML).[innerHTML](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InnerHTML#innerhtml)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14279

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

### localName

• `Readonly` **localName**: `string`

Returns the local name.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/localName)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7632

___

### namespaceURI

• `Readonly` **namespaceURI**: ``null`` \| `string`

Returns the namespace.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/namespaceURI)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7638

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

### onfullscreenchange

• **onfullscreenchange**: ``null`` \| (`this`: [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/fullscreenchange_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7640

___

### onfullscreenerror

• **onfullscreenerror**: ``null`` \| (`this`: [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/fullscreenerror_event)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7642

___

### outerHTML

• **outerHTML**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/outerHTML)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7644

___

### ownerDocument

• `Readonly` **ownerDocument**: [`Document`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#document)

Returns the node document. Returns null for documents.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/ownerDocument)

#### Overrides

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[ownerDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#ownerdocument)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7645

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

### part

• `Readonly` **part**: [`DOMTokenList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domtokenlist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/part)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7647

___

### prefix

• `Readonly` **prefix**: ``null`` \| `string`

Returns the namespace prefix.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/prefix)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7653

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

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[previousSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#previoussibling)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16142

___

### role

• **role**: ``null`` \| `string`

#### Inherited from

[ARIAMixin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin).[role](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ARIAMixin#role)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2281

___

### scrollHeight

• `Readonly` **scrollHeight**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollHeight)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7655

___

### scrollLeft

• **scrollLeft**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollLeft)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7657

___

### scrollTop

• **scrollTop**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollTop)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7659

___

### scrollWidth

• `Readonly` **scrollWidth**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollWidth)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7661

___

### shadowRoot

• `Readonly` **shadowRoot**: ``null`` \| [`ShadowRoot`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#shadowroot)

Returns element's shadow root, if any, and if shadow root's mode is "open", and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/shadowRoot)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7667

___

### slot

• **slot**: `string`

Returns the value of element's slot content attribute. Can be set to change it.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/slot)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7673

___

### tagName

• `Readonly` **tagName**: `string`

Returns the HTML-uppercased qualified name.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/tagName)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7679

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

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

Appends an event listener for events whose type attribute value is type. The callback argument sets the callback that will be invoked when the event is dispatched.

The options argument sets listener-specific options. For compatibility this can be a boolean, in which case the method behaves exactly as if the value was specified as options's capture.

When set to true, options's capture prevents callback from being invoked when the event's eventPhase attribute value is BUBBLING_PHASE. When false (or not present), callback will not be invoked when event's eventPhase attribute value is CAPTURING_PHASE. Either way, callback will be invoked if event's eventPhase attribute value is AT_TARGET.

When set to true, options's passive indicates that the callback will not cancel the event by invoking preventDefault(). This is used to enable performance optimizations described in § 2.8 Observing event listeners.

When set to true, options's once indicates that the callback will only be invoked once after which the event listener will be removed.

If an AbortSignal is passed for options's signal, then the event listener will be removed when signal is aborted.

The event listener is appended to target's event listener list and is not appended if it has the same type, callback, and capture.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/addEventListener)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`ElementEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ElementEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element), `ev`: [`ElementEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ElementEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#addeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7843

▸ **addEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

Node.addEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7844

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

### animate

▸ **animate**(`keyframes`, `options?`): [`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/animate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyframes` | ``null`` \| [`PropertyIndexedKeyframes`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PropertyIndexedKeyframes) \| [`Keyframe`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Keyframe)[] |
| `options?` | `number` \| [`KeyframeAnimationOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyframeAnimationOptions) |

#### Returns

[`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation)

#### Inherited from

[Animatable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animatable).[animate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animatable#animate)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2431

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

### attachShadow

▸ **attachShadow**(`init`): [`ShadowRoot`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#shadowroot)

Creates a shadow root for element and returns it.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/attachShadow)

#### Parameters

| Name | Type |
| :------ | :------ |
| `init` | [`ShadowRootInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ShadowRootInit) |

#### Returns

[`ShadowRoot`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#shadowroot)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7685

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

### checkVisibility

▸ **checkVisibility**(`options?`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`CheckVisibilityOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CheckVisibilityOptions) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7686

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

### closest

▸ **closest**\<`K`\>(`selector`): ``null`` \| [`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap)[`K`]

Returns the first (starting at element) inclusive ancestor that matches selectors, and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/closest)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selector` | `K` |

#### Returns

``null`` \| [`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap)[`K`]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7692

▸ **closest**\<`K`\>(`selector`): ``null`` \| [`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap)[`K`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selector` | `K` |

#### Returns

``null`` \| [`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap)[`K`]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7693

▸ **closest**\<`K`\>(`selector`): ``null`` \| [`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap)[`K`]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selector` | `K` |

#### Returns

``null`` \| [`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap)[`K`]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7694

▸ **closest**\<`E`\>(`selectors`): ``null`` \| `E`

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

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7695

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

### computedStyleMap

▸ **computedStyleMap**(): [`StylePropertyMapReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylepropertymapreadonly)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/computedStyleMap)

#### Returns

[`StylePropertyMapReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylepropertymapreadonly)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7697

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

### getAnimations

▸ **getAnimations**(`options?`): [`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getAnimations)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`GetAnimationsOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GetAnimationsOptions) |

#### Returns

[`Animation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animation)[]

#### Inherited from

[Animatable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animatable).[getAnimations](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Animatable#getanimations)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2433

___

### getAttribute

▸ **getAttribute**(`qualifiedName`): ``null`` \| `string`

Returns element's first attribute whose qualified name is qualifiedName, and null if there is no such attribute otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getAttribute)

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |

#### Returns

``null`` \| `string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7703

___

### getAttributeNS

▸ **getAttributeNS**(`namespace`, `localName`): ``null`` \| `string`

Returns element's attribute whose namespace is namespace and local name is localName, and null if there is no such attribute otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getAttributeNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |
| `localName` | `string` |

#### Returns

``null`` \| `string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7709

___

### getAttributeNames

▸ **getAttributeNames**(): `string`[]

Returns the qualified names of all element's attributes. Can contain duplicates.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getAttributeNames)

#### Returns

`string`[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7715

___

### getAttributeNode

▸ **getAttributeNode**(`qualifiedName`): ``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getAttributeNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |

#### Returns

``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7717

___

### getAttributeNodeNS

▸ **getAttributeNodeNS**(`namespace`, `localName`): ``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getAttributeNodeNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |
| `localName` | `string` |

#### Returns

``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7719

___

### getBoundingClientRect

▸ **getBoundingClientRect**(): [`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getBoundingClientRect)

#### Returns

[`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7721

___

### getClientRects

▸ **getClientRects**(): [`DOMRectList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectlist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getClientRects)

#### Returns

[`DOMRectList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectlist)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7723

___

### getElementsByClassName

▸ **getElementsByClassName**(`classNames`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)\>

Returns a HTMLCollection of the elements in the object on which the method was invoked (a document or an element) that have all the classes given by classNames. The classNames argument is interpreted as a space-separated list of classes.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getElementsByClassName)

#### Parameters

| Name | Type |
| :------ | :------ |
| `classNames` | `string` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7729

___

### getElementsByTagName

▸ **getElementsByTagName**\<`K`\>(`qualifiedName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap)[`K`]\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getElementsByTagName)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `K` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`HTMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementTagNameMap)[`K`]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7731

▸ **getElementsByTagName**\<`K`\>(`qualifiedName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap)[`K`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `K` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`SVGElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGElementTagNameMap)[`K`]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7732

▸ **getElementsByTagName**\<`K`\>(`qualifiedName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap)[`K`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `K` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`MathMLElementTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MathMLElementTagNameMap)[`K`]\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7733

▸ **getElementsByTagName**\<`K`\>(`qualifiedName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`HTMLElementDeprecatedTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementDeprecatedTagNameMap)[`K`]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`HTMLElementDeprecatedTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementDeprecatedTagNameMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `K` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`HTMLElementDeprecatedTagNameMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLElementDeprecatedTagNameMap)[`K`]\>

**`Deprecated`**

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7735

▸ **getElementsByTagName**(`qualifiedName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7736

___

### getElementsByTagNameNS

▸ **getElementsByTagNameNS**(`namespaceURI`, `localName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`HTMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlelement)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getElementsByTagNameNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespaceURI` | ``"http://www.w3.org/1999/xhtml"`` |
| `localName` | `string` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`HTMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlelement)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7738

▸ **getElementsByTagNameNS**(`namespaceURI`, `localName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`SVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgelement)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespaceURI` | ``"http://www.w3.org/2000/svg"`` |
| `localName` | `string` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`SVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgelement)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7739

▸ **getElementsByTagNameNS**(`namespaceURI`, `localName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`MathMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mathmlelement)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespaceURI` | ``"http://www.w3.org/1998/Math/MathML"`` |
| `localName` | `string` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`MathMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mathmlelement)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7740

▸ **getElementsByTagNameNS**(`namespace`, `localName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |
| `localName` | `string` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7741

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

### hasAttribute

▸ **hasAttribute**(`qualifiedName`): `boolean`

Returns true if element has an attribute whose qualified name is qualifiedName, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/hasAttribute)

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7747

___

### hasAttributeNS

▸ **hasAttributeNS**(`namespace`, `localName`): `boolean`

Returns true if element has an attribute whose namespace is namespace and local name is localName.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/hasAttributeNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |
| `localName` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7753

___

### hasAttributes

▸ **hasAttributes**(): `boolean`

Returns true if element has attributes, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/hasAttributes)

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7759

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

### hasPointerCapture

▸ **hasPointerCapture**(`pointerId`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/hasPointerCapture)

#### Parameters

| Name | Type |
| :------ | :------ |
| `pointerId` | `number` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7761

___

### insertAdjacentElement

▸ **insertAdjacentElement**(`where`, `element`): ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/insertAdjacentElement)

#### Parameters

| Name | Type |
| :------ | :------ |
| `where` | [`InsertPosition`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#insertposition) |
| `element` | [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) |

#### Returns

``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7763

___

### insertAdjacentHTML

▸ **insertAdjacentHTML**(`position`, `text`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/insertAdjacentHTML)

#### Parameters

| Name | Type |
| :------ | :------ |
| `position` | [`InsertPosition`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#insertposition) |
| `text` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7765

___

### insertAdjacentText

▸ **insertAdjacentText**(`where`, `data`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/insertAdjacentText)

#### Parameters

| Name | Type |
| :------ | :------ |
| `where` | [`InsertPosition`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#insertposition) |
| `data` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7767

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

### matches

▸ **matches**(`selectors`): `boolean`

Returns true if matching selectors against element's root yields element, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/matches)

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7773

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

### releasePointerCapture

▸ **releasePointerCapture**(`pointerId`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/releasePointerCapture)

#### Parameters

| Name | Type |
| :------ | :------ |
| `pointerId` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7775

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

### removeAttribute

▸ **removeAttribute**(`qualifiedName`): `void`

Removes element's first attribute whose qualified name is qualifiedName.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/removeAttribute)

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7781

___

### removeAttributeNS

▸ **removeAttributeNS**(`namespace`, `localName`): `void`

Removes element's attribute whose namespace is namespace and local name is localName.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/removeAttributeNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |
| `localName` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7787

___

### removeAttributeNode

▸ **removeAttributeNode**(`attr`): [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/removeAttributeNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `attr` | [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr) |

#### Returns

[`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7789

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

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

Removes the event listener in target's event listener list with the same type, callback, and options.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/EventTarget/removeEventListener)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`ElementEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ElementEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element), `ev`: [`ElementEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ElementEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

[ParentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode).[removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode#removeeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7845

▸ **removeEventListener**(`type`, `listener`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `listener` | [`EventListenerOrEventListenerObject`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#eventlisteneroreventlistenerobject) |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

Node.removeEventListener

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7846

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

### requestFullscreen

▸ **requestFullscreen**(`options?`): `Promise`\<`void`\>

Displays element fullscreen and resolves promise when done.

When supplied, options's navigationUI member indicates whether showing navigation UI while in fullscreen is preferred or not. If set to "show", navigation simplicity is preferred over screen space, and if set to "hide", more screen space is preferred. User agents are always free to honor user preference over the application's. The default value "auto" indicates no application preference.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/requestFullscreen)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`FullscreenOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FullscreenOptions) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7797

___

### requestPointerLock

▸ **requestPointerLock**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/requestPointerLock)

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7799

___

### scroll

▸ **scroll**(`options?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scroll)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ScrollToOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScrollToOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7801

▸ **scroll**(`x`, `y`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7802

___

### scrollBy

▸ **scrollBy**(`options?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollBy)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ScrollToOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScrollToOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7804

▸ **scrollBy**(`x`, `y`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7805

___

### scrollIntoView

▸ **scrollIntoView**(`arg?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollIntoView)

#### Parameters

| Name | Type |
| :------ | :------ |
| `arg?` | `boolean` \| [`ScrollIntoViewOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScrollIntoViewOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7807

___

### scrollTo

▸ **scrollTo**(`options?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollTo)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ScrollToOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ScrollToOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7809

▸ **scrollTo**(`x`, `y`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `x` | `number` |
| `y` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7810

___

### setAttribute

▸ **setAttribute**(`qualifiedName`, `value`): `void`

Sets the value of element's first attribute whose qualified name is qualifiedName to value.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/setAttribute)

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |
| `value` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7816

___

### setAttributeNS

▸ **setAttributeNS**(`namespace`, `qualifiedName`, `value`): `void`

Sets the value of element's attribute whose namespace is namespace and local name is localName to value.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/setAttributeNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |
| `qualifiedName` | `string` |
| `value` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7822

___

### setAttributeNode

▸ **setAttributeNode**(`attr`): ``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/setAttributeNode)

#### Parameters

| Name | Type |
| :------ | :------ |
| `attr` | [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr) |

#### Returns

``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7824

___

### setAttributeNodeNS

▸ **setAttributeNodeNS**(`attr`): ``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/setAttributeNodeNS)

#### Parameters

| Name | Type |
| :------ | :------ |
| `attr` | [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr) |

#### Returns

``null`` \| [`Attr`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#attr)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7826

___

### setPointerCapture

▸ **setPointerCapture**(`pointerId`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/setPointerCapture)

#### Parameters

| Name | Type |
| :------ | :------ |
| `pointerId` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7828

___

### toggleAttribute

▸ **toggleAttribute**(`qualifiedName`, `force?`): `boolean`

If force is not given, "toggles" qualifiedName, removing it if it is present and adding it if it is not present. If force is true, adds qualifiedName. If force is false, removes qualifiedName.

Returns true if qualifiedName is now present, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/toggleAttribute)

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |
| `force?` | `boolean` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7836

___

### webkitMatchesSelector

▸ **webkitMatchesSelector**(`selectors`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `selectors` | `string` |

#### Returns

`boolean`

**`Deprecated`**

This is a legacy alias of `matches`.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/matches)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7842
