# Interface: SVGSVGElement

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SVGSVGElement

Provides access to the properties of <svg> elements, as well as methods to manipulate them. This interface contains also various miscellaneous commonly-used utility methods, such as matrix operations and the ability to control the time of redraw on visual rendering devices.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SVGSVGElement)

## Hierarchy

- [`SVGGraphicsElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svggraphicselement)

- [`SVGFitToViewBox`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGFitToViewBox)

- [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers)

  ↳ **`SVGSVGElement`**

## Table of contents

### Properties

- [ATTRIBUTE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#attribute_node)
- [CDATA\_SECTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#cdata_section_node)
- [COMMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#comment_node)
- [DOCUMENT\_FRAGMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#document_fragment_node)
- [DOCUMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#document_node)
- [DOCUMENT\_POSITION\_CONTAINED\_BY](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#document_position_contained_by)
- [DOCUMENT\_POSITION\_CONTAINS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#document_position_contains)
- [DOCUMENT\_POSITION\_DISCONNECTED](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#document_position_disconnected)
- [DOCUMENT\_POSITION\_FOLLOWING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#document_position_following)
- [DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#document_position_implementation_specific)
- [DOCUMENT\_POSITION\_PRECEDING](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#document_position_preceding)
- [DOCUMENT\_TYPE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#document_type_node)
- [ELEMENT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#element_node)
- [ENTITY\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#entity_node)
- [ENTITY\_REFERENCE\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#entity_reference_node)
- [NOTATION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#notation_node)
- [PROCESSING\_INSTRUCTION\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#processing_instruction_node)
- [TEXT\_NODE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#text_node)
- [ariaAtomic](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariaatomic)
- [ariaAutoComplete](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariaautocomplete)
- [ariaBusy](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariabusy)
- [ariaChecked](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariachecked)
- [ariaColCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariacolcount)
- [ariaColIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariacolindex)
- [ariaColSpan](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariacolspan)
- [ariaCurrent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariacurrent)
- [ariaDisabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariadisabled)
- [ariaExpanded](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariaexpanded)
- [ariaHasPopup](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariahaspopup)
- [ariaHidden](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariahidden)
- [ariaInvalid](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariainvalid)
- [ariaKeyShortcuts](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariakeyshortcuts)
- [ariaLabel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#arialabel)
- [ariaLevel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#arialevel)
- [ariaLive](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#arialive)
- [ariaModal](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariamodal)
- [ariaMultiLine](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariamultiline)
- [ariaMultiSelectable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariamultiselectable)
- [ariaOrientation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariaorientation)
- [ariaPlaceholder](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariaplaceholder)
- [ariaPosInSet](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariaposinset)
- [ariaPressed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariapressed)
- [ariaReadOnly](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariareadonly)
- [ariaRequired](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariarequired)
- [ariaRoleDescription](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariaroledescription)
- [ariaRowCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariarowcount)
- [ariaRowIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariarowindex)
- [ariaRowSpan](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariarowspan)
- [ariaSelected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariaselected)
- [ariaSetSize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariasetsize)
- [ariaSort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariasort)
- [ariaValueMax](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariavaluemax)
- [ariaValueMin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariavaluemin)
- [ariaValueNow](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariavaluenow)
- [ariaValueText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ariavaluetext)
- [assignedSlot](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#assignedslot)
- [attributeStyleMap](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#attributestylemap)
- [attributes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#attributes)
- [autofocus](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#autofocus)
- [baseURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#baseuri)
- [childElementCount](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#childelementcount)
- [childNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#childnodes)
- [children](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#children)
- [classList](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#classlist)
- [className](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#classname)
- [clientHeight](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#clientheight)
- [clientLeft](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#clientleft)
- [clientTop](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#clienttop)
- [clientWidth](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#clientwidth)
- [currentScale](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#currentscale)
- [currentTranslate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#currenttranslate)
- [dataset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#dataset)
- [firstChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#firstchild)
- [firstElementChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#firstelementchild)
- [height](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#height)
- [id](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#id)
- [innerHTML](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#innerhtml)
- [isConnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#isconnected)
- [lastChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#lastchild)
- [lastElementChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#lastelementchild)
- [localName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#localname)
- [namespaceURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#namespaceuri)
- [nextElementSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#nextelementsibling)
- [nextSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#nextsibling)
- [nodeName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#nodename)
- [nodeType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#nodetype)
- [nodeValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#nodevalue)
- [nonce](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#nonce)
- [onabort](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onabort)
- [onafterprint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onafterprint)
- [onanimationcancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onanimationcancel)
- [onanimationend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onanimationend)
- [onanimationiteration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onanimationiteration)
- [onanimationstart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onanimationstart)
- [onauxclick](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onauxclick)
- [onbeforeinput](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onbeforeinput)
- [onbeforeprint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onbeforeprint)
- [onbeforeunload](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onbeforeunload)
- [onblur](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onblur)
- [oncancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#oncancel)
- [oncanplay](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#oncanplay)
- [oncanplaythrough](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#oncanplaythrough)
- [onchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onchange)
- [onclick](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onclick)
- [onclose](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onclose)
- [oncontextmenu](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#oncontextmenu)
- [oncopy](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#oncopy)
- [oncuechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#oncuechange)
- [oncut](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#oncut)
- [ondblclick](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ondblclick)
- [ondrag](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ondrag)
- [ondragend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ondragend)
- [ondragenter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ondragenter)
- [ondragleave](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ondragleave)
- [ondragover](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ondragover)
- [ondragstart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ondragstart)
- [ondrop](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ondrop)
- [ondurationchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ondurationchange)
- [onemptied](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onemptied)
- [onended](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onended)
- [onerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onerror)
- [onfocus](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onfocus)
- [onformdata](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onformdata)
- [onfullscreenchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onfullscreenchange)
- [onfullscreenerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onfullscreenerror)
- [ongamepadconnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ongamepadconnected)
- [ongamepaddisconnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ongamepaddisconnected)
- [ongotpointercapture](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ongotpointercapture)
- [onhashchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onhashchange)
- [oninput](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#oninput)
- [oninvalid](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#oninvalid)
- [onkeydown](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onkeydown)
- [onkeypress](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onkeypress)
- [onkeyup](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onkeyup)
- [onlanguagechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onlanguagechange)
- [onload](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onload)
- [onloadeddata](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onloadeddata)
- [onloadedmetadata](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onloadedmetadata)
- [onloadstart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onloadstart)
- [onlostpointercapture](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onlostpointercapture)
- [onmessage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onmessage)
- [onmessageerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onmessageerror)
- [onmousedown](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onmousedown)
- [onmouseenter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onmouseenter)
- [onmouseleave](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onmouseleave)
- [onmousemove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onmousemove)
- [onmouseout](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onmouseout)
- [onmouseover](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onmouseover)
- [onmouseup](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onmouseup)
- [onoffline](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onoffline)
- [ononline](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ononline)
- [onpagehide](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpagehide)
- [onpageshow](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpageshow)
- [onpaste](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpaste)
- [onpause](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpause)
- [onplay](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onplay)
- [onplaying](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onplaying)
- [onpointercancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpointercancel)
- [onpointerdown](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpointerdown)
- [onpointerenter](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpointerenter)
- [onpointerleave](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpointerleave)
- [onpointermove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpointermove)
- [onpointerout](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpointerout)
- [onpointerover](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpointerover)
- [onpointerup](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpointerup)
- [onpopstate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onpopstate)
- [onprogress](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onprogress)
- [onratechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onratechange)
- [onrejectionhandled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onrejectionhandled)
- [onreset](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onreset)
- [onresize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onresize)
- [onscroll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onscroll)
- [onscrollend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onscrollend)
- [onsecuritypolicyviolation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onsecuritypolicyviolation)
- [onseeked](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onseeked)
- [onseeking](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onseeking)
- [onselect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onselect)
- [onselectionchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onselectionchange)
- [onselectstart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onselectstart)
- [onslotchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onslotchange)
- [onstalled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onstalled)
- [onstorage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onstorage)
- [onsubmit](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onsubmit)
- [onsuspend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onsuspend)
- [ontimeupdate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontimeupdate)
- [ontoggle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontoggle)
- [ontouchcancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontouchcancel)
- [ontouchend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontouchend)
- [ontouchmove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontouchmove)
- [ontouchstart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontouchstart)
- [ontransitioncancel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontransitioncancel)
- [ontransitionend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontransitionend)
- [ontransitionrun](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontransitionrun)
- [ontransitionstart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ontransitionstart)
- [onunhandledrejection](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onunhandledrejection)
- [onunload](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onunload)
- [onvolumechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onvolumechange)
- [onwaiting](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onwaiting)
- [onwebkitanimationend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onwebkitanimationend)
- [onwebkitanimationiteration](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onwebkitanimationiteration)
- [onwebkitanimationstart](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onwebkitanimationstart)
- [onwebkittransitionend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onwebkittransitionend)
- [onwheel](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#onwheel)
- [outerHTML](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#outerhtml)
- [ownerDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ownerdocument)
- [ownerSVGElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#ownersvgelement)
- [parentElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#parentelement)
- [parentNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#parentnode)
- [part](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#part)
- [prefix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#prefix)
- [preserveAspectRatio](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#preserveaspectratio)
- [previousElementSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#previouselementsibling)
- [previousSibling](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#previoussibling)
- [requiredExtensions](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#requiredextensions)
- [role](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#role)
- [scrollHeight](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#scrollheight)
- [scrollLeft](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#scrollleft)
- [scrollTop](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#scrolltop)
- [scrollWidth](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#scrollwidth)
- [shadowRoot](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#shadowroot)
- [slot](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#slot)
- [style](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#style)
- [systemLanguage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#systemlanguage)
- [tabIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#tabindex)
- [tagName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#tagname)
- [textContent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#textcontent)
- [transform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#transform)
- [viewBox](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#viewbox)
- [viewportElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#viewportelement)
- [width](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#width)
- [x](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#x)
- [y](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#y)

### Methods

- [addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#addeventlistener)
- [after](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#after)
- [animate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#animate)
- [animationsPaused](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#animationspaused)
- [append](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#append)
- [appendChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#appendchild)
- [attachShadow](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#attachshadow)
- [before](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#before)
- [blur](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#blur)
- [checkEnclosure](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#checkenclosure)
- [checkIntersection](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#checkintersection)
- [checkVisibility](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#checkvisibility)
- [cloneNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#clonenode)
- [closest](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#closest)
- [compareDocumentPosition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#comparedocumentposition)
- [computedStyleMap](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#computedstylemap)
- [contains](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#contains)
- [createSVGAngle](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#createsvgangle)
- [createSVGLength](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#createsvglength)
- [createSVGMatrix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#createsvgmatrix)
- [createSVGNumber](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#createsvgnumber)
- [createSVGPoint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#createsvgpoint)
- [createSVGRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#createsvgrect)
- [createSVGTransform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#createsvgtransform)
- [createSVGTransformFromMatrix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#createsvgtransformfrommatrix)
- [deselectAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#deselectall)
- [dispatchEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#dispatchevent)
- [focus](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#focus)
- [forceRedraw](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#forceredraw)
- [getAnimations](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getanimations)
- [getAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getattribute)
- [getAttributeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getattributens)
- [getAttributeNames](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getattributenames)
- [getAttributeNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getattributenode)
- [getAttributeNodeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getattributenodens)
- [getBBox](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getbbox)
- [getBoundingClientRect](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getboundingclientrect)
- [getCTM](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getctm)
- [getClientRects](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getclientrects)
- [getCurrentTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getcurrenttime)
- [getElementById](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getelementbyid)
- [getElementsByClassName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getelementsbyclassname)
- [getElementsByTagName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getelementsbytagname)
- [getElementsByTagNameNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getelementsbytagnamens)
- [getEnclosureList](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getenclosurelist)
- [getIntersectionList](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getintersectionlist)
- [getRootNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getrootnode)
- [getScreenCTM](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#getscreenctm)
- [hasAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#hasattribute)
- [hasAttributeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#hasattributens)
- [hasAttributes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#hasattributes)
- [hasChildNodes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#haschildnodes)
- [hasPointerCapture](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#haspointercapture)
- [insertAdjacentElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#insertadjacentelement)
- [insertAdjacentHTML](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#insertadjacenthtml)
- [insertAdjacentText](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#insertadjacenttext)
- [insertBefore](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#insertbefore)
- [isDefaultNamespace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#isdefaultnamespace)
- [isEqualNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#isequalnode)
- [isSameNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#issamenode)
- [lookupNamespaceURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#lookupnamespaceuri)
- [lookupPrefix](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#lookupprefix)
- [matches](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#matches)
- [normalize](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#normalize)
- [pauseAnimations](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#pauseanimations)
- [prepend](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#prepend)
- [querySelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#queryselector)
- [querySelectorAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#queryselectorall)
- [releasePointerCapture](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#releasepointercapture)
- [remove](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#remove)
- [removeAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#removeattribute)
- [removeAttributeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#removeattributens)
- [removeAttributeNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#removeattributenode)
- [removeChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#removechild)
- [removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#removeeventlistener)
- [replaceChild](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#replacechild)
- [replaceChildren](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#replacechildren)
- [replaceWith](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#replacewith)
- [requestFullscreen](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#requestfullscreen)
- [requestPointerLock](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#requestpointerlock)
- [scroll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#scroll)
- [scrollBy](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#scrollby)
- [scrollIntoView](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#scrollintoview)
- [scrollTo](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#scrollto)
- [setAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#setattribute)
- [setAttributeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#setattributens)
- [setAttributeNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#setattributenode)
- [setAttributeNodeNS](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#setattributenodens)
- [setCurrentTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#setcurrenttime)
- [setPointerCapture](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#setpointercapture)
- [suspendRedraw](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#suspendredraw)
- [toggleAttribute](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#toggleattribute)
- [unpauseAnimations](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#unpauseanimations)
- [unsuspendRedraw](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#unsuspendredraw)
- [unsuspendRedrawAll](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#unsuspendredrawall)
- [webkitMatchesSelector](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElement#webkitmatchesselector)

## Properties

### ATTRIBUTE\_NODE

• `Readonly` **ATTRIBUTE\_NODE**: ``2``

#### Inherited from

SVGGraphicsElement.ATTRIBUTE\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16205

___

### CDATA\_SECTION\_NODE

• `Readonly` **CDATA\_SECTION\_NODE**: ``4``

node is a CDATASection node.

#### Inherited from

SVGGraphicsElement.CDATA\_SECTION\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16209

___

### COMMENT\_NODE

• `Readonly` **COMMENT\_NODE**: ``8``

node is a Comment node.

#### Inherited from

SVGGraphicsElement.COMMENT\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16215

___

### DOCUMENT\_FRAGMENT\_NODE

• `Readonly` **DOCUMENT\_FRAGMENT\_NODE**: ``11``

node is a DocumentFragment node.

#### Inherited from

SVGGraphicsElement.DOCUMENT\_FRAGMENT\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16221

___

### DOCUMENT\_NODE

• `Readonly` **DOCUMENT\_NODE**: ``9``

node is a document.

#### Inherited from

SVGGraphicsElement.DOCUMENT\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16217

___

### DOCUMENT\_POSITION\_CONTAINED\_BY

• `Readonly` **DOCUMENT\_POSITION\_CONTAINED\_BY**: ``16``

Set when other is a descendant of node.

#### Inherited from

SVGGraphicsElement.DOCUMENT\_POSITION\_CONTAINED\_BY

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16232

___

### DOCUMENT\_POSITION\_CONTAINS

• `Readonly` **DOCUMENT\_POSITION\_CONTAINS**: ``8``

Set when other is an ancestor of node.

#### Inherited from

SVGGraphicsElement.DOCUMENT\_POSITION\_CONTAINS

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16230

___

### DOCUMENT\_POSITION\_DISCONNECTED

• `Readonly` **DOCUMENT\_POSITION\_DISCONNECTED**: ``1``

Set when node and other are not in the same tree.

#### Inherited from

SVGGraphicsElement.DOCUMENT\_POSITION\_DISCONNECTED

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16224

___

### DOCUMENT\_POSITION\_FOLLOWING

• `Readonly` **DOCUMENT\_POSITION\_FOLLOWING**: ``4``

Set when other is following node.

#### Inherited from

SVGGraphicsElement.DOCUMENT\_POSITION\_FOLLOWING

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16228

___

### DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC

• `Readonly` **DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC**: ``32``

#### Inherited from

SVGGraphicsElement.DOCUMENT\_POSITION\_IMPLEMENTATION\_SPECIFIC

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16233

___

### DOCUMENT\_POSITION\_PRECEDING

• `Readonly` **DOCUMENT\_POSITION\_PRECEDING**: ``2``

Set when other is preceding node.

#### Inherited from

SVGGraphicsElement.DOCUMENT\_POSITION\_PRECEDING

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16226

___

### DOCUMENT\_TYPE\_NODE

• `Readonly` **DOCUMENT\_TYPE\_NODE**: ``10``

node is a doctype.

#### Inherited from

SVGGraphicsElement.DOCUMENT\_TYPE\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16219

___

### ELEMENT\_NODE

• `Readonly` **ELEMENT\_NODE**: ``1``

node is an element.

#### Inherited from

SVGGraphicsElement.ELEMENT\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16204

___

### ENTITY\_NODE

• `Readonly` **ENTITY\_NODE**: ``6``

#### Inherited from

SVGGraphicsElement.ENTITY\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16211

___

### ENTITY\_REFERENCE\_NODE

• `Readonly` **ENTITY\_REFERENCE\_NODE**: ``5``

#### Inherited from

SVGGraphicsElement.ENTITY\_REFERENCE\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16210

___

### NOTATION\_NODE

• `Readonly` **NOTATION\_NODE**: ``12``

#### Inherited from

SVGGraphicsElement.NOTATION\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16222

___

### PROCESSING\_INSTRUCTION\_NODE

• `Readonly` **PROCESSING\_INSTRUCTION\_NODE**: ``7``

node is a ProcessingInstruction node.

#### Inherited from

SVGGraphicsElement.PROCESSING\_INSTRUCTION\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16213

___

### TEXT\_NODE

• `Readonly` **TEXT\_NODE**: ``3``

node is a Text node.

#### Inherited from

SVGGraphicsElement.TEXT\_NODE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16207

___

### ariaAtomic

• **ariaAtomic**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaAtomic)

#### Inherited from

SVGGraphicsElement.ariaAtomic

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2209

___

### ariaAutoComplete

• **ariaAutoComplete**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaAutoComplete)

#### Inherited from

SVGGraphicsElement.ariaAutoComplete

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2211

___

### ariaBusy

• **ariaBusy**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaBusy)

#### Inherited from

SVGGraphicsElement.ariaBusy

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2213

___

### ariaChecked

• **ariaChecked**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaChecked)

#### Inherited from

SVGGraphicsElement.ariaChecked

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2215

___

### ariaColCount

• **ariaColCount**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaColCount)

#### Inherited from

SVGGraphicsElement.ariaColCount

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2217

___

### ariaColIndex

• **ariaColIndex**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaColIndex)

#### Inherited from

SVGGraphicsElement.ariaColIndex

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2219

___

### ariaColSpan

• **ariaColSpan**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaColSpan)

#### Inherited from

SVGGraphicsElement.ariaColSpan

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2221

___

### ariaCurrent

• **ariaCurrent**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaCurrent)

#### Inherited from

SVGGraphicsElement.ariaCurrent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2223

___

### ariaDisabled

• **ariaDisabled**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaDisabled)

#### Inherited from

SVGGraphicsElement.ariaDisabled

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2225

___

### ariaExpanded

• **ariaExpanded**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaExpanded)

#### Inherited from

SVGGraphicsElement.ariaExpanded

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2227

___

### ariaHasPopup

• **ariaHasPopup**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaHasPopup)

#### Inherited from

SVGGraphicsElement.ariaHasPopup

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2229

___

### ariaHidden

• **ariaHidden**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaHidden)

#### Inherited from

SVGGraphicsElement.ariaHidden

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2231

___

### ariaInvalid

• **ariaInvalid**: ``null`` \| `string`

#### Inherited from

SVGGraphicsElement.ariaInvalid

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2232

___

### ariaKeyShortcuts

• **ariaKeyShortcuts**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaKeyShortcuts)

#### Inherited from

SVGGraphicsElement.ariaKeyShortcuts

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2234

___

### ariaLabel

• **ariaLabel**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaLabel)

#### Inherited from

SVGGraphicsElement.ariaLabel

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2236

___

### ariaLevel

• **ariaLevel**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaLevel)

#### Inherited from

SVGGraphicsElement.ariaLevel

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2238

___

### ariaLive

• **ariaLive**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaLive)

#### Inherited from

SVGGraphicsElement.ariaLive

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2240

___

### ariaModal

• **ariaModal**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaModal)

#### Inherited from

SVGGraphicsElement.ariaModal

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2242

___

### ariaMultiLine

• **ariaMultiLine**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaMultiLine)

#### Inherited from

SVGGraphicsElement.ariaMultiLine

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2244

___

### ariaMultiSelectable

• **ariaMultiSelectable**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaMultiSelectable)

#### Inherited from

SVGGraphicsElement.ariaMultiSelectable

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2246

___

### ariaOrientation

• **ariaOrientation**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaOrientation)

#### Inherited from

SVGGraphicsElement.ariaOrientation

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2248

___

### ariaPlaceholder

• **ariaPlaceholder**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaPlaceholder)

#### Inherited from

SVGGraphicsElement.ariaPlaceholder

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2250

___

### ariaPosInSet

• **ariaPosInSet**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaPosInSet)

#### Inherited from

SVGGraphicsElement.ariaPosInSet

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2252

___

### ariaPressed

• **ariaPressed**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaPressed)

#### Inherited from

SVGGraphicsElement.ariaPressed

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2254

___

### ariaReadOnly

• **ariaReadOnly**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaReadOnly)

#### Inherited from

SVGGraphicsElement.ariaReadOnly

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2256

___

### ariaRequired

• **ariaRequired**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRequired)

#### Inherited from

SVGGraphicsElement.ariaRequired

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2258

___

### ariaRoleDescription

• **ariaRoleDescription**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRoleDescription)

#### Inherited from

SVGGraphicsElement.ariaRoleDescription

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2260

___

### ariaRowCount

• **ariaRowCount**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRowCount)

#### Inherited from

SVGGraphicsElement.ariaRowCount

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2262

___

### ariaRowIndex

• **ariaRowIndex**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRowIndex)

#### Inherited from

SVGGraphicsElement.ariaRowIndex

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2264

___

### ariaRowSpan

• **ariaRowSpan**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaRowSpan)

#### Inherited from

SVGGraphicsElement.ariaRowSpan

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2266

___

### ariaSelected

• **ariaSelected**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaSelected)

#### Inherited from

SVGGraphicsElement.ariaSelected

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2268

___

### ariaSetSize

• **ariaSetSize**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaSetSize)

#### Inherited from

SVGGraphicsElement.ariaSetSize

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2270

___

### ariaSort

• **ariaSort**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaSort)

#### Inherited from

SVGGraphicsElement.ariaSort

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2272

___

### ariaValueMax

• **ariaValueMax**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaValueMax)

#### Inherited from

SVGGraphicsElement.ariaValueMax

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2274

___

### ariaValueMin

• **ariaValueMin**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaValueMin)

#### Inherited from

SVGGraphicsElement.ariaValueMin

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2276

___

### ariaValueNow

• **ariaValueNow**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaValueNow)

#### Inherited from

SVGGraphicsElement.ariaValueNow

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2278

___

### ariaValueText

• **ariaValueText**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/ariaValueText)

#### Inherited from

SVGGraphicsElement.ariaValueText

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2280

___

### assignedSlot

• `Readonly` **assignedSlot**: ``null`` \| [`HTMLSlotElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlslotelement)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/assignedSlot)

