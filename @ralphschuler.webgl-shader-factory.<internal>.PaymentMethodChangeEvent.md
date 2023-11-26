# Interface: PaymentMethodChangeEvent

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).PaymentMethodChangeEvent

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PaymentMethodChangeEvent)

## Hierarchy

- [`PaymentRequestUpdateEvent`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#paymentrequestupdateevent)

  ↳ **`PaymentMethodChangeEvent`**

## Table of contents

### Properties

- [AT\_TARGET](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#at_target)
- [BUBBLING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#bubbling_phase)
- [CAPTURING\_PHASE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#capturing_phase)
- [NONE](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#none)
- [bubbles](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#bubbles)
- [cancelBubble](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#cancelbubble)
- [cancelable](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#cancelable)
- [composed](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#composed)
- [currentTarget](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#currenttarget)
- [defaultPrevented](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#defaultprevented)
- [eventPhase](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#eventphase)
- [isTrusted](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#istrusted)
- [methodDetails](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#methoddetails)
- [methodName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#methodname)
- [returnValue](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#returnvalue)
- [srcElement](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#srcelement)
- [target](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#target)
- [timeStamp](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#timestamp)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#type)

### Methods

- [composedPath](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#composedpath)
- [initEvent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#initevent)
- [preventDefault](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#preventdefault)
- [stopImmediatePropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#stopimmediatepropagation)
- [stopPropagation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#stoppropagation)
- [updateWith](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentMethodChangeEvent#updatewith)

## Properties

### AT\_TARGET

• `Readonly` **AT\_TARGET**: ``2``

#### Inherited from

PaymentRequestUpdateEvent.AT\_TARGET

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8100

___

### BUBBLING\_PHASE

• `Readonly` **BUBBLING\_PHASE**: ``3``

#### Inherited from

PaymentRequestUpdateEvent.BUBBLING\_PHASE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8101

___

### CAPTURING\_PHASE

• `Readonly` **CAPTURING\_PHASE**: ``1``

#### Inherited from

PaymentRequestUpdateEvent.CAPTURING\_PHASE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8099

___

### NONE

• `Readonly` **NONE**: ``0``

#### Inherited from

PaymentRequestUpdateEvent.NONE

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8098

___

### bubbles

• `Readonly` **bubbles**: `boolean`

Returns true or false depending on how event was initialized. True if event goes through its target's ancestors in reverse tree order, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/bubbles)

#### Inherited from

PaymentRequestUpdateEvent.bubbles

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:7995

___

### cancelBubble

• **cancelBubble**: `boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/cancelBubble)

#### Inherited from

PaymentRequestUpdateEvent.cancelBubble

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8001

___

### cancelable

• `Readonly` **cancelable**: `boolean`

Returns true or false depending on how event was initialized. Its return value does not always carry meaning, but true can indicate that part of the operation during which event was dispatched, can be canceled by invoking the preventDefault() method.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/cancelable)

#### Inherited from

PaymentRequestUpdateEvent.cancelable

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8007

___

### composed

• `Readonly` **composed**: `boolean`

Returns true or false depending on how event was initialized. True if event invokes listeners past a ShadowRoot node that is the root of its target, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/composed)

#### Inherited from

PaymentRequestUpdateEvent.composed

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8013

___

### currentTarget

• `Readonly` **currentTarget**: ``null`` \| `EventTarget`

Returns the object whose event listener's callback is currently being invoked.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/currentTarget)

#### Inherited from

PaymentRequestUpdateEvent.currentTarget

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8019

___

### defaultPrevented

• `Readonly` **defaultPrevented**: `boolean`

Returns true if preventDefault() was invoked successfully to indicate cancelation, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/defaultPrevented)

#### Inherited from

PaymentRequestUpdateEvent.defaultPrevented

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8025

___

### eventPhase

• `Readonly` **eventPhase**: `number`

Returns the event's phase, which is one of NONE, CAPTURING_PHASE, AT_TARGET, and BUBBLING_PHASE.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/eventPhase)

#### Inherited from

PaymentRequestUpdateEvent.eventPhase

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8031

___

### isTrusted

• `Readonly` **isTrusted**: `boolean`

Returns true if event was dispatched by the user agent, and false otherwise.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/isTrusted)

#### Inherited from

PaymentRequestUpdateEvent.isTrusted

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8037

___

### methodDetails

• `Readonly` **methodDetails**: `any`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PaymentMethodChangeEvent/methodDetails)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16856

___

### methodName

• `Readonly` **methodName**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PaymentMethodChangeEvent/methodName)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16858

___

### returnValue

• **returnValue**: `boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/returnValue)

#### Inherited from

PaymentRequestUpdateEvent.returnValue

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8043

___

### srcElement

• `Readonly` **srcElement**: ``null`` \| `EventTarget`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/srcElement)

#### Inherited from

PaymentRequestUpdateEvent.srcElement

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8049

___

### target

• `Readonly` **target**: ``null`` \| `EventTarget`

Returns the object to which event is dispatched (its target).

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/target)

#### Inherited from

PaymentRequestUpdateEvent.target

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8055

___

### timeStamp

• `Readonly` **timeStamp**: `number`

Returns the event's timestamp as the number of milliseconds measured relative to the time origin.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/timeStamp)

#### Inherited from

PaymentRequestUpdateEvent.timeStamp

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8061

___

### type

• `Readonly` **type**: `string`

Returns the type of event, e.g. "click", "hashchange", or "submit".

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Event/type)

#### Inherited from

PaymentRequestUpdateEvent.type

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

PaymentRequestUpdateEvent.composedPath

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

PaymentRequestUpdateEvent.initEvent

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

PaymentRequestUpdateEvent.preventDefault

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

PaymentRequestUpdateEvent.stopImmediatePropagation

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

PaymentRequestUpdateEvent.stopPropagation

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:8097

___

### updateWith

▸ **updateWith**(`detailsPromise`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PaymentRequestUpdateEvent/updateWith)

#### Parameters

| Name | Type |
| :------ | :------ |
| `detailsPromise` | [`PaymentDetailsUpdate`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentDetailsUpdate) \| [`PromiseLike`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PromiseLike)\<[`PaymentDetailsUpdate`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PaymentDetailsUpdate)\> |

#### Returns

`void`

#### Inherited from

PaymentRequestUpdateEvent.updateWith

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16906
