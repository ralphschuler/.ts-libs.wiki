# Interface: AgentOptions

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AgentOptions

Make all properties in T optional

## Hierarchy

- [`Partial`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#partial)\<[`TcpSocketConnectOpts`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts)\>

  ↳ **`AgentOptions`**

## Table of contents

### Properties

- [autoSelectFamily](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#autoselectfamily)
- [autoSelectFamilyAttemptTimeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#autoselectfamilyattempttimeout)
- [family](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#family)
- [hints](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#hints)
- [host](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#host)
- [keepAlive](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#keepalive)
- [keepAliveInitialDelay](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#keepaliveinitialdelay)
- [keepAliveMsecs](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#keepalivemsecs)
- [localAddress](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#localaddress)
- [localPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#localport)
- [lookup](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#lookup)
- [maxFreeSockets](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#maxfreesockets)
- [maxSockets](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#maxsockets)
- [maxTotalSockets](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#maxtotalsockets)
- [noDelay](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#nodelay)
- [onread](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#onread)
- [port](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#port)
- [scheduling](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#scheduling)
- [timeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AgentOptions#timeout)

## Properties

### autoSelectFamily

• `Optional` **autoSelectFamily**: `boolean`

**`Since`**

v18.13.0

#### Inherited from

Partial.autoSelectFamily

#### Defined in

node_modules/@types/node/net.d.ts:67

___

### autoSelectFamilyAttemptTimeout

• `Optional` **autoSelectFamilyAttemptTimeout**: `number`

**`Since`**

v18.13.0

#### Inherited from

Partial.autoSelectFamilyAttemptTimeout

#### Defined in

node_modules/@types/node/net.d.ts:71

___

### family

• `Optional` **family**: `number`

#### Inherited from

Partial.family

#### Defined in

node_modules/@types/node/net.d.ts:59

___

### hints

• `Optional` **hints**: `number`

#### Inherited from

Partial.hints

#### Defined in

node_modules/@types/node/net.d.ts:58

___

### host

• `Optional` **host**: `string`

#### Inherited from

Partial.host

#### Defined in

node_modules/@types/node/net.d.ts:55

___

### keepAlive

• `Optional` **keepAlive**: `boolean`

Keep sockets around in a pool to be used by other requests in the future. Default = false

#### Overrides

Partial.keepAlive

#### Defined in

node_modules/@types/node/http.d.ts:1359

___

### keepAliveInitialDelay

• `Optional` **keepAliveInitialDelay**: `number`

#### Inherited from

Partial.keepAliveInitialDelay

#### Defined in

node_modules/@types/node/net.d.ts:63

___

### keepAliveMsecs

• `Optional` **keepAliveMsecs**: `number`

When using HTTP KeepAlive, how often to send TCP KeepAlive packets over sockets being kept alive. Default = 1000.
Only relevant if keepAlive is set to true.

#### Defined in

node_modules/@types/node/http.d.ts:1364

___

### localAddress

• `Optional` **localAddress**: `string`

#### Inherited from

Partial.localAddress

#### Defined in

node_modules/@types/node/net.d.ts:56

___

### localPort

• `Optional` **localPort**: `number`

#### Inherited from

Partial.localPort

#### Defined in

node_modules/@types/node/net.d.ts:57

___

### lookup

• `Optional` **lookup**: [`LookupFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#lookupfunction)

#### Inherited from

Partial.lookup

#### Defined in

node_modules/@types/node/net.d.ts:60

___

### maxFreeSockets

• `Optional` **maxFreeSockets**: `number`

Maximum number of sockets to leave open in a free state. Only relevant if keepAlive is set to true. Default = 256.

#### Defined in

node_modules/@types/node/http.d.ts:1376

___

### maxSockets

• `Optional` **maxSockets**: `number`

Maximum number of sockets to allow per host. Default for Node 0.10 is 5, default for Node 0.12 is Infinity

#### Defined in

node_modules/@types/node/http.d.ts:1368

___

### maxTotalSockets

• `Optional` **maxTotalSockets**: `number`

Maximum number of sockets allowed for all hosts in total. Each request will use a new socket until the maximum is reached. Default: Infinity.

#### Defined in

node_modules/@types/node/http.d.ts:1372

___

### noDelay

• `Optional` **noDelay**: `boolean`

#### Inherited from

Partial.noDelay

#### Defined in

node_modules/@types/node/net.d.ts:61

___

### onread

• `Optional` **onread**: [`OnReadOpts`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OnReadOpts)

If specified, incoming data is stored in a single buffer and passed to the supplied callback when data arrives on the socket.
Note: this will cause the streaming functionality to not provide any data, however events like 'error', 'end', and 'close' will
still be emitted as normal and methods like pause() and resume() will also behave as expected.

#### Inherited from

Partial.onread

#### Defined in

node_modules/@types/node/net.d.ts:51

___

### port

• `Optional` **port**: `number`

#### Inherited from

Partial.port

#### Defined in

node_modules/@types/node/net.d.ts:54

___

### scheduling

• `Optional` **scheduling**: ``"fifo"`` \| ``"lifo"``

Scheduling strategy to apply when picking the next free socket to use.

**`Default`**

`lifo`

#### Defined in

node_modules/@types/node/http.d.ts:1385

___

### timeout

• `Optional` **timeout**: `number`

Socket timeout in milliseconds. This will set the timeout after the socket is connected.

#### Defined in

node_modules/@types/node/http.d.ts:1380