#### Inherited from

SVGGraphicsElement.assignedSlot

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21296

___

### attributeStyleMap

• `Readonly` **attributeStyleMap**: [`StylePropertyMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylepropertymap)

#### Inherited from

SVGGraphicsElement.attributeStyleMap

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7855

___

### attributes

• `Readonly` **attributes**: [`NamedNodeMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#namednodemap)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/attributes)

#### Inherited from

SVGGraphicsElement.attributes

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7600

___

### autofocus

• **autofocus**: `boolean`

#### Inherited from

SVGGraphicsElement.autofocus

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12045

___

### baseURI

• `Readonly` **baseURI**: `string`

Returns node's node document's document base URL.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/baseURI)

#### Inherited from

SVGGraphicsElement.baseURI

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16074

___

### childElementCount

• `Readonly` **childElementCount**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/childElementCount)

#### Inherited from

SVGGraphicsElement.childElementCount

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16763

___

### childNodes

• `Readonly` **childNodes**: [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)\>

Returns the children.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/childNodes)

#### Inherited from

SVGGraphicsElement.childNodes

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16080

___

### children

• `Readonly` **children**: [`HTMLCollection`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlcollection)

Returns the child elements.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/children)

#### Inherited from

SVGGraphicsElement.children

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16769

___

### classList

