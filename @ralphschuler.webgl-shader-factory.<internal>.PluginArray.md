# Interface: PluginArray

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).PluginArray

Used to store a list of Plugin objects describing the available plugins; it's returned by the window.navigator.plugins property. The PluginArray is not a JavaScript array, but has the length property and supports accessing individual items using bracket notation (plugins[2]), as well as via item(index) and namedItem("name") methods.

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PluginArray)

## Indexable

▪ [index: `number`]: [`Plugin`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#plugin)

## Table of contents

### Properties

- [length](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PluginArray#length)

### Methods

- [item](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PluginArray#item)
- [namedItem](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PluginArray#nameditem)
- [refresh](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PluginArray#refresh)

## Properties

### length

• `Readonly` **length**: `number`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PluginArray/length)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17553

## Methods

### item

▸ **item**(`index`): ``null`` \| [`Plugin`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#plugin)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

``null`` \| [`Plugin`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#plugin)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PluginArray/item)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17559

___

### namedItem

▸ **namedItem**(`name`): ``null`` \| [`Plugin`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#plugin)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

``null`` \| [`Plugin`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#plugin)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PluginArray/namedItem)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17565

___

### refresh

▸ **refresh**(): `void`

#### Returns

`void`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PluginArray/refresh)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17571
