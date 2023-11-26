# Interface: MutationEvent

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MutationEvent

Provides event properties that are specific to modifications to the Document Object Model (DOM) hierarchy and nodes.

**`Deprecated`**

DOM4 [DOM] provides a new mechanism using a MutationObserver interface which addresses the use cases that mutation events solve, but in a more performant manner. Thus, this specification describes mutation events for reference and completeness of legacy behavior, but deprecates the use of the MutationEvent interface.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MutationEvent)

## Hierarchy

- `Event`

  ↳ **`MutationEvent`**

## Table of contents

### Properties

- [ADDITION](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#addition)
- [AT\_TARGET](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#at_target)
- [BUBBLING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#bubbling_phase)
- [CAPTURING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#capturing_phase)
- [MODIFICATION](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#modification)
- [NONE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#none)
- [REMOVAL](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#removal)
- [attrChange](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#attrchange)
- [attrName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#attrname)
- [bubbles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#bubbles)
- [cancelBubble](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#cancelbubble)
- [cancelable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#cancelable)
- [composed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#composed)
- [currentTarget](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#currenttarget)
- [defaultPrevented](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#defaultprevented)
- [eventPhase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#eventphase)
- [isTrusted](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#istrusted)
- [newValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#newvalue)
- [prevValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#prevvalue)
- [relatedNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#relatednode)
- [returnValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#returnvalue)
- [srcElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#srcelement)
- [target](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#target)
- [timeStamp](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#timestamp)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#type)

### Methods

- [composedPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#composedpath)
- [initEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#initevent)
- [initMutationEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#initmutationevent)
- [preventDefault](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#preventdefault)
- [stopImmediatePropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#stopimmediatepropagation)
- [stopPropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MutationEvent#stoppropagation)

## Properties

### ADDITION

• `Readonly` **ADDITION**: ``2``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15685

___

### AT\_TARGET

• `Readonly` **AT\_TARGET**: ``2``

#### Inherited from

Event.AT\_TARGET

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8100

___

### BUBBLING\_PHASE

• `Readonly` **BUBBLING\_PHASE**: ``3``

#### Inherited from

Event.BUBBLING\_PHASE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8101

___

### CAPTURING\_PHASE

• `Readonly` **CAPTURING\_PHASE**: ``1``

#### Inherited from

Event.CAPTURING\_PHASE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8099

___

### MODIFICATION

• `Readonly` **MODIFICATION**: ``1``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15684

___

### NONE

• `Readonly` **NONE**: ``0``

#### Inherited from

Event.NONE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8098

___

### REMOVAL

• `Readonly` **REMOVAL**: ``3``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15686

___

### attrChange

• `Readonly` **attrChange**: `number`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MutationEvent/attrChange)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15653

___

### attrName

• `Readonly` **attrName**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MutationEvent/attrName)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15659

___

### bubbles

• `Readonly` **bubbles**: `boolean`

Returns true or false depending on how event was initialized. True if event goes through its target's ancestors in reverse tree order, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/bubbles)

#### Inherited from

Event.bubbles

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7995

___

### cancelBubble

• **cancelBubble**: `boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/cancelBubble)

#### Inherited from

Event.cancelBubble

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8001

___

### cancelable

• `Readonly` **cancelable**: `boolean`

Returns true or false depending on how event was initialized. Its return value does not always carry meaning, but true can indicate that part of the operation during which event was dispatched, can be canceled by invoking the preventDefault() method.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/cancelable)

#### Inherited from

Event.cancelable

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8007

___

### composed

• `Readonly` **composed**: `boolean`

Returns true or false depending on how event was initialized. True if event invokes listeners past a ShadowRoot node that is the root of its target, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/composed)

#### Inherited from

Event.composed

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8013

___

### currentTarget

• `Readonly` **currentTarget**: ``null`` \| `EventTarget`

Returns the object whose event listener's callback is currently being invoked.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/currentTarget)

#### Inherited from

Event.currentTarget

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8019

___

### defaultPrevented

• `Readonly` **defaultPrevented**: `boolean`

Returns true if preventDefault() was invoked successfully to indicate cancelation, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/defaultPrevented)

#### Inherited from

Event.defaultPrevented

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8025

___

### eventPhase

• `Readonly` **eventPhase**: `number`

Returns the event's phase, which is one of NONE, CAPTURING_PHASE, AT_TARGET, and BUBBLING_PHASE.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/eventPhase)

#### Inherited from

Event.eventPhase

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8031

___

### isTrusted

• `Readonly` **isTrusted**: `boolean`

Returns true if event was dispatched by the user agent, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/isTrusted)

#### Inherited from

Event.isTrusted

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8037

___

### newValue

• `Readonly` **newValue**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MutationEvent/newValue)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15665

___

### prevValue

• `Readonly` **prevValue**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MutationEvent/prevValue)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15671

___

### relatedNode

• `Readonly` **relatedNode**: ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MutationEvent/relatedNode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15677

___

### returnValue

• **returnValue**: `boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/returnValue)

#### Inherited from

Event.returnValue

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8043

___

### srcElement

• `Readonly` **srcElement**: ``null`` \| `EventTarget`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/srcElement)

#### Inherited from

Event.srcElement

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8049

___

### target

• `Readonly` **target**: ``null`` \| `EventTarget`

Returns the object to which event is dispatched (its target).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/target)

#### Inherited from

Event.target

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8055

___

### timeStamp

• `Readonly` **timeStamp**: `number`

Returns the event's timestamp as the number of milliseconds measured relative to the time origin.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/timeStamp)

#### Inherited from

Event.timeStamp

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8061

___

### type

• `Readonly` **type**: `string`

Returns the type of event, e.g. "click", "hashchange", or "submit".

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/type)

#### Inherited from

Event.type

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8067

## Methods

### composedPath

▸ **composedPath**(): `EventTarget`[]

Returns the invocation target objects of event's path (objects on which listeners will be invoked), except for any nodes in shadow trees of which the shadow root's mode is "closed" that are not reachable from event's currentTarget.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/composedPath)

#### Returns

`EventTarget`[]

#### Inherited from

Event.composedPath

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8073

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

Event.initEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8079

___

### initMutationEvent

▸ **initMutationEvent**(`typeArg`, `bubblesArg?`, `cancelableArg?`, `relatedNodeArg?`, `prevValueArg?`, `newValueArg?`, `attrNameArg?`, `attrChangeArg?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `typeArg` | `string` |
| `bubblesArg?` | `boolean` |
| `cancelableArg?` | `boolean` |
| `relatedNodeArg?` | ``null`` \| [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `prevValueArg?` | `string` |
| `newValueArg?` | `string` |
| `attrNameArg?` | `string` |
| `attrChangeArg?` | `number` |

#### Returns

`void`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MutationEvent/initMutationEvent)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15683

___

### preventDefault

▸ **preventDefault**(): `void`

If invoked when the cancelable attribute value is true, and while executing a listener for the event with passive set to false, signals to the operation that caused event to be dispatched that it needs to be canceled.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/preventDefault)

#### Returns

`void`

#### Inherited from

Event.preventDefault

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

Event.stopImmediatePropagation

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

Event.stopPropagation

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8097
