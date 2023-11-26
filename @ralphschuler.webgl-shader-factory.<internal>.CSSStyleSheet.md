# Interface: CSSStyleSheet

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CSSStyleSheet

A single CSS style sheet. It inherits properties and methods from its parent, StyleSheet.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet)

## Hierarchy

- [`StyleSheet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#stylesheet)

  ↳ **`CSSStyleSheet`**

## Table of contents

### Properties

- [cssRules](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#cssrules)
- [disabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#disabled)
- [href](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#href)
- [media](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#media)
- [ownerNode](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#ownernode)
- [ownerRule](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#ownerrule)
- [parentStyleSheet](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#parentstylesheet)
- [rules](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#rules)
- [title](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#title)
- [type](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#type)

### Methods

- [addRule](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#addrule)
- [deleteRule](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#deleterule)
- [insertRule](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#insertrule)
- [removeRule](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#removerule)
- [replace](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#replace)
- [replaceSync](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CSSStyleSheet#replacesync)

## Properties

### cssRules

• `Readonly` **cssRules**: [`CSSRuleList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssrulelist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet/cssRules)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5061

___

### disabled

• **disabled**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StyleSheet/disabled)

#### Inherited from

StyleSheet.disabled

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21775

___

### href

• `Readonly` **href**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StyleSheet/href)

#### Inherited from

StyleSheet.href

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21777

___

### media

• `Readonly` **media**: [`MediaList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#medialist)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StyleSheet/media)

#### Inherited from

StyleSheet.media

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21779

___

### ownerNode

• `Readonly` **ownerNode**: ``null`` \| [`Element`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#element) \| [`ProcessingInstruction`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#processinginstruction)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StyleSheet/ownerNode)

#### Inherited from

StyleSheet.ownerNode

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21781

___

### ownerRule

• `Readonly` **ownerRule**: ``null`` \| [`CSSRule`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssrule)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet/ownerRule)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5063

___

### parentStyleSheet

• `Readonly` **parentStyleSheet**: ``null`` \| [`CSSStyleSheet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylesheet)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StyleSheet/parentStyleSheet)

#### Inherited from

StyleSheet.parentStyleSheet

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21783

___

### rules

• `Readonly` **rules**: [`CSSRuleList`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssrulelist)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet/rules)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5069

___

### title

• `Readonly` **title**: ``null`` \| `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StyleSheet/title)

#### Inherited from

StyleSheet.title

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21785

___

### type

• `Readonly` **type**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/StyleSheet/type)

#### Inherited from

StyleSheet.type

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:21787

## Methods

### addRule

▸ **addRule**(`selector?`, `style?`, `index?`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `selector?` | `string` |
| `style?` | `string` |
| `index?` | `number` |

#### Returns

`number`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet/addRule)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5075

___

### deleteRule

▸ **deleteRule**(`index`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet/deleteRule)

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5077

___

### insertRule

▸ **insertRule**(`rule`, `index?`): `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet/insertRule)

#### Parameters

| Name | Type |
| :------ | :------ |
| `rule` | `string` |
| `index?` | `number` |

#### Returns

`number`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5079

___

### removeRule

▸ **removeRule**(`index?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `index?` | `number` |

#### Returns

`void`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet/removeRule)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5085

___

### replace

▸ **replace**(`text`): `Promise`\<[`CSSStyleSheet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylesheet)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet/replace)

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |

#### Returns

`Promise`\<[`CSSStyleSheet`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#cssstylesheet)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5087

___

### replaceSync

▸ **replaceSync**(`text`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CSSStyleSheet/replaceSync)

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5089