• `Readonly` **classList**: [`DOMTokenList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domtokenlist)

Allows for manipulation of element's class content attribute as a set of whitespace-separated tokens through a DOMTokenList object.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/classList)

#### Inherited from

SVGGraphicsElement.classList

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7606

___

### className

• `Readonly` **className**: `any`

**`Deprecated`**

#### Inherited from

SVGGraphicsElement.className

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:19248

___

### clientHeight

• `Readonly` **clientHeight**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/clientHeight)

#### Inherited from

SVGGraphicsElement.clientHeight

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7614

___

### clientLeft

• `Readonly` **clientLeft**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/clientLeft)

#### Inherited from

SVGGraphicsElement.clientLeft

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7616

___

### clientTop

• `Readonly` **clientTop**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/clientTop)

#### Inherited from

SVGGraphicsElement.clientTop

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7618

___

### clientWidth

• `Readonly` **clientWidth**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/clientWidth)

#### Inherited from

SVGGraphicsElement.clientWidth

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7620

___

### currentScale

• **currentScale**: `number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20504

___

### currentTranslate

• `Readonly` **currentTranslate**: [`DOMPointReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dompointreadonly)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20505

___

### dataset

• `Readonly` **dataset**: [`DOMStringMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domstringmap)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/dataset)

#### Inherited from

