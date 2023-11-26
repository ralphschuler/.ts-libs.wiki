# Interface: XPathEvaluatorBase

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).XPathEvaluatorBase

## Hierarchy

- **`XPathEvaluatorBase`**

  ↳ [`Document`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Document)

## Table of contents

### Methods

- [createExpression](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.XPathEvaluatorBase#createexpression)
- [createNSResolver](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.XPathEvaluatorBase#creatensresolver)
- [evaluate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.XPathEvaluatorBase#evaluate)

## Methods

### createExpression

▸ **createExpression**(`expression`, `resolver?`): [`XPathExpression`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathexpression)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/createExpression)

#### Parameters

| Name | Type |
| :------ | :------ |
| `expression` | `string` |
| `resolver?` | ``null`` \| [`XPathNSResolver`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathnsresolver) |

#### Returns

[`XPathExpression`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathexpression)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26326

___

### createNSResolver

▸ **createNSResolver**(`nodeResolver`): [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/createNSResolver)

#### Parameters

| Name | Type |
| :------ | :------ |
| `nodeResolver` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

[`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26328

___

### evaluate

▸ **evaluate**(`expression`, `contextNode`, `resolver?`, `type?`, `result?`): [`XPathResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathresult)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Document/evaluate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `expression` | `string` |
| `contextNode` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |
| `resolver?` | ``null`` \| [`XPathNSResolver`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathnsresolver) |
| `type?` | `number` |
| `result?` | ``null`` \| [`XPathResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathresult) |

#### Returns

[`XPathResult`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xpathresult)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:26330
