# Interface: AddEventListenerOptions

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).AddEventListenerOptions

## Hierarchy

- [`EventListenerOptions`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventListenerOptions)

  ↳ **`AddEventListenerOptions`**

## Table of contents

### Properties

- [capture](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AddEventListenerOptions#capture)
- [once](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AddEventListenerOptions#once)
- [passive](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.AddEventListenerOptions#passive)

## Properties

### capture

• `Optional` **capture**: `boolean`

Not directly used by Node.js. Added for API completeness. Default: `false`.

#### Inherited from

[EventListenerOptions](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventListenerOptions).[capture](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.EventListenerOptions#capture)

#### Defined in

node_modules/@types/node/dom-events.d.ts:84

___

### once

• `Optional` **once**: `boolean`

When `true`, the listener is automatically removed when it is first invoked. Default: `false`.

#### Defined in

node_modules/@types/node/dom-events.d.ts:89

___

### passive

• `Optional` **passive**: `boolean`

When `true`, serves as a hint that the listener will not call the `Event` object's `preventDefault()` method. Default: false.

#### Defined in

node_modules/@types/node/dom-events.d.ts:91