SVGGraphicsElement.dataset

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12047

___

### firstChild

• `Readonly` **firstChild**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the first child.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/firstChild)

#### Inherited from

SVGGraphicsElement.firstChild

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16086

___

### firstElementChild

• `Readonly` **firstElementChild**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the first child that is an element, and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/firstElementChild)

#### Inherited from

SVGGraphicsElement.firstElementChild

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16775

___

### height

• `Readonly` **height**: [`SVGAnimatedLength`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svganimatedlength)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20506

___

### id

• **id**: `string`

Returns the value of element's id content attribute. Can be set to change it.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/id)

#### Inherited from

SVGGraphicsElement.id

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7626

___

### innerHTML

• **innerHTML**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/innerHTML)

#### Inherited from

SVGGraphicsElement.innerHTML

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14279

___

### isConnected

• `Readonly` **isConnected**: `boolean`

Returns true if node is connected and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/isConnected)

#### Inherited from

SVGGraphicsElement.isConnected

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16092

___

### lastChild

• `Readonly` **lastChild**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the last child.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/lastChild)

#### Inherited from

SVGGraphicsElement.lastChild

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16098

___

### lastElementChild

• `Readonly` **lastElementChild**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the last child that is an element, and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/lastElementChild)

#### Inherited from

SVGGraphicsElement.lastElementChild

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16781

___

### localName

• `Readonly` **localName**: `string`

Returns the local name.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/localName)

#### Inherited from

SVGGraphicsElement.localName

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7632

___

### namespaceURI

• `Readonly` **namespaceURI**: ``null`` \| `string`

Returns the namespace.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/namespaceURI)

#### Inherited from

SVGGraphicsElement.namespaceURI

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7638

___

### nextElementSibling

• `Readonly` **nextElementSibling**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the first following sibling that is an element, and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/nextElementSibling)

#### Inherited from

SVGGraphicsElement.nextElementSibling

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16354

___

### nextSibling

• `Readonly` **nextSibling**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the next sibling.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nextSibling)

#### Inherited from

SVGGraphicsElement.nextSibling

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16104

___

### nodeName

• `Readonly` **nodeName**: `string`

Returns a string appropriate for the type of node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeName)

#### Inherited from

SVGGraphicsElement.nodeName

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16110

___

### nodeType

• `Readonly` **nodeType**: `number`

Returns the type of node.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeType)

#### Inherited from

SVGGraphicsElement.nodeType

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16116

___

### nodeValue

• **nodeValue**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/nodeValue)

#### Inherited from

SVGGraphicsElement.nodeValue

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16118

___

### nonce

• `Optional` **nonce**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/nonce)

#### Inherited from

SVGGraphicsElement.nonce

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12049

___

### onabort

• **onabort**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`UIEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#uievent)) => `any`

Fires when the user aborts the download.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/abort_event)

#### Inherited from

SVGGraphicsElement.onabort

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8948

___

### onafterprint

• **onafterprint**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/afterprint_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onafterprint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onafterprint)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25862

___

### onanimationcancel

• **onanimationcancel**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`AnimationEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/animationcancel_event)

#### Inherited from

SVGGraphicsElement.onanimationcancel

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8950

___

### onanimationend

• **onanimationend**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`AnimationEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/animationend_event)

#### Inherited from

SVGGraphicsElement.onanimationend

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8952

___

### onanimationiteration

• **onanimationiteration**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`AnimationEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/animationiteration_event)

#### Inherited from

SVGGraphicsElement.onanimationiteration

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8954

___

### onanimationstart

• **onanimationstart**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`AnimationEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#animationevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/animationstart_event)

#### Inherited from

SVGGraphicsElement.onanimationstart

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8956

___

### onauxclick

• **onauxclick**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/auxclick_event)

#### Inherited from

SVGGraphicsElement.onauxclick

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8958

___

### onbeforeinput

• **onbeforeinput**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`InputEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#inputevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/beforeinput_event)

#### Inherited from

SVGGraphicsElement.onbeforeinput

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8960

___

### onbeforeprint

• **onbeforeprint**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/beforeprint_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onbeforeprint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onbeforeprint)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25864

___

### onbeforeunload

• **onbeforeunload**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`BeforeUnloadEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#beforeunloadevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/beforeunload_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onbeforeunload](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onbeforeunload)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25866

___

### onblur

• **onblur**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`FocusEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#focusevent)) => `any`

Fires when the object loses the input focus.

**`Param`**

The focus event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/blur_event)

#### Inherited from

SVGGraphicsElement.onblur

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8967

___

### oncancel

• **oncancel**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLDialogElement/cancel_event)

#### Inherited from

SVGGraphicsElement.oncancel

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8969

___

### oncanplay

• **oncanplay**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when playback is possible, but would require further buffering.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/canplay_event)

#### Inherited from

SVGGraphicsElement.oncanplay

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8976

___

### oncanplaythrough

• **oncanplaythrough**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/canplaythrough_event)

#### Inherited from

SVGGraphicsElement.oncanplaythrough

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8978

___

### onchange

• **onchange**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Fires when the contents of the object or selection have changed.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/change_event)

#### Inherited from

SVGGraphicsElement.onchange

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8985

___

### onclick

• **onclick**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

Fires when the user clicks the left mouse button on the object

**`Param`**

The mouse event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/click_event)

#### Inherited from

SVGGraphicsElement.onclick

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8992

___

### onclose

• **onclose**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLDialogElement/close_event)

#### Inherited from

SVGGraphicsElement.onclose

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8994

___

### oncontextmenu

• **oncontextmenu**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

Fires when the user clicks the right mouse button in the client area, opening the context menu.

**`Param`**

The mouse event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/contextmenu_event)

#### Inherited from

SVGGraphicsElement.oncontextmenu

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9001

___

### oncopy

• **oncopy**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`ClipboardEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#clipboardevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/copy_event)

#### Inherited from

SVGGraphicsElement.oncopy

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9003

___

### oncuechange

• **oncuechange**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLTrackElement/cuechange_event)

#### Inherited from

SVGGraphicsElement.oncuechange

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9005

___

### oncut

• **oncut**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`ClipboardEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#clipboardevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/cut_event)

#### Inherited from

SVGGraphicsElement.oncut

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9007

___

### ondblclick

• **ondblclick**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

Fires when the user double-clicks the object.

**`Param`**

The mouse event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/dblclick_event)

#### Inherited from

SVGGraphicsElement.ondblclick

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9014

___

### ondrag

• **ondrag**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`DragEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dragevent)) => `any`

Fires on the source object continuously during a drag operation.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/drag_event)

#### Inherited from

SVGGraphicsElement.ondrag

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9021

___

### ondragend

• **ondragend**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`DragEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dragevent)) => `any`

Fires on the source object when the user releases the mouse at the close of a drag operation.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/dragend_event)

#### Inherited from

SVGGraphicsElement.ondragend

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9028

___

### ondragenter

• **ondragenter**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`DragEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dragevent)) => `any`

Fires on the target element when the user drags the object to a valid drop target.

**`Param`**

The drag event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/dragenter_event)

#### Inherited from

SVGGraphicsElement.ondragenter

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9035

___

### ondragleave

• **ondragleave**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`DragEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dragevent)) => `any`

Fires on the target object when the user moves the mouse out of a valid drop target during a drag operation.

**`Param`**

The drag event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/dragleave_event)

#### Inherited from

SVGGraphicsElement.ondragleave

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9042

___

### ondragover

• **ondragover**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`DragEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dragevent)) => `any`

Fires on the target element continuously while the user drags the object over a valid drop target.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/dragover_event)

#### Inherited from

SVGGraphicsElement.ondragover

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9049

___

### ondragstart

• **ondragstart**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`DragEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dragevent)) => `any`

Fires on the source object when the user starts to drag a text selection or selected object.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/dragstart_event)

#### Inherited from

SVGGraphicsElement.ondragstart

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9056

___

### ondrop

