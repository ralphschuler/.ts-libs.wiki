# Interface: Abortable

[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).[EventEmitter](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.EventEmitter).Abortable

## Hierarchy

- **`Abortable`**

  ↳ [`StreamOptions`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.StreamOptions)

  ↳ [`FinishedOptions`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.internal.FinishedOptions)

## Table of contents

### Properties

- [signal](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.EventEmitter.Abortable#signal)

## Properties

### signal

• `Optional` **signal**: [`AbortSignal`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#abortsignal)

When provided the corresponding `AbortController` can be used to cancel an asynchronous action.

#### Defined in

node_modules/@types/node/events.d.ts:456
