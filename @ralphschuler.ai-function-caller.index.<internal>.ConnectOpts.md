# Interface: ConnectOpts

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).ConnectOpts

## Hierarchy

- **`ConnectOpts`**

  ↳ [`TcpSocketConnectOpts`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.TcpSocketConnectOpts)

  ↳ [`IpcSocketConnectOpts`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.IpcSocketConnectOpts)

## Table of contents

### Properties

- [onread](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.ConnectOpts#onread)

## Properties

### onread

• `Optional` **onread**: [`OnReadOpts`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OnReadOpts)

If specified, incoming data is stored in a single buffer and passed to the supplied callback when data arrives on the socket.
Note: this will cause the streaming functionality to not provide any data, however events like 'error', 'end', and 'close' will
still be emitted as normal and methods like pause() and resume() will also behave as expected.

#### Defined in

node_modules/@types/node/net.d.ts:51
