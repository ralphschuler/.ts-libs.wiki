# Interface: ReadWriteStream

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ReadWriteStream

## Hierarchy

- [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream)

- [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream)

  ↳ **`ReadWriteStream`**

## Table of contents

### Properties

- [readable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#readable)
- [writable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#writable)

### Methods

- [[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#%5Basynciterator%5D)
- [[captureRejectionSymbol]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#%5Bcapturerejectionsymbol%5D)
- [addListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#addlistener)
- [emit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#emit)
- [end](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#end)
- [eventNames](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#eventnames)
- [getMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#getmaxlisteners)
- [isPaused](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#ispaused)
- [listenerCount](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#listenercount)
- [listeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#listeners)
- [off](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#off)
- [on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#on)
- [once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#once)
- [pause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#pause)
- [pipe](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#pipe)
- [prependListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#prependlistener)
- [prependOnceListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#prependoncelistener)
- [rawListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#rawlisteners)
- [read](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#read)
- [removeAllListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#removealllisteners)
- [removeListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#removelistener)
- [resume](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#resume)
- [setEncoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#setencoding)
- [setMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#setmaxlisteners)
- [unpipe](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#unpipe)
- [unshift](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#unshift)
- [wrap](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#wrap)
- [write](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream#write)

## Properties

### readable

• **readable**: `boolean`

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[readable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#readable)

#### Defined in

node_modules/@types/node/globals.d.ts:230

___

### writable

• **writable**: `boolean`

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[writable](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#writable)

#### Defined in

node_modules/@types/node/globals.d.ts:244

## Methods

### [asyncIterator]

▸ **[asyncIterator]**(): [`AsyncIterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\>

#### Returns

[`AsyncIterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator)\<`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)\>

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[[asyncIterator]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#%5Basynciterator%5D-3)

#### Defined in

node_modules/@types/node/globals.d.ts:240

___

### [captureRejectionSymbol]

▸ **[captureRejectionSymbol]**(`error`, `event`, `...args`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `error` | [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error) |
| `event` | `string` |
| `...args` | `any`[] |

#### Returns

`void`

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[[captureRejectionSymbol]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#%5Bcapturerejectionsymbol%5D)

#### Defined in

node_modules/@types/node/events.d.ts:540

___

### addListener

▸ **addListener**(`eventName`, `listener`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

Alias for `emitter.on(eventName, listener)`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

**`Since`**

v0.1.26

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[addListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#addlistener)

#### Defined in

node_modules/@types/node/events.d.ts:545

___

### emit

▸ **emit**(`eventName`, `...args`): `boolean`

Synchronously calls each of the listeners registered for the event named`eventName`, in the order they were registered, passing the supplied arguments
to each.

Returns `true` if the event had listeners, `false` otherwise.

```js
import { EventEmitter } from 'node:events';
const myEmitter = new EventEmitter();

// First listener
myEmitter.on('event', function firstListener() {
  console.log('Helloooo! first listener');
});
// Second listener
myEmitter.on('event', function secondListener(arg1, arg2) {
  console.log(`event with parameters ${arg1}, ${arg2} in second listener`);
});
// Third listener
myEmitter.on('event', function thirdListener(...args) {
  const parameters = args.join(', ');
  console.log(`event with parameters ${parameters} in third listener`);
});

console.log(myEmitter.listeners('event'));

myEmitter.emit('event', 1, 2, 3, 4, 5);

// Prints:
// [
//   [Function: firstListener],
//   [Function: secondListener],
//   [Function: thirdListener]
// ]
// Helloooo! first listener
// event with parameters 1, 2 in second listener
// event with parameters 1, 2, 3, 4, 5 in third listener
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `...args` | `any`[] |

#### Returns

`boolean`

**`Since`**

v0.1.26

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[emit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#emit)

#### Defined in

node_modules/@types/node/events.d.ts:807

___

### end

▸ **end**(`cb?`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb?` | () => `void` |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[end](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#end)

#### Defined in

node_modules/@types/node/globals.d.ts:247

▸ **end**(`data`, `cb?`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` \| `Uint8Array` |
| `cb?` | () => `void` |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[end](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#end)

#### Defined in

node_modules/@types/node/globals.d.ts:248

▸ **end**(`str`, `encoding?`, `cb?`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |
| `encoding?` | [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding) |
| `cb?` | () => `void` |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[end](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#end)

#### Defined in

node_modules/@types/node/globals.d.ts:249

___

### eventNames

▸ **eventNames**(): (`string` \| `symbol`)[]

Returns an array listing the events for which the emitter has registered
listeners. The values in the array are strings or `Symbol`s.

```js
import { EventEmitter } from 'node:events';

const myEE = new EventEmitter();
myEE.on('foo', () => {});
myEE.on('bar', () => {});

const sym = Symbol('symbol');
myEE.on(sym, () => {});

console.log(myEE.eventNames());
// Prints: [ 'foo', 'bar', Symbol(symbol) ]
```

#### Returns

(`string` \| `symbol`)[]

**`Since`**

v6.0.0

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[eventNames](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#eventnames)

#### Defined in

node_modules/@types/node/events.d.ts:870

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to defaultMaxListeners.

#### Returns

`number`

**`Since`**

v1.0.0

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[getMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#getmaxlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:722

___

### isPaused

▸ **isPaused**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[isPaused](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#ispaused)

#### Defined in

node_modules/@types/node/globals.d.ts:235

___

### listenerCount

▸ **listenerCount**(`eventName`, `listener?`): `number`

Returns the number of listeners listening for the event named `eventName`.
If `listener` is provided, it will return how many times the listener is found
in the list of the listeners of the event.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event being listened for |
| `listener?` | `Function` | The event handler function |

#### Returns

`number`

**`Since`**

v3.2.0

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[listenerCount](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#listenercount)

#### Defined in

node_modules/@types/node/events.d.ts:816

___

### listeners

▸ **listeners**(`eventName`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`.

```js
server.on('connection', (stream) => {
  console.log('someone connected!');
});
console.log(util.inspect(server.listeners('connection')));
// Prints: [ [Function] ]
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

**`Since`**

v0.1.26

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[listeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#listeners)

#### Defined in

node_modules/@types/node/events.d.ts:735

___

### off

▸ **off**(`eventName`, `listener`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

Alias for `emitter.removeListener()`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

**`Since`**

v10.0.0

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[off](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#off)

#### Defined in

node_modules/@types/node/events.d.ts:695

___

### on

▸ **on**(`eventName`, `listener`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

Adds the `listener` function to the end of the listeners array for the
event named `eventName`. No checks are made to see if the `listener` has
already been added. Multiple calls passing the same combination of `eventName`and `listener` will result in the `listener` being added, and called, multiple
times.

```js
server.on('connection', (stream) => {
  console.log('someone connected!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

By default, event listeners are invoked in the order they are added. The`emitter.prependListener()` method can be used as an alternative to add the
event listener to the beginning of the listeners array.

```js
import { EventEmitter } from 'node:events';
const myEE = new EventEmitter();
myEE.on('foo', () => console.log('a'));
myEE.prependListener('foo', () => console.log('b'));
myEE.emit('foo');
// Prints:
//   b
//   a
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

**`Since`**

v0.1.101

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#on)

#### Defined in

node_modules/@types/node/events.d.ts:577

___

### once

▸ **once**(`eventName`, `listener`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

Adds a **one-time**`listener` function for the event named `eventName`. The
next time `eventName` is triggered, this listener is removed and then invoked.

```js
server.once('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

By default, event listeners are invoked in the order they are added. The`emitter.prependOnceListener()` method can be used as an alternative to add the
event listener to the beginning of the listeners array.

```js
import { EventEmitter } from 'node:events';
const myEE = new EventEmitter();
myEE.once('foo', () => console.log('a'));
myEE.prependOnceListener('foo', () => console.log('b'));
myEE.emit('foo');
// Prints:
//   b
//   a
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

**`Since`**

v0.3.0

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#once)

#### Defined in

node_modules/@types/node/events.d.ts:607

___

### pause

▸ **pause**(): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[pause](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#pause)

#### Defined in

node_modules/@types/node/globals.d.ts:233

___

### pipe

▸ **pipe**\<`T`\>(`destination`, `options?`): `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `destination` | `T` |
| `options?` | `Object` |
| `options.end?` | `boolean` |

#### Returns

`T`

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[pipe](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#pipe)

#### Defined in

node_modules/@types/node/globals.d.ts:236

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

Adds the `listener` function to the _beginning_ of the listeners array for the
event named `eventName`. No checks are made to see if the `listener` has
already been added. Multiple calls passing the same combination of `eventName`and `listener` will result in the `listener` being added, and called, multiple
times.

```js
server.prependListener('connection', (stream) => {
  console.log('someone connected!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

**`Since`**

v6.0.0

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[prependListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#prependlistener)

#### Defined in

node_modules/@types/node/events.d.ts:834

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

Adds a **one-time**`listener` function for the event named `eventName` to the _beginning_ of the listeners array. The next time `eventName` is triggered, this
listener is removed, and then invoked.

```js
server.prependOnceListener('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

**`Since`**

v6.0.0

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[prependOnceListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#prependoncelistener)

#### Defined in

node_modules/@types/node/events.d.ts:850

___

### rawListeners

▸ **rawListeners**(`eventName`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`,
including any wrappers (such as those created by `.once()`).

```js
import { EventEmitter } from 'node:events';
const emitter = new EventEmitter();
emitter.once('log', () => console.log('log once'));

// Returns a new Array with a function `onceWrapper` which has a property
// `listener` which contains the original listener bound above
const listeners = emitter.rawListeners('log');
const logFnWrapper = listeners[0];

// Logs "log once" to the console and does not unbind the `once` event
logFnWrapper.listener();

// Logs "log once" to the console and removes the listener
logFnWrapper();

emitter.on('log', () => console.log('log persistently'));
// Will return a new Array with a single function bound by `.on()` above
const newListeners = emitter.rawListeners('log');

// Logs "log persistently" twice
newListeners[0]();
emitter.emit('log');
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

**`Since`**

v9.4.0

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[rawListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#rawlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:766

___

### read

▸ **read**(`size?`): `string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)

#### Parameters

| Name | Type |
| :------ | :------ |
| `size?` | `number` |

#### Returns

`string` \| [`Buffer`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#buffer)

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[read](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#read)

#### Defined in

node_modules/@types/node/globals.d.ts:231

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

Removes all listeners, or those of the specified `eventName`.

It is bad practice to remove listeners added elsewhere in the code,
particularly when the `EventEmitter` instance was created by some other
component or module (e.g. sockets or file streams).

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | `string` \| `symbol` |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

**`Since`**

v0.1.26

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[removeAllListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#removealllisteners)

#### Defined in

node_modules/@types/node/events.d.ts:706

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

Removes the specified `listener` from the listener array for the event named`eventName`.

```js
const callback = (stream) => {
  console.log('someone connected!');
};
server.on('connection', callback);
// ...
server.removeListener('connection', callback);
```

`removeListener()` will remove, at most, one instance of a listener from the
listener array. If any single listener has been added multiple times to the
listener array for the specified `eventName`, then `removeListener()` must be
called multiple times to remove each instance.

Once an event is emitted, all listeners attached to it at the
time of emitting are called in order. This implies that any`removeListener()` or `removeAllListeners()` calls _after_ emitting and _before_ the last listener finishes execution
will not remove them from`emit()` in progress. Subsequent events behave as expected.

```js
import { EventEmitter } from 'node:events';
class MyEmitter extends EventEmitter {}
const myEmitter = new MyEmitter();

const callbackA = () => {
  console.log('A');
  myEmitter.removeListener('event', callbackB);
};

const callbackB = () => {
  console.log('B');
};

myEmitter.on('event', callbackA);

myEmitter.on('event', callbackB);

// callbackA removes listener callbackB but it will still be called.
// Internal listener array at time of emit [callbackA, callbackB]
myEmitter.emit('event');
// Prints:
//   A
//   B

// callbackB is now removed.
// Internal listener array [callbackA]
myEmitter.emit('event');
// Prints:
//   A
```

Because listeners are managed using an internal array, calling this will
change the position indices of any listener registered _after_ the listener
being removed. This will not impact the order in which listeners are called,
but it means that any copies of the listener array as returned by
the `emitter.listeners()` method will need to be recreated.

When a single function has been added as a handler multiple times for a single
event (as in the example below), `removeListener()` will remove the most
recently added instance. In the example the `once('ping')`listener is removed:

```js
import { EventEmitter } from 'node:events';
const ee = new EventEmitter();

function pong() {
  console.log('pong');
}

ee.on('ping', pong);
ee.once('ping', pong);
ee.removeListener('ping', pong);

ee.emit('ping');
ee.emit('ping');
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

**`Since`**

v0.1.26

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[removeListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#removelistener)

#### Defined in

node_modules/@types/node/events.d.ts:690

___

### resume

▸ **resume**(): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[resume](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#resume)

#### Defined in

node_modules/@types/node/globals.d.ts:234

___

### setEncoding

▸ **setEncoding**(`encoding`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Parameters

| Name | Type |
| :------ | :------ |
| `encoding` | [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding) |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[setEncoding](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#setencoding)

#### Defined in

node_modules/@types/node/globals.d.ts:232

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

By default `EventEmitter`s will print a warning if more than `10` listeners are
added for a particular event. This is a useful default that helps finding
memory leaks. The `emitter.setMaxListeners()` method allows the limit to be
modified for this specific `EventEmitter` instance. The value can be set to`Infinity` (or `0`) to indicate an unlimited number of listeners.

Returns a reference to the `EventEmitter`, so that calls can be chained.

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

**`Since`**

v0.3.5

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[setMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#setmaxlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:716

___

### unpipe

▸ **unpipe**(`destination?`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Parameters

| Name | Type |
| :------ | :------ |
| `destination?` | [`WritableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream) |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[unpipe](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#unpipe)

#### Defined in

node_modules/@types/node/globals.d.ts:237

___

### unshift

▸ **unshift**(`chunk`, `encoding?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chunk` | `string` \| `Uint8Array` |
| `encoding?` | [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding) |

#### Returns

`void`

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[unshift](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#unshift)

#### Defined in

node_modules/@types/node/globals.d.ts:238

___

### wrap

▸ **wrap**(`oldStream`): [`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Parameters

| Name | Type |
| :------ | :------ |
| `oldStream` | [`ReadableStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream) |

#### Returns

[`ReadWriteStream`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadWriteStream)

#### Inherited from

[ReadableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream).[wrap](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadableStream#wrap)

#### Defined in

node_modules/@types/node/globals.d.ts:239

___

### write

▸ **write**(`buffer`, `cb?`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `buffer` | `string` \| `Uint8Array` |
| `cb?` | (`err?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`boolean`

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[write](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#write)

#### Defined in

node_modules/@types/node/globals.d.ts:245

▸ **write**(`str`, `encoding?`, `cb?`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |
| `encoding?` | [`BufferEncoding`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#bufferencoding) |
| `cb?` | (`err?`: ``null`` \| [`Error`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#error)) => `void` |

#### Returns

`boolean`

#### Inherited from

[WritableStream](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream).[write](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.WritableStream#write)

#### Defined in

node_modules/@types/node/globals.d.ts:246
