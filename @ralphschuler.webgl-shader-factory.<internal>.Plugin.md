# Interface: Plugin

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Plugin

Provides information about a browser plugin.

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Plugin)

## Indexable

▪ [index: `number`]: [`MimeType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mimetype)

## Table of contents

### Properties

- [description](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Plugin#description)
- [filename](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Plugin#filename)
- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Plugin#length)
- [name](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Plugin#name)

### Methods

- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Plugin#item)
- [namedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Plugin#nameditem)

## Properties

### description

• `Readonly` **description**: `string`

Returns the plugin's description.

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Plugin/description)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17499

___

### filename

• `Readonly` **filename**: `string`

Returns the plugin library's filename, if applicable on the current platform.

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Plugin/filename)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17506

___

### length

• `Readonly` **length**: `number`

Returns the number of MIME types, represented by MimeType objects, supported by the plugin.

**`Deprecated`**

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17511

___

### name

• `Readonly` **name**: `string`

Returns the plugin's name.

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Plugin/name)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17518

## Methods

### item

▸ **item**(`index`): ``null`` \| [`MimeType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mimetype)

Returns the specified MimeType object.

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

``null`` \| [`MimeType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mimetype)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Plugin/item)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17525

___

### namedItem

▸ **namedItem**(`name`): ``null`` \| [`MimeType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mimetype)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

``null`` \| [`MimeType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mimetype)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Plugin/namedItem)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17531
