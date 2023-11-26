# Interface: CredentialsContainer

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).CredentialsContainer

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CredentialsContainer)

## Table of contents

### Methods

- [create](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CredentialsContainer#create)
- [get](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CredentialsContainer#get)
- [preventSilentAccess](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CredentialsContainer#preventsilentaccess)
- [store](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CredentialsContainer#store)

## Methods

### create

▸ **create**(`options?`): `Promise`\<``null`` \| [`Credential`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#credential)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CredentialsContainer/create)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`CredentialCreationOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CredentialCreationOptions) |

#### Returns

`Promise`\<``null`` \| [`Credential`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#credential)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5828

___

### get

▸ **get**(`options?`): `Promise`\<``null`` \| [`Credential`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#credential)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CredentialsContainer/get)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`CredentialRequestOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.CredentialRequestOptions) |

#### Returns

`Promise`\<``null`` \| [`Credential`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#credential)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5830

___

### preventSilentAccess

▸ **preventSilentAccess**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CredentialsContainer/preventSilentAccess)

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5832

___

### store

▸ **store**(`credential`): `Promise`\<[`Credential`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#credential)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/CredentialsContainer/store)

#### Parameters

| Name | Type |
| :------ | :------ |
| `credential` | [`Credential`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#credential) |

#### Returns

`Promise`\<[`Credential`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#credential)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:5834
