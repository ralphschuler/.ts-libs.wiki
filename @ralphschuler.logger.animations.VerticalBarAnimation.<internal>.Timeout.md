# Class: Timeout

[animations/VerticalBarAnimation](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation).[\<internal\>](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E).Timeout

This object is created internally and is returned from `setTimeout()` and `setInterval()`. It can be passed to either `clearTimeout()` or `clearInterval()` in order to cancel the
scheduled actions.

By default, when a timer is scheduled using either `setTimeout()` or `setInterval()`, the Node.js event loop will continue running as long as the
timer is active. Each of the `Timeout` objects returned by these functions
export both `timeout.ref()` and `timeout.unref()` functions that can be used to
control this default behavior.

## Implements

- [`Timer`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer)

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout#constructor)

### Methods

- [[dispose]](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout#%5Bdispose%5D)
- [[toPrimitive]](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout#%5Btoprimitive%5D)
- [hasRef](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout#hasref)
- [ref](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout#ref)
- [refresh](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout#refresh)
- [unref](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout#unref)

## Constructors

### constructor

• **new Timeout**(): [`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout)

#### Returns

[`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout)

## Methods

### [dispose]

▸ **[dispose]**(): `void`

Cancels the timeout.

#### Returns

`void`

**`Since`**

v20.5.0

#### Defined in

node_modules/@types/node/timers.d.ts:130

___

### [toPrimitive]

▸ **[toPrimitive]**(): `number`

#### Returns

`number`

#### Implementation of

[Timer](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer).[[toPrimitive]](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer#%5Btoprimitive%5D)

#### Defined in

node_modules/@types/node/timers.d.ts:125

___

### hasRef

▸ **hasRef**(): `boolean`

If true, the `Timeout` object will keep the Node.js event loop active.

#### Returns

`boolean`

**`Since`**

v11.0.0

#### Implementation of

[Timer](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer).[hasRef](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer#hasref)

#### Defined in

node_modules/@types/node/timers.d.ts:112

___

### ref

▸ **ref**(): [`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout)

When called, requests that the Node.js event loop _not_ exit so long as the`Timeout` is active. Calling `timeout.ref()` multiple times will have no effect.

By default, all `Timeout` objects are "ref'ed", making it normally unnecessary
to call `timeout.ref()` unless `timeout.unref()` had been called previously.

#### Returns

[`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout)

a reference to `timeout`

**`Since`**

v0.9.1

#### Implementation of

[Timer](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer).[ref](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer#ref)

#### Defined in

node_modules/@types/node/timers.d.ts:99

___

### refresh

▸ **refresh**(): [`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout)

Sets the timer's start time to the current time, and reschedules the timer to
call its callback at the previously specified duration adjusted to the current
time. This is useful for refreshing a timer without allocating a new
JavaScript object.

Using this on a timer that has already called its callback will reactivate the
timer.

#### Returns

[`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout)

a reference to `timeout`

**`Since`**

v10.2.0

#### Implementation of

[Timer](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer).[refresh](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer#refresh)

#### Defined in

node_modules/@types/node/timers.d.ts:124

___

### unref

▸ **unref**(): [`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout)

When called, the active `Timeout` object will not require the Node.js event loop
to remain active. If there is no other activity keeping the event loop running,
the process may exit before the `Timeout` object's callback is invoked. Calling`timeout.unref()` multiple times will have no effect.

#### Returns

[`Timeout`](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timeout)

a reference to `timeout`

**`Since`**

v0.9.1

#### Implementation of

[Timer](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer).[unref](../wiki/@ralphschuler.logger.animations.VerticalBarAnimation.%3Cinternal%3E.Timer#unref)

#### Defined in

node_modules/@types/node/timers.d.ts:107
