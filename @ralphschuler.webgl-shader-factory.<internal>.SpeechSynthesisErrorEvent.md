# Interface: SpeechSynthesisErrorEvent

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SpeechSynthesisErrorEvent

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisErrorEvent)

## Hierarchy

- [`SpeechSynthesisEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisevent)

  ↳ **`SpeechSynthesisErrorEvent`**

## Table of contents

### Properties

- [AT\_TARGET](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#at_target)
- [BUBBLING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#bubbling_phase)
- [CAPTURING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#capturing_phase)
- [NONE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#none)
- [bubbles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#bubbles)
- [cancelBubble](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#cancelbubble)
- [cancelable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#cancelable)
- [charIndex](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#charindex)
- [charLength](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#charlength)
- [composed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#composed)
- [currentTarget](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#currenttarget)
- [defaultPrevented](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#defaultprevented)
- [elapsedTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#elapsedtime)
- [error](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#error)
- [eventPhase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#eventphase)
- [isTrusted](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#istrusted)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#name)
- [returnValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#returnvalue)
- [srcElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#srcelement)
- [target](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#target)
- [timeStamp](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#timestamp)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#type)
- [utterance](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#utterance)

### Methods

- [composedPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#composedpath)
- [initEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#initevent)
- [preventDefault](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#preventdefault)
- [stopImmediatePropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#stopimmediatepropagation)
- [stopPropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SpeechSynthesisErrorEvent#stoppropagation)

## Properties

### AT\_TARGET

• `Readonly` **AT\_TARGET**: ``2``

#### Inherited from

SpeechSynthesisEvent.AT\_TARGET

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8100

___

### BUBBLING\_PHASE

• `Readonly` **BUBBLING\_PHASE**: ``3``

#### Inherited from

SpeechSynthesisEvent.BUBBLING\_PHASE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8101

___

### CAPTURING\_PHASE

• `Readonly` **CAPTURING\_PHASE**: ``1``

#### Inherited from

SpeechSynthesisEvent.CAPTURING\_PHASE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8099

___

### NONE

• `Readonly` **NONE**: ``0``

#### Inherited from

SpeechSynthesisEvent.NONE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8098

___

### bubbles

• `Readonly` **bubbles**: `boolean`

Returns true or false depending on how event was initialized. True if event goes through its target's ancestors in reverse tree order, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/bubbles)

#### Inherited from

SpeechSynthesisEvent.bubbles

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7995

___

### cancelBubble

• **cancelBubble**: `boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/cancelBubble)

#### Inherited from

SpeechSynthesisEvent.cancelBubble

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8001

___

### cancelable

• `Readonly` **cancelable**: `boolean`

Returns true or false depending on how event was initialized. Its return value does not always carry meaning, but true can indicate that part of the operation during which event was dispatched, can be canceled by invoking the preventDefault() method.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/cancelable)

#### Inherited from

SpeechSynthesisEvent.cancelable

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8007

___

### charIndex

• `Readonly` **charIndex**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisEvent/charIndex)

#### Inherited from

SpeechSynthesisEvent.charIndex

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21483

___

### charLength

• `Readonly` **charLength**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisEvent/charLength)

#### Inherited from

SpeechSynthesisEvent.charLength

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21485

___

### composed

• `Readonly` **composed**: `boolean`

Returns true or false depending on how event was initialized. True if event invokes listeners past a ShadowRoot node that is the root of its target, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/composed)

#### Inherited from

SpeechSynthesisEvent.composed

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8013

___

### currentTarget

• `Readonly` **currentTarget**: ``null`` \| `EventTarget`

Returns the object whose event listener's callback is currently being invoked.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/currentTarget)

#### Inherited from

SpeechSynthesisEvent.currentTarget

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8019

___

### defaultPrevented

• `Readonly` **defaultPrevented**: `boolean`

Returns true if preventDefault() was invoked successfully to indicate cancelation, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/defaultPrevented)

#### Inherited from

SpeechSynthesisEvent.defaultPrevented

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8025

___

### elapsedTime

• `Readonly` **elapsedTime**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisEvent/elapsedTime)

#### Inherited from

SpeechSynthesisEvent.elapsedTime

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21487

___

### error

• `Readonly` **error**: [`SpeechSynthesisErrorCode`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesiserrorcode)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisErrorEvent/error)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21468

___

### eventPhase

• `Readonly` **eventPhase**: `number`

Returns the event's phase, which is one of NONE, CAPTURING_PHASE, AT_TARGET, and BUBBLING_PHASE.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/eventPhase)

#### Inherited from

SpeechSynthesisEvent.eventPhase

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8031

___

### isTrusted

• `Readonly` **isTrusted**: `boolean`

Returns true if event was dispatched by the user agent, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/isTrusted)

#### Inherited from

SpeechSynthesisEvent.isTrusted

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8037

___

### name

• `Readonly` **name**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisEvent/name)

#### Inherited from

SpeechSynthesisEvent.name

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21489

___

### returnValue

• **returnValue**: `boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/returnValue)

#### Inherited from

SpeechSynthesisEvent.returnValue

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8043

___

### srcElement

• `Readonly` **srcElement**: ``null`` \| `EventTarget`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/srcElement)

#### Inherited from

SpeechSynthesisEvent.srcElement

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8049

___

### target

• `Readonly` **target**: ``null`` \| `EventTarget`

Returns the object to which event is dispatched (its target).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/target)

#### Inherited from

SpeechSynthesisEvent.target

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8055

___

### timeStamp

• `Readonly` **timeStamp**: `number`

Returns the event's timestamp as the number of milliseconds measured relative to the time origin.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/timeStamp)

#### Inherited from

SpeechSynthesisEvent.timeStamp

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8061

___

### type

• `Readonly` **type**: `string`

Returns the type of event, e.g. "click", "hashchange", or "submit".

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/type)

#### Inherited from

SpeechSynthesisEvent.type

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8067

___

### utterance

• `Readonly` **utterance**: [`SpeechSynthesisUtterance`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#speechsynthesisutterance)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SpeechSynthesisEvent/utterance)

#### Inherited from

SpeechSynthesisEvent.utterance

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21491

## Methods

### composedPath

▸ **composedPath**(): `EventTarget`[]

Returns the invocation target objects of event's path (objects on which listeners will be invoked), except for any nodes in shadow trees of which the shadow root's mode is "closed" that are not reachable from event's currentTarget.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/composedPath)

#### Returns

`EventTarget`[]

#### Inherited from

SpeechSynthesisEvent.composedPath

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

SpeechSynthesisEvent.initEvent

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8079

___

### preventDefault

▸ **preventDefault**(): `void`

If invoked when the cancelable attribute value is true, and while executing a listener for the event with passive set to false, signals to the operation that caused event to be dispatched that it needs to be canceled.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/preventDefault)

#### Returns

`void`

#### Inherited from

SpeechSynthesisEvent.preventDefault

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

SpeechSynthesisEvent.stopImmediatePropagation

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

SpeechSynthesisEvent.stopPropagation

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8097
