# Interface: OVR\_multiview2

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).OVR_multiview2

[MDN Reference](https://developer.mozilla.org/docs/Web/API/OVR_multiview2)

## Table of contents

### Properties

- [FRAMEBUFFER\_ATTACHMENT\_TEXTURE\_BASE\_VIEW\_INDEX\_OVR](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OVR_multiview2#framebuffer_attachment_texture_base_view_index_ovr)
- [FRAMEBUFFER\_ATTACHMENT\_TEXTURE\_NUM\_VIEWS\_OVR](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OVR_multiview2#framebuffer_attachment_texture_num_views_ovr)
- [FRAMEBUFFER\_INCOMPLETE\_VIEW\_TARGETS\_OVR](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OVR_multiview2#framebuffer_incomplete_view_targets_ovr)
- [MAX\_VIEWS\_OVR](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OVR_multiview2#max_views_ovr)

### Methods

- [framebufferTextureMultiviewOVR](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.OVR_multiview2#framebuffertexturemultiviewovr)

## Properties

### FRAMEBUFFER\_ATTACHMENT\_TEXTURE\_BASE\_VIEW\_INDEX\_OVR

• `Readonly` **FRAMEBUFFER\_ATTACHMENT\_TEXTURE\_BASE\_VIEW\_INDEX\_OVR**: ``38450``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16516

___

### FRAMEBUFFER\_ATTACHMENT\_TEXTURE\_NUM\_VIEWS\_OVR

• `Readonly` **FRAMEBUFFER\_ATTACHMENT\_TEXTURE\_NUM\_VIEWS\_OVR**: ``38448``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16515

___

### FRAMEBUFFER\_INCOMPLETE\_VIEW\_TARGETS\_OVR

• `Readonly` **FRAMEBUFFER\_INCOMPLETE\_VIEW\_TARGETS\_OVR**: ``38451``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16518

___

### MAX\_VIEWS\_OVR

• `Readonly` **MAX\_VIEWS\_OVR**: ``38449``

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16517

## Methods

### framebufferTextureMultiviewOVR

▸ **framebufferTextureMultiviewOVR**(`target`, `attachment`, `texture`, `level`, `baseViewIndex`, `numViews`): `void`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/OVR_multiview2/framebufferTextureMultiviewOVR)

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `number` |
| `attachment` | `number` |
| `texture` | ``null`` \| [`WebGLTexture`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#webgltexture) |
| `level` | `number` |
| `baseViewIndex` | `number` |
| `numViews` | `number` |

#### Returns

`void`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16514
