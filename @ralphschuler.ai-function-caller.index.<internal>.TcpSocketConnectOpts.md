# Interface: TcpSocketConnectOpts

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).TcpSocketConnectOpts

## Hierarchy

- [`ConnectOpts`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ConnectOpts)

  ↳ **`TcpSocketConnectOpts`**

## Table of contents

### Properties

- [autoSelectFamily](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#autoselectfamily)
- [autoSelectFamilyAttemptTimeout](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#autoselectfamilyattempttimeout)
- [family](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#family)
- [hints](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#hints)
- [host](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#host)
- [keepAlive](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#keepalive)
- [keepAliveInitialDelay](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#keepaliveinitialdelay)
- [localAddress](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#localaddress)
- [localPort](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#localport)
- [lookup](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#lookup)
- [noDelay](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#nodelay)
- [onread](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#onread)
- [port](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts#port)

## Properties

### autoSelectFamily

• `Optional` **autoSelectFamily**: `boolean`

**`Since`**

v18.13.0

#### Defined in

node_modules/@types/node/net.d.ts:67

___

### autoSelectFamilyAttemptTimeout

• `Optional` **autoSelectFamilyAttemptTimeout**: `number`

**`Since`**

v18.13.0

#### Defined in

node_modules/@types/node/net.d.ts:71

___

### family

• `Optional` **family**: `number`

#### Defined in

node_modules/@types/node/net.d.ts:59

___

### hints

• `Optional` **hints**: `number`

#### Defined in

node_modules/@types/node/net.d.ts:58

___

### host

• `Optional` **host**: `string`

#### Defined in

node_modules/@types/node/net.d.ts:55

___

### keepAlive

• `Optional` **keepAlive**: `boolean`

#### Defined in

node_modules/@types/node/net.d.ts:62

___

### keepAliveInitialDelay

• `Optional` **keepAliveInitialDelay**: `number`

#### Defined in

node_modules/@types/node/net.d.ts:63

___

### localAddress

• `Optional` **localAddress**: `string`

#### Defined in

node_modules/@types/node/net.d.ts:56

___

### localPort

• `Optional` **localPort**: `number`

#### Defined in

node_modules/@types/node/net.d.ts:57

___

### lookup

• `Optional` **lookup**: [`LookupFunction`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#lookupfunction)

#### Defined in

node_modules/@types/node/net.d.ts:60

___

### noDelay

• `Optional` **noDelay**: `boolean`

#### Defined in

node_modules/@types/node/net.d.ts:61

___

### onread

• `Optional` **onread**: [`OnReadOpts`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OnReadOpts)

If specified, incoming data is stored in a single buffer and passed to the supplied callback when data arrives on the socket.
Note: this will cause the streaming functionality to not provide any data, however events like 'error', 'end', and 'close' will
still be emitted as normal and methods like pause() and resume() will also behave as expected.

#### Inherited from

[ConnectOpts](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ConnectOpts).[onread](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ConnectOpts#onread)

#### Defined in

node_modules/@types/node/net.d.ts:51

___

### port

• **port**: `number`

#### Defined in

node_modules/@types/node/net.d.ts:54
