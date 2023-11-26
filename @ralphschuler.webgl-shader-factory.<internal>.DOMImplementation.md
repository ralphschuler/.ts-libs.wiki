# Interface: DOMImplementation

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).DOMImplementation

An object providing methods which are not dependent on any particular document. Such an object is returned by the Document.implementation property.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMImplementation)

## Table of contents

### Methods

- [createDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMImplementation#createdocument)
- [createDocumentType](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMImplementation#createdocumenttype)
- [createHTMLDocument](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMImplementation#createhtmldocument)
- [hasFeature](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.DOMImplementation#hasfeature)

## Methods

### createDocument

▸ **createDocument**(`namespace`, `qualifiedName`, `doctype?`): [`XMLDocument`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xmldocument)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMImplementation/createDocument)

#### Parameters

| Name | Type |
| :------ | :------ |
| `namespace` | ``null`` \| `string` |
| `qualifiedName` | ``null`` \| `string` |
| `doctype?` | ``null`` \| [`DocumentType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#documenttype) |

#### Returns

[`XMLDocument`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#xmldocument)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6009

___

### createDocumentType

▸ **createDocumentType**(`qualifiedName`, `publicId`, `systemId`): [`DocumentType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#documenttype)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMImplementation/createDocumentType)

#### Parameters

| Name | Type |
| :------ | :------ |
| `qualifiedName` | `string` |
| `publicId` | `string` |
| `systemId` | `string` |

#### Returns

[`DocumentType`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#documenttype)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6011

___

### createHTMLDocument

▸ **createHTMLDocument**(`title?`): [`Document`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#document)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMImplementation/createHTMLDocument)

#### Parameters

| Name | Type |
| :------ | :------ |
| `title?` | `string` |

#### Returns

[`Document`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#document)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6013

___

### hasFeature

▸ **hasFeature**(`...args`): ``true``

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Returns

``true``

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/DOMImplementation/hasFeature)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:6019