• **ondrop**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`DragEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dragevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/drop_event)

#### Inherited from

SVGGraphicsElement.ondrop

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9058

___

### ondurationchange

• **ondurationchange**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the duration attribute is updated.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/durationchange_event)

#### Inherited from

SVGGraphicsElement.ondurationchange

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9065

___

### onemptied

• **onemptied**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the media element is reset to its initial state.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/emptied_event)

#### Inherited from

SVGGraphicsElement.onemptied

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9072

___

### onended

• **onended**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the end of playback is reached.

**`Param`**

The event

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/ended_event)

#### Inherited from

SVGGraphicsElement.onended

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9079

___

### onerror

• **onerror**: [`OnErrorEventHandler`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#onerroreventhandler)

Fires when an error occurs during object loading.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/error_event)

#### Inherited from

SVGGraphicsElement.onerror

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9086

___

### onfocus

• **onfocus**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`FocusEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#focusevent)) => `any`

Fires when the object receives focus.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/focus_event)

#### Inherited from

SVGGraphicsElement.onfocus

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9093

___

### onformdata

• **onformdata**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`FormDataEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#formdataevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLFormElement/formdata_event)

#### Inherited from

SVGGraphicsElement.onformdata

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9095

___

### onfullscreenchange

• **onfullscreenchange**: ``null`` \| (`this`: [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/fullscreenchange_event)

#### Inherited from

SVGGraphicsElement.onfullscreenchange

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7640

___

### onfullscreenerror

• **onfullscreenerror**: ``null`` \| (`this`: [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/fullscreenerror_event)

#### Inherited from

SVGGraphicsElement.onfullscreenerror

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7642

___

### ongamepadconnected

• **ongamepadconnected**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`GamepadEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#gamepadevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/gamepadconnected_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[ongamepadconnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#ongamepadconnected)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25868

___

### ongamepaddisconnected

• **ongamepaddisconnected**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`GamepadEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#gamepadevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/gamepaddisconnected_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[ongamepaddisconnected](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#ongamepaddisconnected)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25870

___

### ongotpointercapture

• **ongotpointercapture**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/gotpointercapture_event)

#### Inherited from

SVGGraphicsElement.ongotpointercapture

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9097

___

### onhashchange

• **onhashchange**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`HashChangeEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#hashchangeevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/hashchange_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onhashchange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onhashchange)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25872

___

### oninput

• **oninput**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/input_event)

#### Inherited from

SVGGraphicsElement.oninput

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9099

___

### oninvalid

• **oninvalid**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLInputElement/invalid_event)

#### Inherited from

SVGGraphicsElement.oninvalid

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9101

___

### onkeydown

• **onkeydown**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`KeyboardEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyboardevent)) => `any`

Fires when the user presses a key.

**`Param`**

The keyboard event

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/keydown_event)

#### Inherited from

SVGGraphicsElement.onkeydown

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9108

___

### onkeypress

• **onkeypress**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`KeyboardEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyboardevent)) => `any`

Fires when the user presses an alphanumeric key.

**`Param`**

The event.

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/keypress_event)

#### Inherited from

SVGGraphicsElement.onkeypress

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9116

___

### onkeyup

• **onkeyup**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`KeyboardEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#keyboardevent)) => `any`

Fires when the user releases a key.

**`Param`**

The keyboard event

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/keyup_event)

#### Inherited from

SVGGraphicsElement.onkeyup

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9123

___

### onlanguagechange

• **onlanguagechange**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/languagechange_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onlanguagechange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onlanguagechange)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25874

___

### onload

• **onload**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Fires immediately after the browser loads the object.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SVGElement/load_event)

#### Inherited from

SVGGraphicsElement.onload

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9130

___

### onloadeddata

• **onloadeddata**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when media data is loaded at the current playback position.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/loadeddata_event)

#### Inherited from

SVGGraphicsElement.onloadeddata

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9137

___

### onloadedmetadata

• **onloadedmetadata**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the duration and dimensions of the media have been determined.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/loadedmetadata_event)

#### Inherited from

SVGGraphicsElement.onloadedmetadata

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9144

___

### onloadstart

• **onloadstart**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when Internet Explorer begins looking for media data.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/loadstart_event)

#### Inherited from

SVGGraphicsElement.onloadstart

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9151

___

### onlostpointercapture

• **onlostpointercapture**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/lostpointercapture_event)

#### Inherited from

SVGGraphicsElement.onlostpointercapture

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9153

___

### onmessage

• **onmessage**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`MessageEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#messageevent)\<`any`\>) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/message_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onmessage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onmessage)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25876

___

### onmessageerror

• **onmessageerror**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`MessageEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#messageevent)\<`any`\>) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/messageerror_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onmessageerror](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onmessageerror)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25878

___

### onmousedown

• **onmousedown**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

Fires when the user clicks the object with either mouse button.

**`Param`**

The mouse event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/mousedown_event)

#### Inherited from

SVGGraphicsElement.onmousedown

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9160

___

### onmouseenter

• **onmouseenter**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/mouseenter_event)

#### Inherited from

SVGGraphicsElement.onmouseenter

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9162

___

### onmouseleave

• **onmouseleave**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/mouseleave_event)

#### Inherited from

SVGGraphicsElement.onmouseleave

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9164

___

### onmousemove

• **onmousemove**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

Fires when the user moves the mouse over the object.

**`Param`**

The mouse event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/mousemove_event)

#### Inherited from

SVGGraphicsElement.onmousemove

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9171

___

### onmouseout

• **onmouseout**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

Fires when the user moves the mouse pointer outside the boundaries of the object.

**`Param`**

The mouse event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/mouseout_event)

#### Inherited from

SVGGraphicsElement.onmouseout

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9178

___

### onmouseover

• **onmouseover**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

Fires when the user moves the mouse pointer into the object.

**`Param`**

The mouse event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/mouseover_event)

#### Inherited from

SVGGraphicsElement.onmouseover

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9185

___

### onmouseup

• **onmouseup**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`MouseEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mouseevent)) => `any`

Fires when the user releases a mouse button while the mouse is over the object.

**`Param`**

The mouse event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/mouseup_event)

#### Inherited from

SVGGraphicsElement.onmouseup

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9192

___

### onoffline

• **onoffline**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/offline_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onoffline](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onoffline)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25880

___

### ononline

• **ononline**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/online_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[ononline](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#ononline)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25882

___

### onpagehide

• **onpagehide**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`PageTransitionEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pagetransitionevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/pagehide_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onpagehide](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onpagehide)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25884

___

### onpageshow

• **onpageshow**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`PageTransitionEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pagetransitionevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/pageshow_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onpageshow](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onpageshow)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25886

___

### onpaste

• **onpaste**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`ClipboardEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#clipboardevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/paste_event)

#### Inherited from

SVGGraphicsElement.onpaste

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9194

___

### onpause

• **onpause**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when playback is paused.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/pause_event)

#### Inherited from

SVGGraphicsElement.onpause

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9201

___

### onplay

• **onplay**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the play method is requested.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/play_event)

#### Inherited from

SVGGraphicsElement.onplay

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9208

___

### onplaying

• **onplaying**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the audio or video has started playing.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/playing_event)

#### Inherited from

SVGGraphicsElement.onplaying

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9215

___

### onpointercancel

• **onpointercancel**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/pointercancel_event)

#### Inherited from

SVGGraphicsElement.onpointercancel

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9217

___

### onpointerdown

• **onpointerdown**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/pointerdown_event)

#### Inherited from

SVGGraphicsElement.onpointerdown

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9219

___

### onpointerenter

• **onpointerenter**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/pointerenter_event)

#### Inherited from

SVGGraphicsElement.onpointerenter

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9221

___

### onpointerleave

• **onpointerleave**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/pointerleave_event)

#### Inherited from

SVGGraphicsElement.onpointerleave

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9223

___

### onpointermove

• **onpointermove**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/pointermove_event)

#### Inherited from

SVGGraphicsElement.onpointermove

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9225

___

### onpointerout

• **onpointerout**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/pointerout_event)

#### Inherited from

SVGGraphicsElement.onpointerout

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9227

___

### onpointerover

• **onpointerover**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/pointerover_event)

#### Inherited from

SVGGraphicsElement.onpointerover

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9229

___

### onpointerup

• **onpointerup**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`PointerEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pointerevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/pointerup_event)

#### Inherited from

SVGGraphicsElement.onpointerup

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9231

___

### onpopstate

• **onpopstate**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`PopStateEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#popstateevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/popstate_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onpopstate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onpopstate)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25888

___

### onprogress

• **onprogress**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`ProgressEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#progressevent)\<`EventTarget`\>) => `any`

Occurs to indicate progress while downloading media data.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/progress_event)

#### Inherited from

SVGGraphicsElement.onprogress

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9238

___

### onratechange

• **onratechange**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the playback rate is increased or decreased.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/ratechange_event)

