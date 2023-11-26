# Interface: SecurityPolicyViolationEvent

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).SecurityPolicyViolationEvent

Inherits from Event, and represents the event object of an event sent on a document or worker when its content security policy is violated.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent)

## Hierarchy

- `Event`

  ↳ **`SecurityPolicyViolationEvent`**

## Table of contents

### Properties

- [AT\_TARGET](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#at_target)
- [BUBBLING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#bubbling_phase)
- [CAPTURING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#capturing_phase)
- [NONE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#none)
- [blockedURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#blockeduri)
- [bubbles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#bubbles)
- [cancelBubble](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#cancelbubble)
- [cancelable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#cancelable)
- [columnNumber](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#columnnumber)
- [composed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#composed)
- [currentTarget](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#currenttarget)
- [defaultPrevented](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#defaultprevented)
- [disposition](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#disposition)
- [documentURI](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#documenturi)
- [effectiveDirective](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#effectivedirective)
- [eventPhase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#eventphase)
- [isTrusted](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#istrusted)
- [lineNumber](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#linenumber)
- [originalPolicy](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#originalpolicy)
- [referrer](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#referrer)
- [returnValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#returnvalue)
- [sample](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#sample)
- [sourceFile](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#sourcefile)
- [srcElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#srcelement)
- [statusCode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#statuscode)
- [target](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#target)
- [timeStamp](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#timestamp)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#type)
- [violatedDirective](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#violateddirective)

### Methods

- [composedPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#composedpath)
- [initEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#initevent)
- [preventDefault](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#preventdefault)
- [stopImmediatePropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#stopimmediatepropagation)
- [stopPropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.SecurityPolicyViolationEvent#stoppropagation)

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

### blockedURI

• `Readonly` **blockedURI**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/blockedURI)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21042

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

### columnNumber

• `Readonly` **columnNumber**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/columnNumber)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21044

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

### disposition

• `Readonly` **disposition**: [`SecurityPolicyViolationEventDisposition`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#securitypolicyviolationeventdisposition)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/disposition)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21046

___

### documentURI

• `Readonly` **documentURI**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/documentURI)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21048

___

### effectiveDirective

• `Readonly` **effectiveDirective**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/effectiveDirective)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21050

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

### lineNumber

• `Readonly` **lineNumber**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/lineNumber)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21052

___

### originalPolicy

• `Readonly` **originalPolicy**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/originalPolicy)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21054

___

### referrer

• `Readonly` **referrer**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/referrer)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21056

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

### sample

• `Readonly` **sample**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/sample)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21058

___

### sourceFile

• `Readonly` **sourceFile**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/sourceFile)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21060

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

### statusCode

• `Readonly` **statusCode**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/statusCode)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21062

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

___

### violatedDirective

• `Readonly` **violatedDirective**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/SecurityPolicyViolationEvent/violatedDirective)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21064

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
