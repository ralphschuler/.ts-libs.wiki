# Interface: KeyboardEvent

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).KeyboardEvent

KeyboardEvent objects describe a user interaction with the keyboard; each event describes a single interaction between the user and a key (or combination of a key with modifier keys) on the keyboard.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent)

## Hierarchy

- [`UIEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#uievent)

  ↳ **`KeyboardEvent`**

## Table of contents

### Properties

- [AT\_TARGET](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#at_target)
- [BUBBLING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#bubbling_phase)
- [CAPTURING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#capturing_phase)
- [DOM\_KEY\_LOCATION\_LEFT](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#dom_key_location_left)
- [DOM\_KEY\_LOCATION\_NUMPAD](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#dom_key_location_numpad)
- [DOM\_KEY\_LOCATION\_RIGHT](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#dom_key_location_right)
- [DOM\_KEY\_LOCATION\_STANDARD](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#dom_key_location_standard)
- [NONE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#none)
- [altKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#altkey)
- [bubbles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#bubbles)
- [cancelBubble](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#cancelbubble)
- [cancelable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#cancelable)
- [charCode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#charcode)
- [code](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#code)
- [composed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#composed)
- [ctrlKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#ctrlkey)
- [currentTarget](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#currenttarget)
- [defaultPrevented](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#defaultprevented)
- [detail](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#detail)
- [eventPhase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#eventphase)
- [isComposing](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#iscomposing)
- [isTrusted](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#istrusted)
- [key](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#key)
- [keyCode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#keycode)
- [location](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#location)
- [metaKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#metakey)
- [repeat](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#repeat)
- [returnValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#returnvalue)
- [shiftKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#shiftkey)
- [srcElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#srcelement)
- [target](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#target)
- [timeStamp](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#timestamp)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#type)
- [view](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#view)
- [which](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#which)

### Methods

- [composedPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#composedpath)
- [getModifierState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#getmodifierstate)
- [initEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#initevent)
- [initKeyboardEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#initkeyboardevent)
- [initUIEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#inituievent)
- [preventDefault](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#preventdefault)
- [stopImmediatePropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#stopimmediatepropagation)
- [stopPropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.KeyboardEvent#stoppropagation)

## Properties

### AT\_TARGET

• `Readonly` **AT\_TARGET**: ``2``

#### Inherited from

UIEvent.AT\_TARGET

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8100

___

### BUBBLING\_PHASE

• `Readonly` **BUBBLING\_PHASE**: ``3``

#### Inherited from

UIEvent.BUBBLING\_PHASE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8101

___

### CAPTURING\_PHASE

• `Readonly` **CAPTURING\_PHASE**: ``1``

#### Inherited from

UIEvent.CAPTURING\_PHASE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8099

___

### DOM\_KEY\_LOCATION\_LEFT

• `Readonly` **DOM\_KEY\_LOCATION\_LEFT**: ``1``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14416

___

### DOM\_KEY\_LOCATION\_NUMPAD

• `Readonly` **DOM\_KEY\_LOCATION\_NUMPAD**: ``3``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14418

___

### DOM\_KEY\_LOCATION\_RIGHT

• `Readonly` **DOM\_KEY\_LOCATION\_RIGHT**: ``2``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14417

___

### DOM\_KEY\_LOCATION\_STANDARD

• `Readonly` **DOM\_KEY\_LOCATION\_STANDARD**: ``0``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14415

___

### NONE

• `Readonly` **NONE**: ``0``

#### Inherited from

UIEvent.NONE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8098

___

### altKey

• `Readonly` **altKey**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/altKey)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14382

___

### bubbles

• `Readonly` **bubbles**: `boolean`

Returns true or false depending on how event was initialized. True if event goes through its target's ancestors in reverse tree order, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/bubbles)

#### Inherited from

UIEvent.bubbles

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7995

___

### cancelBubble

• **cancelBubble**: `boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/cancelBubble)

#### Inherited from

UIEvent.cancelBubble

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8001

___

### cancelable

• `Readonly` **cancelable**: `boolean`

Returns true or false depending on how event was initialized. Its return value does not always carry meaning, but true can indicate that part of the operation during which event was dispatched, can be canceled by invoking the preventDefault() method.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/cancelable)

#### Inherited from

UIEvent.cancelable

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8007

___

### charCode

• `Readonly` **charCode**: `number`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/charCode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14388

___

### code

• `Readonly` **code**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/code)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14390

___

### composed

• `Readonly` **composed**: `boolean`

Returns true or false depending on how event was initialized. True if event invokes listeners past a ShadowRoot node that is the root of its target, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/composed)

#### Inherited from

UIEvent.composed

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8013

___

### ctrlKey

• `Readonly` **ctrlKey**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/ctrlKey)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14392

___

### currentTarget

• `Readonly` **currentTarget**: ``null`` \| `EventTarget`

Returns the object whose event listener's callback is currently being invoked.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/currentTarget)

#### Inherited from

UIEvent.currentTarget

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8019

___

### defaultPrevented

• `Readonly` **defaultPrevented**: `boolean`

Returns true if preventDefault() was invoked successfully to indicate cancelation, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/defaultPrevented)

#### Inherited from

UIEvent.defaultPrevented

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8025

___

### detail

