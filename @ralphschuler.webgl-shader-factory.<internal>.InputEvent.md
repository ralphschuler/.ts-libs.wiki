# Interface: InputEvent

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).InputEvent

[MDN Reference](https://developer.mozilla.org/docs/Web/API/InputEvent)

## Hierarchy

- [`UIEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#uievent)

  ↳ **`InputEvent`**

## Table of contents

### Properties

- [AT\_TARGET](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#at_target)
- [BUBBLING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#bubbling_phase)
- [CAPTURING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#capturing_phase)
- [NONE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#none)
- [bubbles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#bubbles)
- [cancelBubble](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#cancelbubble)
- [cancelable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#cancelable)
- [composed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#composed)
- [currentTarget](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#currenttarget)
- [data](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#data)
- [dataTransfer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#datatransfer)
- [defaultPrevented](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#defaultprevented)
- [detail](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#detail)
- [eventPhase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#eventphase)
- [inputType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#inputtype)
- [isComposing](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#iscomposing)
- [isTrusted](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#istrusted)
- [returnValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#returnvalue)
- [srcElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#srcelement)
- [target](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#target)
- [timeStamp](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#timestamp)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#type)
- [view](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#view)
- [which](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#which)

### Methods

- [composedPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#composedpath)
- [getTargetRanges](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#gettargetranges)
- [initEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#initevent)
- [initUIEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#inituievent)
- [preventDefault](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#preventdefault)
- [stopImmediatePropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#stopimmediatepropagation)
- [stopPropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.InputEvent#stoppropagation)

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

### NONE

• `Readonly` **NONE**: ``0``

#### Inherited from

UIEvent.NONE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8098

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

### composed

• `Readonly` **composed**: `boolean`

Returns true or false depending on how event was initialized. True if event invokes listeners past a ShadowRoot node that is the root of its target, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/composed)

#### Inherited from

UIEvent.composed

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8013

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

### data

• `Readonly` **data**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/InputEvent/data)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14300

___

### dataTransfer

• `Readonly` **dataTransfer**: ``null`` \| [`DataTransfer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#datatransfer)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/InputEvent/dataTransfer)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14302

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

### inputType

• `Readonly` **inputType**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/InputEvent/inputType)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14304

___

### isComposing

• `Readonly` **isComposing**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/InputEvent/isComposing)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14306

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

### returnValue

• **returnValue**: `boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/returnValue)

#### Inherited from

UIEvent.returnValue

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8043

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

### getTargetRanges

▸ **getTargetRanges**(): [`StaticRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#staticrange)[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/InputEvent/getTargetRanges)

#### Returns

[`StaticRange`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#staticrange)[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:14308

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
