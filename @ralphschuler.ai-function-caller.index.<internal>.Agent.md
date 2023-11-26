# Class: Agent

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).Agent

An `Agent` is responsible for managing connection persistence
and reuse for HTTP clients. It maintains a queue of pending requests
for a given host and port, reusing a single socket connection for each
until the queue is empty, at which time the socket is either destroyed
or put into a pool where it is kept to be used again for requests to the
same host and port. Whether it is destroyed or pooled depends on the`keepAlive` `option`.

Pooled connections have TCP Keep-Alive enabled for them, but servers may
still close idle connections, in which case they will be removed from the
pool and a new connection will be made when a new HTTP request is made for
that host and port. Servers may also refuse to allow multiple requests
over the same connection, in which case the connection will have to be
remade for every request and cannot be pooled. The `Agent` will still make
the requests to that server, but each one will occur over a new connection.

When a connection is closed by the client or the server, it is removed
from the pool. Any unused sockets in the pool will be unrefed so as not
to keep the Node.js process running when there are no outstanding requests.
(see `socket.unref()`).

It is good practice, to `destroy()` an `Agent` instance when it is no
longer in use, because unused sockets consume OS resources.

Sockets are removed from an agent when the socket emits either
a `'close'` event or an `'agentRemove'` event. When intending to keep one
HTTP request open for a long time without keeping it in the agent, something
like the following may be done:

```js
http.get(options, (res) => {
  // Do stuff
}).on('socket', (socket) => {
  socket.emit('agentRemove');
});
```

An agent may also be used for an individual request. By providing`{agent: false}` as an option to the `http.get()` or `http.request()`functions, a one-time use `Agent` with default options
will be used
for the client connection.

`agent:false`:

```js
http.get({
  hostname: 'localhost',
  port: 80,
  path: '/',
  agent: false,  // Create a new agent just for this one request
}, (res) => {
  // Do stuff with response
});
```

**`Since`**

v0.3.4

## Hierarchy

- [`EventEmitter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter)

  ↳ **`Agent`**

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#constructor)

### Properties

- [freeSockets](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#freesockets)
- [maxFreeSockets](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#maxfreesockets)
- [maxSockets](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#maxsockets)
- [maxTotalSockets](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#maxtotalsockets)
- [requests](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#requests)
- [sockets](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#sockets)
- [captureRejectionSymbol](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#capturerejectionsymbol)
- [captureRejections](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#capturerejections)
- [defaultMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#defaultmaxlisteners)
- [errorMonitor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#errormonitor)

### Methods

- [[captureRejectionSymbol]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#%5Bcapturerejectionsymbol%5D)
- [addListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#addlistener)
- [destroy](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#destroy)
- [emit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#emit)
- [eventNames](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#eventnames)
- [getMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#getmaxlisteners)
- [listenerCount](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#listenercount)
- [listeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#listeners)
- [off](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#off)
- [on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#on)
- [once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#once)
- [prependListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#prependlistener)
- [prependOnceListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#prependoncelistener)
- [rawListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#rawlisteners)
- [removeAllListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#removealllisteners)
- [removeListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#removelistener)
- [setMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#setmaxlisteners)
- [addAbortListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#addabortlistener)
- [getEventListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#geteventlisteners)
- [getMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#getmaxlisteners-1)
- [listenerCount](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#listenercount-1)
- [on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#on-1)
- [once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#once-1)
- [setMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#setmaxlisteners-1)

## Constructors

### constructor

• **new Agent**(`opts?`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `opts?` | [`AgentOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions) |

#### Returns

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