• `Readonly` **detail**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/UIEvent/detail)

#### Inherited from

UIEvent.detail

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22505

___

### eventPhase

• `Readonly` **eventPhase**: `number`

Returns the event's phase, which is one of NONE, CAPTURING_PHASE, AT_TARGET, and BUBBLING_PHASE.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/eventPhase)

#### Inherited from

UIEvent.eventPhase

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8031

___

### isComposing

• `Readonly` **isComposing**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/isComposing)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14394

___

### isTrusted

• `Readonly` **isTrusted**: `boolean`

Returns true if event was dispatched by the user agent, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/isTrusted)

#### Inherited from

UIEvent.isTrusted

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8037

___

### key

• `Readonly` **key**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/key)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14396

___

### keyCode

• `Readonly` **keyCode**: `number`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/keyCode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14402

___

### location

• `Readonly` **location**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/location)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14404

___

### metaKey

• `Readonly` **metaKey**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/metaKey)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14406

___

### repeat

• `Readonly` **repeat**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/repeat)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14408

___

### returnValue

• **returnValue**: `boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/returnValue)

#### Inherited from

UIEvent.returnValue

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8043

___

### shiftKey

• `Readonly` **shiftKey**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/shiftKey)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14410

___

### srcElement

• `Readonly` **srcElement**: ``null`` \| `EventTarget`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/srcElement)

#### Inherited from

UIEvent.srcElement

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8049

___

### target

• `Readonly` **target**: ``null`` \| `EventTarget`

Returns the object to which event is dispatched (its target).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/target)

#### Inherited from

UIEvent.target

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8055

___

### timeStamp

• `Readonly` **timeStamp**: `number`

Returns the event's timestamp as the number of milliseconds measured relative to the time origin.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/timeStamp)

#### Inherited from

UIEvent.timeStamp

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8061

___

### type

• `Readonly` **type**: `string`

Returns the type of event, e.g. "click", "hashchange", or "submit".

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/type)

#### Inherited from

UIEvent.type

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8067

___

### view

• `Readonly` **view**: ``null`` \| [`Window`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#window)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/UIEvent/view)

#### Inherited from

UIEvent.view

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22507

___

### which

• `Readonly` **which**: `number`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/UIEvent/which)

#### Inherited from

UIEvent.which

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22513

## Methods

### composedPath

▸ **composedPath**(): `EventTarget`[]

Returns the invocation target objects of event's path (objects on which listeners will be invoked), except for any nodes in shadow trees of which the shadow root's mode is "closed" that are not reachable from event's currentTarget.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/composedPath)

#### Returns

`EventTarget`[]

#### Inherited from

UIEvent.composedPath

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8073

___

### getModifierState

▸ **getModifierState**(`keyArg`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/KeyboardEvent/getModifierState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyArg` | `string` |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14412

___

### initEvent

▸ **initEvent**(`type`, `bubbles?`, `cancelable?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `bubbles?` | `boolean` |
| `cancelable?` | `boolean` |

#### Returns

`void`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/initEvent)

#### Inherited from

UIEvent.initEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8079

___

### initKeyboardEvent

▸ **initKeyboardEvent**(`typeArg`, `bubblesArg?`, `cancelableArg?`, `viewArg?`, `keyArg?`, `locationArg?`, `ctrlKey?`, `altKey?`, `shiftKey?`, `metaKey?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `typeArg` | `string` |
| `bubblesArg?` | `boolean` |
| `cancelableArg?` | `boolean` |
| `viewArg?` | ``null`` \| [`Window`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#window) |
| `keyArg?` | `string` |
| `locationArg?` | `number` |
| `ctrlKey?` | `boolean` |
| `altKey?` | `boolean` |
| `shiftKey?` | `boolean` |
| `metaKey?` | `boolean` |

#### Returns

`void`

**`Deprecated`**

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14414

___

### initUIEvent

▸ **initUIEvent**(`typeArg`, `bubblesArg?`, `cancelableArg?`, `viewArg?`, `detailArg?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `typeArg` | `string` |
| `bubblesArg?` | `boolean` |
| `cancelableArg?` | `boolean` |
| `viewArg?` | ``null`` \| [`Window`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#window) |
| `detailArg?` | `number` |

#### Returns

`void`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/UIEvent/initUIEvent)

#### Inherited from

UIEvent.initUIEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:22519

___

### preventDefault

▸ **preventDefault**(): `void`

If invoked when the cancelable attribute value is true, and while executing a listener for the event with passive set to false, signals to the operation that caused event to be dispatched that it needs to be canceled.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/preventDefault)

#### Returns

`void`

#### Inherited from

UIEvent.preventDefault

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8085

___

### stopImmediatePropagation

▸ **stopImmediatePropagation**(): `void`

Invoking this method prevents event from reaching any registered event listeners after the current one finishes running and, when dispatched in a tree, also prevents event from reaching any other objects.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/stopImmediatePropagation)

#### Returns

`void`

#### Inherited from

UIEvent.stopImmediatePropagation

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8091

___

### stopPropagation

▸ **stopPropagation**(): `void`

When dispatched in a tree, invoking this method prevents event from reaching any objects other than the current object.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/stopPropagation)

#### Returns

`void`

#### Inherited from

UIEvent.stopPropagation

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8097
