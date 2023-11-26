# Interface: IpcSocketConnectOpts

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).IpcSocketConnectOpts

## Hierarchy

- [`ConnectOpts`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ConnectOpts)

  ↳ **`IpcSocketConnectOpts`**

## Table of contents

### Properties

- [onread](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.IpcSocketConnectOpts#onread)
- [path](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.IpcSocketConnectOpts#path)

## Properties

### onread

• `Optional` **onread**: [`OnReadOpts`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.OnReadOpts)

If specified, incoming data is stored in a single buffer and passed to the supplied callback when data arrives on the socket.
Note: this will cause the streaming functionality to not provide any data, however events like 'error', 'end', and 'close' will
still be emitted as normal and methods like pause() and resume() will also behave as expected.

#### Inherited from

[ConnectOpts](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ConnectOpts).[onread](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.ConnectOpts#onread)

#### Defined in

node_modules/@types/node/net.d.ts:51

___

### path

• **path**: `string`

#### Defined in

node_modules/@types/node/net.d.ts:74
