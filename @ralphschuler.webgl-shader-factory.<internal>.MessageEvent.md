# Interface: MessageEvent\<T\>

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).MessageEvent

A message received by a target object.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MessageEvent)

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `any` |

## Hierarchy

- `Event`

  ↳ **`MessageEvent`**

## Table of contents

### Properties

- [AT\_TARGET](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#at_target)
- [BUBBLING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#bubbling_phase)
- [CAPTURING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#capturing_phase)
- [NONE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#none)
- [bubbles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#bubbles)
- [cancelBubble](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#cancelbubble)
- [cancelable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#cancelable)
- [composed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#composed)
- [currentTarget](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#currenttarget)
- [data](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#data)
- [defaultPrevented](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#defaultprevented)
- [eventPhase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#eventphase)
- [isTrusted](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#istrusted)
- [lastEventId](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#lasteventid)
- [origin](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#origin)
- [ports](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#ports)
- [returnValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#returnvalue)
- [source](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#source)
- [srcElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#srcelement)
- [target](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#target)
- [timeStamp](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#timestamp)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#type)

### Methods

- [composedPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#composedpath)
- [initEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#initevent)
- [initMessageEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#initmessageevent)
- [preventDefault](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#preventdefault)
- [stopImmediatePropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#stopimmediatepropagation)
- [stopPropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MessageEvent#stoppropagation)

## Properties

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

### NONE

• `Readonly` **NONE**: ``0``

#### Inherited from

Event.NONE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8098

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

### data

• `Readonly` **data**: `T`

Returns the data of the message.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MessageEvent/data)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15420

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

### lastEventId

• `Readonly` **lastEventId**: `string`

Returns the last event ID string, for server-sent events.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MessageEvent/lastEventId)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15426

___

### origin

• `Readonly` **origin**: `string`

Returns the origin of the message, for server-sent events and cross-document messaging.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MessageEvent/origin)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15432

___

### ports

• `Readonly` **ports**: readonly `MessagePort`[]

Returns the MessagePort array sent with the message, for cross-document messaging and channel messaging.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MessageEvent/ports)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15438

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

### source

• `Readonly` **source**: ``null`` \| [`MessageEventSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#messageeventsource)

Returns the WindowProxy of the source window, for cross-document messaging, and the MessagePort being attached, in the connect event fired at SharedWorkerGlobalScope objects.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MessageEvent/source)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15444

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

### initMessageEvent

▸ **initMessageEvent**(`type`, `bubbles?`, `cancelable?`, `data?`, `origin?`, `lastEventId?`, `source?`, `ports?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | `string` |
| `bubbles?` | `boolean` |
| `cancelable?` | `boolean` |
| `data?` | `any` |
| `origin?` | `string` |
| `lastEventId?` | `string` |
| `source?` | ``null`` \| [`MessageEventSource`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#messageeventsource) |
| `ports?` | `MessagePort`[] |

#### Returns

`void`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/MessageEvent/initMessageEvent)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15450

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
