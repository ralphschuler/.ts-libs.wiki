# Interface: XPathExpression

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).XPathExpression

This interface is a compiled XPath expression that can be evaluated on a document or specific node to return information its DOM tree.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/XPathExpression)

## Table of contents

### Methods

- [evaluate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.XPathExpression#evaluate)

## Methods

### evaluate

▸ **evaluate**(`contextNode`, `type?`, `result?`): [`XPathResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathresult)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/XPathExpression/evaluate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `contextNode` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `type?` | `number` |
| `result?` | ``null`` \| [`XPathResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathresult) |

#### Returns

[`XPathResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathresult)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26340
