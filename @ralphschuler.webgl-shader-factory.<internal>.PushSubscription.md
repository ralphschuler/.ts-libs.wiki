# Interface: PushSubscription

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).PushSubscription

This Push API interface provides a subcription's URL endpoint and allows unsubscription from a push service.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushSubscription)

## Table of contents

### Properties

- [endpoint](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscription#endpoint)
- [expirationTime](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscription#expirationtime)
- [options](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscription#options)

### Methods

- [getKey](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscription#getkey)
- [toJSON](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscription#tojson)
- [unsubscribe](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscription#unsubscribe)

## Properties

### endpoint

• `Readonly` **endpoint**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushSubscription/endpoint)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17749

___

### expirationTime

• `Readonly` **expirationTime**: ``null`` \| `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushSubscription/expirationTime)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17751

___

### options

• `Readonly` **options**: [`PushSubscriptionOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pushsubscriptionoptions)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushSubscription/options)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17753

## Methods

### getKey

▸ **getKey**(`name`): ``null`` \| `ArrayBuffer`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushSubscription/getKey)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | [`PushEncryptionKeyName`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pushencryptionkeyname) |

#### Returns

``null`` \| `ArrayBuffer`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17755

___

### toJSON

▸ **toJSON**(): [`PushSubscriptionJSON`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscriptionJSON)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushSubscription/toJSON)

#### Returns

[`PushSubscriptionJSON`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscriptionJSON)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17757

___

### unsubscribe

▸ **unsubscribe**(): `Promise`\<`boolean`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushSubscription/unsubscribe)

#### Returns

`Promise`\<`boolean`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17759
