# Interface: CustomElementRegistry

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CustomElementRegistry

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CustomElementRegistry)

## Table of contents

### Methods

- [define](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CustomElementRegistry#define)
- [get](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CustomElementRegistry#get)
- [upgrade](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CustomElementRegistry#upgrade)
- [whenDefined](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CustomElementRegistry#whendefined)

## Methods

### define

▸ **define**(`name`, `constructor`, `options?`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CustomElementRegistry/define)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `constructor` | [`CustomElementConstructor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CustomElementConstructor) |
| `options?` | [`ElementDefinitionOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ElementDefinitionOptions) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5894

___

### get

▸ **get**(`name`): `undefined` \| [`CustomElementConstructor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CustomElementConstructor)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CustomElementRegistry/get)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`undefined` \| [`CustomElementConstructor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CustomElementConstructor)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5896

___

### upgrade

▸ **upgrade**(`root`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CustomElementRegistry/upgrade)

#### Parameters

| Name | Type |
| :------ | :------ |
| `root` | [`Node`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#node) |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5898

___

### whenDefined

▸ **whenDefined**(`name`): `Promise`\<[`CustomElementConstructor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CustomElementConstructor)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CustomElementRegistry/whenDefined)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`Promise`\<[`CustomElementConstructor`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CustomElementConstructor)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5900
