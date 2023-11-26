# Interface: PushManager

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).PushManager

This Push API interface provides a way to receive notifications from third-party servers as well as request URLs for push notifications.
Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushManager)

## Table of contents

### Methods

- [getSubscription](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushManager#getsubscription)
- [permissionState](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushManager#permissionstate)
- [subscribe](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushManager#subscribe)

## Methods

### getSubscription

▸ **getSubscription**(): `Promise`\<``null`` \| [`PushSubscription`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pushsubscription)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushManager/getSubscription)

#### Returns

`Promise`\<``null`` \| [`PushSubscription`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pushsubscription)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17727

___

### permissionState

▸ **permissionState**(`options?`): `Promise`\<[`PermissionState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#permissionstate)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushManager/permissionState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`PushSubscriptionOptionsInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscriptionOptionsInit) |

#### Returns

`Promise`\<[`PermissionState`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#permissionstate)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17729

___

### subscribe

▸ **subscribe**(`options?`): `Promise`\<[`PushSubscription`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pushsubscription)\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/PushManager/subscribe)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`PushSubscriptionOptionsInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.PushSubscriptionOptionsInit) |

#### Returns

`Promise`\<[`PushSubscription`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pushsubscription)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:17731