#### Inherited from

SVGGraphicsElement.onratechange

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9245

___

### onrejectionhandled

• **onrejectionhandled**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`PromiseRejectionEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#promiserejectionevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/rejectionhandled_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onrejectionhandled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onrejectionhandled)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25890

___

### onreset

• **onreset**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Fires when the user resets a form.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLFormElement/reset_event)

#### Inherited from

SVGGraphicsElement.onreset

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9252

___

### onresize

• **onresize**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`UIEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#uievent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLVideoElement/resize_event)

#### Inherited from

SVGGraphicsElement.onresize

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9254

___

### onscroll

• **onscroll**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Fires when the user repositions the scroll box in the scroll bar on the object.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/scroll_event)

#### Inherited from

SVGGraphicsElement.onscroll

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9261

___

### onscrollend

• **onscrollend**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/scrollend_event)

#### Inherited from

SVGGraphicsElement.onscrollend

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9263

___

### onsecuritypolicyviolation

• **onsecuritypolicyviolation**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`SecurityPolicyViolationEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#securitypolicyviolationevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/securitypolicyviolation_event)

#### Inherited from

SVGGraphicsElement.onsecuritypolicyviolation

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9265

___

### onseeked

• **onseeked**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the seek operation ends.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/seeked_event)

#### Inherited from

SVGGraphicsElement.onseeked

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9272

___

### onseeking

• **onseeking**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the current playback position is moved.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/seeking_event)

#### Inherited from

SVGGraphicsElement.onseeking

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9279

___

### onselect

• **onselect**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Fires when the current selection changes.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLInputElement/select_event)

#### Inherited from

SVGGraphicsElement.onselect

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9286

___

### onselectionchange

• **onselectionchange**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/selectionchange_event)

#### Inherited from

SVGGraphicsElement.onselectionchange

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9288

___

### onselectstart

• **onselectstart**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/selectstart_event)

#### Inherited from

SVGGraphicsElement.onselectstart

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9290

___

### onslotchange

• **onslotchange**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLSlotElement/slotchange_event)

#### Inherited from

SVGGraphicsElement.onslotchange

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9292

___

### onstalled

• **onstalled**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the download has stopped.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/stalled_event)

#### Inherited from

SVGGraphicsElement.onstalled

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9299

___

### onstorage

• **onstorage**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`StorageEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#storageevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/storage_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onstorage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onstorage)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25892

___

### onsubmit

• **onsubmit**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`SubmitEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#submitevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLFormElement/submit_event)

#### Inherited from

SVGGraphicsElement.onsubmit

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9301

___

### onsuspend

• **onsuspend**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs if the load operation has been intentionally halted.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/suspend_event)

#### Inherited from

SVGGraphicsElement.onsuspend

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9308

___

### ontimeupdate

• **ontimeupdate**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs to indicate the current playback position.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/timeupdate_event)

#### Inherited from

SVGGraphicsElement.ontimeupdate

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9315

___

### ontoggle

• **ontoggle**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLDetailsElement/toggle_event)

#### Inherited from

SVGGraphicsElement.ontoggle

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9317

___

### ontouchcancel

• `Optional` **ontouchcancel**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`TouchEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#touchevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/touchcancel_event)

#### Inherited from

SVGGraphicsElement.ontouchcancel

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9319

___

### ontouchend

• `Optional` **ontouchend**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`TouchEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#touchevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/touchend_event)

#### Inherited from

SVGGraphicsElement.ontouchend

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9321

___

### ontouchmove

• `Optional` **ontouchmove**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`TouchEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#touchevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/touchmove_event)

#### Inherited from

SVGGraphicsElement.ontouchmove

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9323

___

### ontouchstart

• `Optional` **ontouchstart**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`TouchEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#touchevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/touchstart_event)

#### Inherited from

SVGGraphicsElement.ontouchstart

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9325

___

### ontransitioncancel

• **ontransitioncancel**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`TransitionEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#transitionevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/transitioncancel_event)

#### Inherited from

SVGGraphicsElement.ontransitioncancel

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9327

___

### ontransitionend

• **ontransitionend**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`TransitionEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#transitionevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/transitionend_event)

#### Inherited from

SVGGraphicsElement.ontransitionend

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9329

___

### ontransitionrun

• **ontransitionrun**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`TransitionEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#transitionevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/transitionrun_event)

#### Inherited from

SVGGraphicsElement.ontransitionrun

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9331

___

### ontransitionstart

• **ontransitionstart**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`TransitionEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#transitionevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/transitionstart_event)

#### Inherited from

SVGGraphicsElement.ontransitionstart

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9333

___

### onunhandledrejection

• **onunhandledrejection**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: [`PromiseRejectionEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#promiserejectionevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/unhandledrejection_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onunhandledrejection](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onunhandledrejection)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25894

___

### onunload

• **onunload**: ``null`` \| (`this`: [`WindowEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers), `ev`: `Event`) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Window/unload_event)

#### Inherited from

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[onunload](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#onunload)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:25896

___

### onvolumechange

• **onvolumechange**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when the volume is changed, or playback is muted or unmuted.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/volumechange_event)

#### Inherited from

SVGGraphicsElement.onvolumechange

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9340

___

### onwaiting

• **onwaiting**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

Occurs when playback stops because the next frame of a video resource is not available.

**`Param`**

The event.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLMediaElement/waiting_event)

#### Inherited from

SVGGraphicsElement.onwaiting

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9347

___

### onwebkitanimationend

• **onwebkitanimationend**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

**`Deprecated`**

This is a legacy alias of `onanimationend`.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/animationend_event)

#### Inherited from

SVGGraphicsElement.onwebkitanimationend

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9353

___

### onwebkitanimationiteration

• **onwebkitanimationiteration**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

**`Deprecated`**

This is a legacy alias of `onanimationiteration`.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/animationiteration_event)

#### Inherited from

SVGGraphicsElement.onwebkitanimationiteration

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9359

___

### onwebkitanimationstart

• **onwebkitanimationstart**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

**`Deprecated`**

This is a legacy alias of `onanimationstart`.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/animationstart_event)

#### Inherited from

SVGGraphicsElement.onwebkitanimationstart

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9365

___

### onwebkittransitionend

• **onwebkittransitionend**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: `Event`) => `any`

**`Deprecated`**

This is a legacy alias of `ontransitionend`.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/transitionend_event)

#### Inherited from

SVGGraphicsElement.onwebkittransitionend

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9371

___

### onwheel

• **onwheel**: ``null`` \| (`this`: [`GlobalEventHandlers`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.GlobalEventHandlers), `ev`: [`WheelEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#wheelevent)) => `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/wheel_event)

#### Inherited from

SVGGraphicsElement.onwheel

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:9373

___

### outerHTML

• **outerHTML**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/outerHTML)

#### Inherited from

SVGGraphicsElement.outerHTML

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7644

___

### ownerDocument

• `Readonly` **ownerDocument**: [`Document`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#document)

#### Inherited from

SVGGraphicsElement.ownerDocument

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7645

___

### ownerSVGElement

• `Readonly` **ownerSVGElement**: ``null`` \| [`SVGSVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgsvgelement)

#### Inherited from

SVGGraphicsElement.ownerSVGElement

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:19249

___

### parentElement

• `Readonly` **parentElement**: ``null`` \| [`HTMLElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#htmlelement)

Returns the parent element.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/parentElement)

#### Inherited from

SVGGraphicsElement.parentElement

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16130

___

### parentNode

• `Readonly` **parentNode**: ``null`` \| [`ParentNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ParentNode)

Returns the parent.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/parentNode)

#### Inherited from

SVGGraphicsElement.parentNode

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16136

___

### part

• `Readonly` **part**: [`DOMTokenList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domtokenlist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/part)

#### Inherited from

SVGGraphicsElement.part

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7647

___

### prefix

• `Readonly` **prefix**: ``null`` \| `string`

Returns the namespace prefix.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/prefix)

#### Inherited from

SVGGraphicsElement.prefix

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7653

___

### preserveAspectRatio

• `Readonly` **preserveAspectRatio**: [`SVGAnimatedPreserveAspectRatio`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svganimatedpreserveaspectratio)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SVGMarkerElement/preserveAspectRatio)

#### Inherited from

[SVGFitToViewBox](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGFitToViewBox).[preserveAspectRatio](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGFitToViewBox#preserveaspectratio)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:19915

___

### previousElementSibling

• `Readonly` **previousElementSibling**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

Returns the first preceding sibling that is an element, and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CharacterData/previousElementSibling)

#### Inherited from

SVGGraphicsElement.previousElementSibling

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16360

___

### previousSibling