#### Overrides

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[constructor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#constructor)

#### Defined in

node_modules/@types/node/http.d.ts:1483

## Properties

### freeSockets

• `Readonly` **freeSockets**: [`ReadOnlyDict`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadOnlyDict)\<[`Socket`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Socket)[]\>

An object which contains arrays of sockets currently awaiting use by
the agent when `keepAlive` is enabled. Do not modify.

Sockets in the `freeSockets` list will be automatically destroyed and
removed from the array on `'timeout'`.

**`Since`**

v0.11.4

#### Defined in

node_modules/@types/node/http.d.ts:1470

___

### maxFreeSockets

• **maxFreeSockets**: `number`

By default set to 256. For agents with `keepAlive` enabled, this
sets the maximum number of sockets that will be left open in the free
state.

**`Since`**

v0.11.7

#### Defined in

node_modules/@types/node/http.d.ts:1449

___

### maxSockets

• **maxSockets**: `number`

By default set to `Infinity`. Determines how many concurrent sockets the agent
can have open per origin. Origin is the returned value of `agent.getName()`.

**`Since`**

v0.3.6

#### Defined in

node_modules/@types/node/http.d.ts:1455

___

### maxTotalSockets

• **maxTotalSockets**: `number`

By default set to `Infinity`. Determines how many concurrent sockets the agent
can have open. Unlike `maxSockets`, this parameter applies across all origins.

**`Since`**

v14.5.0, v12.19.0

#### Defined in

node_modules/@types/node/http.d.ts:1461

___

### requests

• `Readonly` **requests**: [`ReadOnlyDict`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadOnlyDict)\<[`IncomingMessage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IncomingMessage)[]\>

An object which contains queues of requests that have not yet been assigned to
sockets. Do not modify.

**`Since`**

v0.5.9

#### Defined in

node_modules/@types/node/http.d.ts:1482

___

### sockets

• `Readonly` **sockets**: [`ReadOnlyDict`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ReadOnlyDict)\<[`Socket`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Socket)[]\>

An object which contains arrays of sockets currently in use by the
agent. Do not modify.

**`Since`**

v0.3.6

#### Defined in

node_modules/@types/node/http.d.ts:1476

___

### captureRejectionSymbol

▪ `Static` `Readonly` **captureRejectionSymbol**: typeof [`captureRejectionSymbol`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable#capturerejectionsymbol)

Value: `Symbol.for('nodejs.rejection')`

See how to write a custom `rejection handler`.

**`Since`**

v13.4.0, v12.16.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[captureRejectionSymbol](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#capturerejectionsymbol)

#### Defined in

node_modules/@types/node/events.d.ts:402

___

### captureRejections

▪ `Static` **captureRejections**: `boolean`

Value: [boolean](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Boolean_type)

Change the default `captureRejections` option on all new `EventEmitter` objects.

**`Since`**

v13.4.0, v12.16.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[captureRejections](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#capturerejections)

#### Defined in

node_modules/@types/node/events.d.ts:409

___

### defaultMaxListeners

▪ `Static` **defaultMaxListeners**: `number`

By default, a maximum of `10` listeners can be registered for any single
event. This limit can be changed for individual `EventEmitter` instances
using the `emitter.setMaxListeners(n)` method. To change the default
for _all_`EventEmitter` instances, the `events.defaultMaxListeners`property can be used. If this value is not a positive number, a `RangeError`is thrown.

Take caution when setting the `events.defaultMaxListeners` because the
change affects _all_`EventEmitter` instances, including those created before
the change is made. However, calling `emitter.setMaxListeners(n)` still has
precedence over `events.defaultMaxListeners`.

This is not a hard limit. The `EventEmitter` instance will allow
more listeners to be added but will output a trace warning to stderr indicating
that a "possible EventEmitter memory leak" has been detected. For any single`EventEmitter`, the `emitter.getMaxListeners()` and `emitter.setMaxListeners()`methods can be used to
temporarily avoid this warning:

```js
import { EventEmitter } from 'node:events';
const emitter = new EventEmitter();
emitter.setMaxListeners(emitter.getMaxListeners() + 1);
emitter.once('event', () => {
  // do stuff
  emitter.setMaxListeners(Math.max(emitter.getMaxListeners() - 1, 0));
});
```

The `--trace-warnings` command-line flag can be used to display the
stack trace for such warnings.

The emitted warning can be inspected with `process.on('warning')` and will
have the additional `emitter`, `type`, and `count` properties, referring to
the event emitter instance, the event's name and the number of attached
listeners, respectively.
Its `name` property is set to `'MaxListenersExceededWarning'`.

**`Since`**

v0.11.2

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[defaultMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#defaultmaxlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:446

___

### errorMonitor

▪ `Static` `Readonly` **errorMonitor**: typeof [`errorMonitor`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Readable#errormonitor)

This symbol shall be used to install a listener for only monitoring `'error'`events. Listeners installed using this symbol are called before the regular`'error'` listeners are called.

Installing a listener using this symbol does not change the behavior once an`'error'` event is emitted. Therefore, the process will still crash if no
regular `'error'` listener is installed.

**`Since`**

v13.6.0, v12.17.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[errorMonitor](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#errormonitor)

#### Defined in

node_modules/@types/node/events.d.ts:395

## Methods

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

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[[captureRejectionSymbol]](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#%5Bcapturerejectionsymbol%5D)

#### Defined in

node_modules/@types/node/events.d.ts:112

___

### addListener

▸ **addListener**(`eventName`, `listener`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

Alias for `emitter.on(eventName, listener)`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

**`Since`**

v0.1.26

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[addListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#addlistener)

#### Defined in

node_modules/@types/node/events.d.ts:545

___

### destroy

▸ **destroy**(): `void`

Destroy any sockets that are currently in use by the agent.

It is usually not necessary to do this. However, if using an
agent with `keepAlive` enabled, then it is best to explicitly shut down
the agent when it is no longer needed. Otherwise,
sockets might stay open for quite a long time before the server
terminates them.

#### Returns

`void`

**`Since`**

v0.11.4

#### Defined in

node_modules/@types/node/http.d.ts:1494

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

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[emit](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#emit)

#### Defined in

node_modules/@types/node/events.d.ts:807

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

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[eventNames](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#eventnames)

#### Defined in

node_modules/@types/node/events.d.ts:870

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent#defaultmaxlisteners).

#### Returns

`number`

**`Since`**

v1.0.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[getMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#getmaxlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:722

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

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[listenerCount](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#listenercount)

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

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[listeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#listeners)

#### Defined in

node_modules/@types/node/events.d.ts:735

___

### off

▸ **off**(`eventName`, `listener`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

Alias for `emitter.removeListener()`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

**`Since`**

v10.0.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[off](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#off)

#### Defined in

node_modules/@types/node/events.d.ts:695

___

### on

▸ **on**(`eventName`, `listener`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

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

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

**`Since`**

v0.1.101

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#on)

#### Defined in

node_modules/@types/node/events.d.ts:577

___

### once

▸ **once**(`eventName`, `listener`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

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

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

**`Since`**

v0.3.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#once)

#### Defined in

node_modules/@types/node/events.d.ts:607

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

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

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

**`Since`**

v6.0.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[prependListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#prependlistener)

#### Defined in

node_modules/@types/node/events.d.ts:834

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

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

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

**`Since`**

v6.0.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[prependOnceListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#prependoncelistener)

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

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[rawListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#rawlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:766

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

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

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

**`Since`**

v0.1.26

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[removeAllListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#removealllisteners)

#### Defined in

node_modules/@types/node/events.d.ts:706

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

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

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

**`Since`**

v0.1.26

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[removeListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#removelistener)

#### Defined in

node_modules/@types/node/events.d.ts:690

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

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

[`Agent`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.Agent)

**`Since`**

v0.3.5

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[setMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#setmaxlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:716

___

### addAbortListener

▸ **addAbortListener**(`signal`, `resource`): `Disposable`

Listens once to the `abort` event on the provided `signal`.

Listening to the `abort` event on abort signals is unsafe and may
lead to resource leaks since another third party with the signal can
call `e.stopImmediatePropagation()`. Unfortunately Node.js cannot change
this since it would violate the web standard. Additionally, the original
API makes it easy to forget to remove listeners.

This API allows safely using `AbortSignal`s in Node.js APIs by solving these
two issues by listening to the event such that `stopImmediatePropagation` does
not prevent the listener from running.

Returns a disposable so that it may be unsubscribed from more easily.

```js
import { addAbortListener } from 'node:events';

function example(signal) {
  let disposable;
  try {
    signal.addEventListener('abort', (e) => e.stopImmediatePropagation());
    disposable = addAbortListener(signal, (e) => {
      // Do something when signal is aborted.
    });
  } finally {
    disposable?.[Symbol.dispose]();
  }
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `signal` | [`AbortSignal`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#abortsignal) |
| `resource` | (`event`: [`Event`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#event)) => `void` |

#### Returns

`Disposable`

Disposable that removes the `abort` listener.

**`Since`**

v20.5.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[addAbortListener](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#addabortlistener)

#### Defined in

node_modules/@types/node/events.d.ts:387

___

### getEventListeners

▸ **getEventListeners**(`emitter`, `name`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`.

For `EventEmitter`s this behaves exactly the same as calling `.listeners` on
the emitter.

For `EventTarget`s this is the only way to get the event listeners for the
event target. This is useful for debugging and diagnostic purposes.

```js
import { getEventListeners, EventEmitter } from 'node:events';

{
  const ee = new EventEmitter();
  const listener = () => console.log('Events are fun');
  ee.on('foo', listener);
  console.log(getEventListeners(ee, 'foo')); // [ [Function: listener] ]
}
{
  const et = new EventTarget();
  const listener = () => console.log('Events are fun');
  et.addEventListener('foo', listener);
  console.log(getEventListeners(et, 'foo')); // [ [Function: listener] ]
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | [`EventEmitter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter) \| [`_DOMEventTarget`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E._DOMEventTarget) |
| `name` | `string` \| `symbol` |

#### Returns

`Function`[]

**`Since`**

v15.2.0, v14.17.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[getEventListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#geteventlisteners)

#### Defined in

node_modules/@types/node/events.d.ts:308

___

### getMaxListeners

▸ **getMaxListeners**(`emitter`): `number`

Returns the currently set max amount of listeners.

For `EventEmitter`s this behaves exactly the same as calling `.getMaxListeners` on
the emitter.

For `EventTarget`s this is the only way to get the max event listeners for the
event target. If the number of event handlers on a single EventTarget exceeds
the max set, the EventTarget will print a warning.

```js
import { getMaxListeners, setMaxListeners, EventEmitter } from 'node:events';

{
  const ee = new EventEmitter();
  console.log(getMaxListeners(ee)); // 10
  setMaxListeners(11, ee);
  console.log(getMaxListeners(ee)); // 11
}
{
  const et = new EventTarget();
  console.log(getMaxListeners(et)); // 10
  setMaxListeners(11, et);
  console.log(getMaxListeners(et)); // 11
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | [`EventEmitter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter) \| [`_DOMEventTarget`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E._DOMEventTarget) |

#### Returns

`number`

**`Since`**

v19.9.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[getMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#getmaxlisteners-1)

#### Defined in

node_modules/@types/node/events.d.ts:337

___

### listenerCount

▸ **listenerCount**(`emitter`, `eventName`): `number`

A class method that returns the number of listeners for the given `eventName`registered on the given `emitter`.

```js
import { EventEmitter, listenerCount } from 'node:events';

const myEmitter = new EventEmitter();
myEmitter.on('event', () => {});
myEmitter.on('event', () => {});
console.log(listenerCount(myEmitter, 'event'));
// Prints: 2
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | [`EventEmitter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter) | The emitter to query |
| `eventName` | `string` \| `symbol` | The event name |

#### Returns

`number`

**`Since`**

v0.9.12

**`Deprecated`**

Since v3.2.0 - Use `listenerCount` instead.

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[listenerCount](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#listenercount-1)

#### Defined in

node_modules/@types/node/events.d.ts:280

___

### on

▸ **on**(`emitter`, `eventName`, `options?`): [`AsyncIterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator)\<`any`\>

```js
import { on, EventEmitter } from 'node:events';
import process from 'node:process';

const ee = new EventEmitter();

// Emit later on
process.nextTick(() => {
  ee.emit('foo', 'bar');
  ee.emit('foo', 42);
});

for await (const event of on(ee, 'foo')) {
  // The execution of this inner block is synchronous and it
  // processes one event at a time (even with await). Do not use
  // if concurrent execution is required.
  console.log(event); // prints ['bar'] [42]
}
// Unreachable here
```

Returns an `AsyncIterator` that iterates `eventName` events. It will throw
if the `EventEmitter` emits `'error'`. It removes all listeners when
exiting the loop. The `value` returned by each iteration is an array
composed of the emitted event arguments.

An `AbortSignal` can be used to cancel waiting on events:

```js
import { on, EventEmitter } from 'node:events';
import process from 'node:process';

const ac = new AbortController();

(async () => {
  const ee = new EventEmitter();

  // Emit later on
  process.nextTick(() => {
    ee.emit('foo', 'bar');
    ee.emit('foo', 42);
  });

  for await (const event of on(ee, 'foo', { signal: ac.signal })) {
    // The execution of this inner block is synchronous and it
    // processes one event at a time (even with await). Do not use
    // if concurrent execution is required.
    console.log(event); // prints ['bar'] [42]
  }
  // Unreachable here
})();

process.nextTick(() => ac.abort());
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | [`EventEmitter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter) | - |
| `eventName` | `string` | The name of the event being listened for |
| `options?` | [`StaticEventEmitterOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StaticEventEmitterOptions) | - |

#### Returns

[`AsyncIterableIterator`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AsyncIterableIterator)\<`any`\>

that iterates `eventName` events emitted by the `emitter`

**`Since`**

v13.6.0, v12.16.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[on](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#on-1)

#### Defined in

node_modules/@types/node/events.d.ts:258

___

### once

▸ **once**(`emitter`, `eventName`, `options?`): `Promise`\<`any`[]\>

Creates a `Promise` that is fulfilled when the `EventEmitter` emits the given
event or that is rejected if the `EventEmitter` emits `'error'` while waiting.
The `Promise` will resolve with an array of all the arguments emitted to the
given event.

This method is intentionally generic and works with the web platform [EventTarget](https://dom.spec.whatwg.org/#interface-eventtarget) interface, which has no special`'error'` event
semantics and does not listen to the `'error'` event.

```js
import { once, EventEmitter } from 'node:events';
import process from 'node:process';

const ee = new EventEmitter();

process.nextTick(() => {
  ee.emit('myevent', 42);
});

const [value] = await once(ee, 'myevent');
console.log(value);

const err = new Error('kaboom');
process.nextTick(() => {
  ee.emit('error', err);
});

try {
  await once(ee, 'myevent');
} catch (err) {
  console.error('error happened', err);
}
```

The special handling of the `'error'` event is only used when `events.once()`is used to wait for another event. If `events.once()` is used to wait for the
'`error'` event itself, then it is treated as any other kind of event without
special handling:

```js
import { EventEmitter, once } from 'node:events';

const ee = new EventEmitter();

once(ee, 'error')
  .then(([err]) => console.log('ok', err.message))
  .catch((err) => console.error('error', err.message));

ee.emit('error', new Error('boom'));

// Prints: ok boom
```

An `AbortSignal` can be used to cancel waiting for the event:

```js
import { EventEmitter, once } from 'node:events';

const ee = new EventEmitter();
const ac = new AbortController();

async function foo(emitter, event, signal) {
  try {
    await once(emitter, event, { signal });
    console.log('event emitted!');
  } catch (error) {
    if (error.name === 'AbortError') {
      console.error('Waiting for the event was canceled!');
    } else {
      console.error('There was an error', error.message);
    }
  }
}

foo(ee, 'foo', ac.signal);
ac.abort(); // Abort waiting for the event
ee.emit('foo'); // Prints: Waiting for the event was canceled!
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | [`_NodeEventTarget`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E._NodeEventTarget) |
| `eventName` | `string` \| `symbol` |
| `options?` | [`StaticEventEmitterOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StaticEventEmitterOptions) |

#### Returns

`Promise`\<`any`[]\>

**`Since`**

v11.13.0, v10.16.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#once-1)

#### Defined in

node_modules/@types/node/events.d.ts:193

▸ **once**(`emitter`, `eventName`, `options?`): `Promise`\<`any`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | [`_DOMEventTarget`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E._DOMEventTarget) |
| `eventName` | `string` |
| `options?` | [`StaticEventEmitterOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.StaticEventEmitterOptions) |

#### Returns

`Promise`\<`any`[]\>

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#once-1)

#### Defined in

node_modules/@types/node/events.d.ts:198

___

### setMaxListeners

▸ **setMaxListeners**(`n?`, `...eventTargets`): `void`

```js
import { setMaxListeners, EventEmitter } from 'node:events';

const target = new EventTarget();
const emitter = new EventEmitter();

setMaxListeners(5, target, emitter);
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `n?` | `number` | A non-negative number. The maximum number of listeners per `EventTarget` event. |
| `...eventTargets` | ([`EventEmitter`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter) \| [`_DOMEventTarget`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E._DOMEventTarget))[] | - |

#### Returns

`void`

**`Since`**

v15.4.0

#### Inherited from

[EventEmitter](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter).[setMaxListeners](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventEmitter#setmaxlisteners-1)

#### Defined in

node_modules/@types/node/events.d.ts:352
