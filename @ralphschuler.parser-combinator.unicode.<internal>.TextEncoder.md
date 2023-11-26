# Class: TextEncoder

[unicode](../wiki/@ralphschuler.parser-combinator.unicode).[\<internal\>](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E).TextEncoder

An implementation of the [WHATWG Encoding Standard](https://encoding.spec.whatwg.org/) `TextEncoder` API. All
instances of `TextEncoder` only support UTF-8 encoding.

```js
const encoder = new TextEncoder();
const uint8array = encoder.encode('this is some data');
```

The `TextEncoder` class is also available on the global object.

**`Since`**

v8.3.0

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.TextEncoder#constructor)

### Properties

- [encoding](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.TextEncoder#encoding)

### Methods

- [encode](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.TextEncoder#encode)
- [encodeInto](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.TextEncoder#encodeinto)

## Constructors

### constructor

• **new TextEncoder**(): [`TextEncoder`](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.TextEncoder)

#### Returns

[`TextEncoder`](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.TextEncoder)

## Properties

### encoding

• `Readonly` **encoding**: `string`

The encoding supported by the `TextEncoder` instance. Always set to `'utf-8'`.

#### Defined in

node_modules/@types/node/util.d.ts:1252

## Methods

### encode

▸ **encode**(`input?`): `Uint8Array`

UTF-8 encodes the `input` string and returns a `Uint8Array` containing the
encoded bytes.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `input?` | `string` | The text to encode. |

#### Returns

`Uint8Array`

#### Defined in

node_modules/@types/node/util.d.ts:1258

___

### encodeInto

▸ **encodeInto**(`src`, `dest`): [`EncodeIntoResult`](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.EncodeIntoResult)

UTF-8 encodes the `src` string to the `dest` Uint8Array and returns an object
containing the read Unicode code units and written UTF-8 bytes.

```js
const encoder = new TextEncoder();
const src = 'this is some data';
const dest = new Uint8Array(10);
const { read, written } = encoder.encodeInto(src, dest);
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src` | `string` | The text to encode. |
| `dest` | `Uint8Array` | The array to hold the encode result. |

#### Returns

[`EncodeIntoResult`](../wiki/@ralphschuler.parser-combinator.unicode.%3Cinternal%3E.EncodeIntoResult)

#### Defined in

node_modules/@types/node/util.d.ts:1272