• `Readonly` **previousSibling**: ``null`` \| [`ChildNode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ChildNode)

Returns the previous sibling.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/previousSibling)

#### Inherited from

SVGGraphicsElement.previousSibling

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16142

___

### requiredExtensions

• `Readonly` **requiredExtensions**: [`SVGStringList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgstringlist)

#### Inherited from

SVGGraphicsElement.requiredExtensions

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20700

___

### role

• **role**: ``null`` \| `string`

#### Inherited from

SVGGraphicsElement.role

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2281

___

### scrollHeight

• `Readonly` **scrollHeight**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollHeight)

#### Inherited from

SVGGraphicsElement.scrollHeight

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7655

___

### scrollLeft

• **scrollLeft**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollLeft)

#### Inherited from

SVGGraphicsElement.scrollLeft

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7657

___

### scrollTop

• **scrollTop**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollTop)

#### Inherited from

SVGGraphicsElement.scrollTop

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7659

___

### scrollWidth

• `Readonly` **scrollWidth**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/scrollWidth)

#### Inherited from

SVGGraphicsElement.scrollWidth

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7661

___

### shadowRoot

• `Readonly` **shadowRoot**: ``null`` \| [`ShadowRoot`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#shadowroot)

Returns element's shadow root, if any, and if shadow root's mode is "open", and null otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/shadowRoot)

#### Inherited from

SVGGraphicsElement.shadowRoot

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7667

___

### slot

• **slot**: `string`

Returns the value of element's slot content attribute. Can be set to change it.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/slot)

#### Inherited from

SVGGraphicsElement.slot

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7673

___

### style

• `Readonly` **style**: [`CSSStyleDeclaration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstyledeclaration)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/style)

#### Inherited from

SVGGraphicsElement.style

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7857

___

### systemLanguage

• `Readonly` **systemLanguage**: [`SVGStringList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgstringlist)

#### Inherited from

SVGGraphicsElement.systemLanguage

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20701

___

### tabIndex

• **tabIndex**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/tabIndex)

#### Inherited from

SVGGraphicsElement.tabIndex

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12051

___

### tagName

• `Readonly` **tagName**: `string`

Returns the HTML-uppercased qualified name.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/tagName)

#### Inherited from

SVGGraphicsElement.tagName

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7679

___

### textContent

• **textContent**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Node/textContent)

#### Inherited from

SVGGraphicsElement.textContent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16144

___

### transform

• `Readonly` **transform**: [`SVGAnimatedTransformList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svganimatedtransformlist)

#### Inherited from

SVGGraphicsElement.transform

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20015

___

### viewBox

• `Readonly` **viewBox**: [`SVGAnimatedRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svganimatedrect)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SVGMarkerElement/viewBox)

#### Inherited from

[SVGFitToViewBox](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGFitToViewBox).[viewBox](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGFitToViewBox#viewbox)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:19917

___

### viewportElement

• `Readonly` **viewportElement**: ``null`` \| [`SVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgelement)

#### Inherited from

SVGGraphicsElement.viewportElement

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:19250

___

### width

• `Readonly` **width**: [`SVGAnimatedLength`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svganimatedlength)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20507

___

### x

• `Readonly` **x**: [`SVGAnimatedLength`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svganimatedlength)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20508

___

### y

• `Readonly` **y**: [`SVGAnimatedLength`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svganimatedlength)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20509

## Methods

### addEventListener

▸ **addEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SVGSVGElementEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElementEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SVGSVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgsvgelement), `ev`: [`SVGSVGElementEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElementEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`AddEventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.AddEventListenerOptions) |

#### Returns

`void`

#### Overrides

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#addeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20537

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

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[addEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#addeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20538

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

SVGGraphicsElement.after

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

SVGGraphicsElement.animate

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:2431

___

### animationsPaused

▸ **animationsPaused**(): `boolean`

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20510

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

SVGGraphicsElement.append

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

SVGGraphicsElement.appendChild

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

#### Inherited from

SVGGraphicsElement.attachShadow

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

SVGGraphicsElement.before

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5607

___

### blur

▸ **blur**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/blur)

#### Returns

`void`

#### Inherited from

SVGGraphicsElement.blur

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12053

___

### checkEnclosure

▸ **checkEnclosure**(`element`, `rect`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | [`SVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgelement) |
| `rect` | [`DOMRectReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectreadonly) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20511

___

### checkIntersection

▸ **checkIntersection**(`element`, `rect`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `element` | [`SVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgelement) |
| `rect` | [`DOMRectReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectreadonly) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20512

___

### checkVisibility

▸ **checkVisibility**(`options?`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`CheckVisibilityOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CheckVisibilityOptions) |

#### Returns

`boolean`

#### Inherited from

SVGGraphicsElement.checkVisibility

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

SVGGraphicsElement.cloneNode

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

#### Inherited from

SVGGraphicsElement.closest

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

#### Inherited from

SVGGraphicsElement.closest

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

#### Inherited from

SVGGraphicsElement.closest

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

#### Inherited from

SVGGraphicsElement.closest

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

SVGGraphicsElement.compareDocumentPosition

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16158

___

### computedStyleMap

▸ **computedStyleMap**(): [`StylePropertyMapReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylepropertymapreadonly)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/computedStyleMap)

#### Returns

[`StylePropertyMapReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylepropertymapreadonly)

#### Inherited from

SVGGraphicsElement.computedStyleMap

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

SVGGraphicsElement.contains

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16164

___

### createSVGAngle

▸ **createSVGAngle**(): [`SVGAngle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgangle)

#### Returns

[`SVGAngle`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgangle)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20513

___

### createSVGLength

▸ **createSVGLength**(): [`SVGLength`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svglength)

#### Returns

[`SVGLength`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svglength)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20514

___

### createSVGMatrix

▸ **createSVGMatrix**(): [`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

#### Returns

[`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20515

___

### createSVGNumber

▸ **createSVGNumber**(): [`SVGNumber`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgnumber)

#### Returns

[`SVGNumber`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgnumber)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20516

___

### createSVGPoint

▸ **createSVGPoint**(): [`DOMPoint`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dompoint)

#### Returns

[`DOMPoint`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dompoint)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20517

___

### createSVGRect

▸ **createSVGRect**(): [`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

#### Returns

[`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20518

___

### createSVGTransform

▸ **createSVGTransform**(): [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Returns

[`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20519

___

### createSVGTransformFromMatrix

▸ **createSVGTransformFromMatrix**(`matrix?`): [`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Parameters

| Name | Type |
| :------ | :------ |
| `matrix?` | [`DOMMatrix2DInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMMatrix2DInit) |

#### Returns

[`SVGTransform`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtransform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20520

___

### deselectAll

▸ **deselectAll**(): `void`

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20521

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

SVGGraphicsElement.dispatchEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8217

___

### focus

▸ **focus**(`options?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/HTMLElement/focus)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`FocusOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.FocusOptions) |

#### Returns

`void`

#### Inherited from

SVGGraphicsElement.focus

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:12055

___

### forceRedraw

▸ **forceRedraw**(): `void`

#### Returns

`void`

**`Deprecated`**

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20523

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

SVGGraphicsElement.getAnimations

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

#### Inherited from

SVGGraphicsElement.getAttribute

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

#### Inherited from

SVGGraphicsElement.getAttributeNS

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7709

___

### getAttributeNames

▸ **getAttributeNames**(): `string`[]

Returns the qualified names of all element's attributes. Can contain duplicates.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getAttributeNames)

#### Returns

`string`[]

#### Inherited from

SVGGraphicsElement.getAttributeNames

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

#### Inherited from

SVGGraphicsElement.getAttributeNode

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

#### Inherited from

SVGGraphicsElement.getAttributeNodeNS

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7719

___

### getBBox

▸ **getBBox**(`options?`): [`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SVGGraphicsElement/getBBox)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`SVGBoundingBoxOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGBoundingBoxOptions) |

#### Returns

[`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

#### Inherited from

SVGGraphicsElement.getBBox

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20017

___

### getBoundingClientRect

▸ **getBoundingClientRect**(): [`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getBoundingClientRect)

#### Returns

[`DOMRect`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrect)

#### Inherited from

SVGGraphicsElement.getBoundingClientRect

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7721

___

### getCTM

▸ **getCTM**(): ``null`` \| [`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

#### Returns

``null`` \| [`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

#### Inherited from

SVGGraphicsElement.getCTM

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20018

___

### getClientRects

▸ **getClientRects**(): [`DOMRectList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectlist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/getClientRects)

#### Returns

[`DOMRectList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectlist)

#### Inherited from

SVGGraphicsElement.getClientRects

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7723

___

### getCurrentTime

▸ **getCurrentTime**(): `number`

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20524

___

### getElementById

▸ **getElementById**(`elementId`): [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

#### Parameters

| Name | Type |
| :------ | :------ |
| `elementId` | `string` |

#### Returns

[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20525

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

#### Inherited from

SVGGraphicsElement.getElementsByClassName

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

#### Inherited from

SVGGraphicsElement.getElementsByTagName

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

#### Inherited from

SVGGraphicsElement.getElementsByTagName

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

#### Inherited from

SVGGraphicsElement.getElementsByTagName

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

#### Inherited from

SVGGraphicsElement.getElementsByTagName

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7735

▸ **getElementsByTagName**(`qualifiedName`): [`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |

#### Returns

[`HTMLCollectionOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.HTMLCollectionOf)\<[`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element)\>

#### Inherited from

SVGGraphicsElement.getElementsByTagName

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

#### Inherited from

SVGGraphicsElement.getElementsByTagNameNS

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

#### Inherited from

SVGGraphicsElement.getElementsByTagNameNS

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

#### Inherited from

SVGGraphicsElement.getElementsByTagNameNS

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

#### Inherited from

SVGGraphicsElement.getElementsByTagNameNS

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7741

___

### getEnclosureList

▸ **getEnclosureList**(`rect`, `referenceElement`): [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`SVGImageElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgimageelement) \| [`SVGCircleElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgcircleelement) \| [`SVGEllipseElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgellipseelement) \| [`SVGLineElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svglineelement) \| [`SVGPathElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpathelement) \| [`SVGPolygonElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpolygonelement) \| [`SVGPolylineElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpolylineelement) \| [`SVGRectElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgrectelement) \| [`SVGTextElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtextelement) \| [`SVGUseElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svguseelement)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `rect` | [`DOMRectReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectreadonly) |
| `referenceElement` | ``null`` \| [`SVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgelement) |

#### Returns

[`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`SVGImageElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgimageelement) \| [`SVGCircleElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgcircleelement) \| [`SVGEllipseElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgellipseelement) \| [`SVGLineElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svglineelement) \| [`SVGPathElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpathelement) \| [`SVGPolygonElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpolygonelement) \| [`SVGPolylineElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpolylineelement) \| [`SVGRectElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgrectelement) \| [`SVGTextElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtextelement) \| [`SVGUseElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svguseelement)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20526

___

### getIntersectionList

▸ **getIntersectionList**(`rect`, `referenceElement`): [`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`SVGImageElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgimageelement) \| [`SVGCircleElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgcircleelement) \| [`SVGEllipseElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgellipseelement) \| [`SVGLineElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svglineelement) \| [`SVGPathElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpathelement) \| [`SVGPolygonElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpolygonelement) \| [`SVGPolylineElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpolylineelement) \| [`SVGRectElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgrectelement) \| [`SVGTextElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtextelement) \| [`SVGUseElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svguseelement)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `rect` | [`DOMRectReadOnly`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#domrectreadonly) |
| `referenceElement` | ``null`` \| [`SVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgelement) |

#### Returns

[`NodeListOf`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NodeListOf)\<[`SVGImageElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgimageelement) \| [`SVGCircleElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgcircleelement) \| [`SVGEllipseElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgellipseelement) \| [`SVGLineElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svglineelement) \| [`SVGPathElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpathelement) \| [`SVGPolygonElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpolygonelement) \| [`SVGPolylineElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgpolylineelement) \| [`SVGRectElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgrectelement) \| [`SVGTextElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgtextelement) \| [`SVGUseElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svguseelement)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20527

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

SVGGraphicsElement.getRootNode

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16170

___

### getScreenCTM

▸ **getScreenCTM**(): ``null`` \| [`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

#### Returns

``null`` \| [`DOMMatrix`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#dommatrix)

#### Inherited from

SVGGraphicsElement.getScreenCTM

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20019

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

#### Inherited from

SVGGraphicsElement.hasAttribute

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

#### Inherited from

SVGGraphicsElement.hasAttributeNS

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7753

___

### hasAttributes

▸ **hasAttributes**(): `boolean`

Returns true if element has attributes, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/hasAttributes)

#### Returns

`boolean`

#### Inherited from

SVGGraphicsElement.hasAttributes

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

SVGGraphicsElement.hasChildNodes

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

#### Inherited from

SVGGraphicsElement.hasPointerCapture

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

#### Inherited from

SVGGraphicsElement.insertAdjacentElement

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

#### Inherited from

SVGGraphicsElement.insertAdjacentHTML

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

#### Inherited from

SVGGraphicsElement.insertAdjacentText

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

SVGGraphicsElement.insertBefore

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

SVGGraphicsElement.isDefaultNamespace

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

SVGGraphicsElement.isEqualNode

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

SVGGraphicsElement.isSameNode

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

SVGGraphicsElement.lookupNamespaceURI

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

SVGGraphicsElement.lookupPrefix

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

#### Inherited from

SVGGraphicsElement.matches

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

SVGGraphicsElement.normalize

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16198

___

### pauseAnimations

▸ **pauseAnimations**(): `void`

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20528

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

SVGGraphicsElement.prepend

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

SVGGraphicsElement.querySelector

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

SVGGraphicsElement.querySelector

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

SVGGraphicsElement.querySelector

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

SVGGraphicsElement.querySelector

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

SVGGraphicsElement.querySelector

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

SVGGraphicsElement.querySelectorAll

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

SVGGraphicsElement.querySelectorAll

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

SVGGraphicsElement.querySelectorAll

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

SVGGraphicsElement.querySelectorAll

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

SVGGraphicsElement.querySelectorAll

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

#### Inherited from

SVGGraphicsElement.releasePointerCapture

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

SVGGraphicsElement.remove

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

#### Inherited from

SVGGraphicsElement.removeAttribute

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

#### Inherited from

SVGGraphicsElement.removeAttributeNS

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

#### Inherited from

SVGGraphicsElement.removeAttributeNode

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

SVGGraphicsElement.removeChild

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16200

___

### removeEventListener

▸ **removeEventListener**\<`K`\>(`type`, `listener`, `options?`): `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `K` | extends keyof [`SVGSVGElementEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElementEventMap) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `K` |
| `listener` | (`this`: [`SVGSVGElement`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#svgsvgelement), `ev`: [`SVGSVGElementEventMap`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SVGSVGElementEventMap)[`K`]) => `any` |
| `options?` | `boolean` \| [`EventListenerOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.EventListenerOptions) |

#### Returns

`void`

#### Overrides

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#removeeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20539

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

[WindowEventHandlers](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers).[removeEventListener](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.WindowEventHandlers#removeeventlistener)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20540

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

SVGGraphicsElement.replaceChild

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

SVGGraphicsElement.replaceChildren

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

SVGGraphicsElement.replaceWith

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

#### Inherited from

SVGGraphicsElement.requestFullscreen

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7797

___

### requestPointerLock

▸ **requestPointerLock**(): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Element/requestPointerLock)

#### Returns

`void`

#### Inherited from

SVGGraphicsElement.requestPointerLock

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

#### Inherited from

SVGGraphicsElement.scroll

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

#### Inherited from

SVGGraphicsElement.scroll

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

#### Inherited from

SVGGraphicsElement.scrollBy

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

#### Inherited from

SVGGraphicsElement.scrollBy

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

#### Inherited from

SVGGraphicsElement.scrollIntoView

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

#### Inherited from

SVGGraphicsElement.scrollTo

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

#### Inherited from

SVGGraphicsElement.scrollTo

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

#### Inherited from

SVGGraphicsElement.setAttribute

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

#### Inherited from

SVGGraphicsElement.setAttributeNS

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

#### Inherited from

SVGGraphicsElement.setAttributeNode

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

#### Inherited from

SVGGraphicsElement.setAttributeNodeNS

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7826

___

### setCurrentTime

▸ **setCurrentTime**(`seconds`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `seconds` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20529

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

#### Inherited from

SVGGraphicsElement.setPointerCapture

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7828

___

### suspendRedraw

▸ **suspendRedraw**(`maxWaitMilliseconds`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `maxWaitMilliseconds` | `number` |

#### Returns

`number`

**`Deprecated`**

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20531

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

#### Inherited from

SVGGraphicsElement.toggleAttribute

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7836

___

### unpauseAnimations

▸ **unpauseAnimations**(): `void`

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20532

___

### unsuspendRedraw

▸ **unsuspendRedraw**(`suspendHandleID`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `suspendHandleID` | `number` |

#### Returns

`void`

**`Deprecated`**

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20534

___

### unsuspendRedrawAll

▸ **unsuspendRedrawAll**(): `void`

#### Returns

`void`

**`Deprecated`**

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:20536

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

#### Inherited from

SVGGraphicsElement.webkitMatchesSelector

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7842
