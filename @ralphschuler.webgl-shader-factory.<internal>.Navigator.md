# Interface: Navigator

[@ralphschuler/webgl-shader-factory](../wiki/@ralphschuler.webgl-shader-factory).[\<internal\>](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E).Navigator

The state and the identity of the user agent. It allows scripts to query it and to register themselves to carry on some activities.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator)

## Hierarchy

- [`NavigatorAutomationInformation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorAutomationInformation)

- [`NavigatorBadge`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorBadge)

- [`NavigatorConcurrentHardware`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorConcurrentHardware)

- [`NavigatorContentUtils`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorContentUtils)

- [`NavigatorCookies`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorCookies)

- [`NavigatorID`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID)

- [`NavigatorLanguage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorLanguage)

- [`NavigatorLocks`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorLocks)

- [`NavigatorOnLine`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorOnLine)

- [`NavigatorPlugins`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorPlugins)

- [`NavigatorStorage`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorStorage)

  ↳ **`Navigator`**

## Table of contents

### Properties

- [appCodeName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#appcodename)
- [appName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#appname)
- [appVersion](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#appversion)
- [clipboard](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#clipboard)
- [cookieEnabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#cookieenabled)
- [credentials](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#credentials)
- [doNotTrack](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#donottrack)
- [geolocation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#geolocation)
- [hardwareConcurrency](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#hardwareconcurrency)
- [language](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#language)
- [languages](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#languages)
- [locks](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#locks)
- [maxTouchPoints](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#maxtouchpoints)
- [mediaCapabilities](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#mediacapabilities)
- [mediaDevices](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#mediadevices)
- [mediaSession](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#mediasession)
- [mimeTypes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#mimetypes)
- [onLine](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#online)
- [pdfViewerEnabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#pdfviewerenabled)
- [permissions](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#permissions)
- [platform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#platform)
- [plugins](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#plugins)
- [product](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#product)
- [productSub](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#productsub)
- [serviceWorker](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#serviceworker)
- [storage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#storage)
- [userActivation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#useractivation)
- [userAgent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#useragent)
- [vendor](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#vendor)
- [vendorSub](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#vendorsub)
- [wakeLock](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#wakelock)
- [webdriver](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#webdriver)

### Methods

- [canShare](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#canshare)
- [clearAppBadge](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#clearappbadge)
- [getGamepads](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#getgamepads)
- [javaEnabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#javaenabled)
- [registerProtocolHandler](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#registerprotocolhandler)
- [requestMIDIAccess](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#requestmidiaccess)
- [requestMediaKeySystemAccess](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#requestmediakeysystemaccess)
- [sendBeacon](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#sendbeacon)
- [setAppBadge](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#setappbadge)
- [share](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#share)
- [vibrate](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.Navigator#vibrate)

## Properties

### appCodeName

• `Readonly` **appCodeName**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/appCodeName)

#### Inherited from

[NavigatorID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID).[appCodeName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID#appcodename)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15969

___

### appName

• `Readonly` **appName**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/appName)

#### Inherited from

[NavigatorID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID).[appName](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID#appname)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15975

___

### appVersion

• `Readonly` **appVersion**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/appVersion)

#### Inherited from

[NavigatorID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID).[appVersion](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID#appversion)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15981

___

### clipboard

• `Readonly` **clipboard**: [`Clipboard`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#clipboard)

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/clipboard)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15860

___

### cookieEnabled

• `Readonly` **cookieEnabled**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/cookieEnabled)

#### Inherited from

[NavigatorCookies](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorCookies).[cookieEnabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorCookies#cookieenabled)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15960

___

### credentials

• `Readonly` **credentials**: [`CredentialsContainer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#credentialscontainer)

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/credentials)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15866

___

### doNotTrack

• `Readonly` **doNotTrack**: ``null`` \| `string`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15867

___

### geolocation

• `Readonly` **geolocation**: [`Geolocation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#geolocation)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/geolocation)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15869

___

### hardwareConcurrency

• `Readonly` **hardwareConcurrency**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/hardwareConcurrency)

#### Inherited from

[NavigatorConcurrentHardware](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorConcurrentHardware).[hardwareConcurrency](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorConcurrentHardware#hardwareconcurrency)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15946

___

### language

• `Readonly` **language**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/language)

#### Inherited from

[NavigatorLanguage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorLanguage).[language](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorLanguage#language)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16018

___

### languages

• `Readonly` **languages**: readonly `string`[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/languages)

#### Inherited from

[NavigatorLanguage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorLanguage).[languages](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorLanguage#languages)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16020

___

### locks

• `Readonly` **locks**: [`LockManager`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#lockmanager)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/locks)

#### Inherited from

[NavigatorLocks](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorLocks).[locks](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorLocks#locks)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16026

___

### maxTouchPoints

• `Readonly` **maxTouchPoints**: `number`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/maxTouchPoints)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15871

___

### mediaCapabilities

• `Readonly` **mediaCapabilities**: [`MediaCapabilities`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediacapabilities)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/mediaCapabilities)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15873

___

### mediaDevices

• `Readonly` **mediaDevices**: [`MediaDevices`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediadevices)

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/mediaDevices)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15879

___

### mediaSession

• `Readonly` **mediaSession**: [`MediaSession`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediasession)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/mediaSession)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15881

___

### mimeTypes

• `Readonly` **mimeTypes**: [`MimeTypeArray`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mimetypearray)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/NavigatorPlugins/mimeTypes)

#### Inherited from

[NavigatorPlugins](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorPlugins).[mimeTypes](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorPlugins#mimetypes)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16040

___

### onLine

• `Readonly` **onLine**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/onLine)

#### Inherited from

[NavigatorOnLine](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorOnLine).[onLine](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorOnLine#online)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16031

___

### pdfViewerEnabled

• `Readonly` **pdfViewerEnabled**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/pdfViewerEnabled)

#### Inherited from

[NavigatorPlugins](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorPlugins).[pdfViewerEnabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorPlugins#pdfviewerenabled)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16042

___

### permissions

• `Readonly` **permissions**: [`Permissions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#permissions)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/permissions)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15883

___

### platform

• `Readonly` **platform**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/platform)

#### Inherited from

[NavigatorID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID).[platform](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID#platform)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15987

___

### plugins

• `Readonly` **plugins**: [`PluginArray`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#pluginarray)

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/plugins)

#### Inherited from

[NavigatorPlugins](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorPlugins).[plugins](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorPlugins#plugins)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16048

___

### product

• `Readonly` **product**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/product)

#### Inherited from

[NavigatorID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID).[product](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID#product)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15993

___

### productSub

• `Readonly` **productSub**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/productSub)

#### Inherited from

[NavigatorID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID).[productSub](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID#productsub)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15999

___

### serviceWorker

• `Readonly` **serviceWorker**: [`ServiceWorkerContainer`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#serviceworkercontainer)

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/serviceWorker)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15889

___

### storage

• `Readonly` **storage**: [`StorageManager`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#storagemanager)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/storage)

#### Inherited from

[NavigatorStorage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorStorage).[storage](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorStorage#storage)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16060

___

### userActivation

• `Readonly` **userActivation**: [`UserActivation`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#useractivation)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/userActivation)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15891

___

### userAgent

• `Readonly` **userAgent**: `string`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/userAgent)

#### Inherited from

[NavigatorID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID).[userAgent](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID#useragent)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16001

___

### vendor

• `Readonly` **vendor**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/vendor)

#### Inherited from

[NavigatorID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID).[vendor](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID#vendor)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16007

___

### vendorSub

• `Readonly` **vendorSub**: `string`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/vendorSub)

#### Inherited from

[NavigatorID](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID).[vendorSub](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorID#vendorsub)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16013

___

### wakeLock

• `Readonly` **wakeLock**: [`WakeLock`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#wakelock)

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/wakeLock)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15893

___

### webdriver

• `Readonly` **webdriver**: `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/webdriver)

#### Inherited from

[NavigatorAutomationInformation](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorAutomationInformation).[webdriver](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorAutomationInformation#webdriver)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15933

## Methods

### canShare

▸ **canShare**(`data?`): `boolean`

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/canShare)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data?` | [`ShareData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ShareData) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15899

___

### clearAppBadge

▸ **clearAppBadge**(): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/clearAppBadge)

#### Returns

`Promise`\<`void`\>

#### Inherited from

[NavigatorBadge](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorBadge).[clearAppBadge](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorBadge#clearappbadge)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15939

___

### getGamepads

▸ **getGamepads**(): (``null`` \| [`Gamepad`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#gamepad))[]

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/getGamepads)

#### Returns

(``null`` \| [`Gamepad`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#gamepad))[]

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15901

___

### javaEnabled

▸ **javaEnabled**(): `boolean`

#### Returns

`boolean`

**`Deprecated`**

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/javaEnabled)

#### Inherited from

[NavigatorPlugins](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorPlugins).[javaEnabled](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorPlugins#javaenabled)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:16054

___

### registerProtocolHandler

▸ **registerProtocolHandler**(`scheme`, `url`): `void`

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/registerProtocolHandler)

#### Parameters

| Name | Type |
| :------ | :------ |
| `scheme` | `string` |
| `url` | `string` \| `URL` |

#### Returns

`void`

#### Inherited from

[NavigatorContentUtils](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorContentUtils).[registerProtocolHandler](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorContentUtils#registerprotocolhandler)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15955

___

### requestMIDIAccess

▸ **requestMIDIAccess**(`options?`): `Promise`\<[`MIDIAccess`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiaccess)\>

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/requestMIDIAccess)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`MIDIOptions`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MIDIOptions) |

#### Returns

`Promise`\<[`MIDIAccess`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#midiaccess)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15907

___

### requestMediaKeySystemAccess

▸ **requestMediaKeySystemAccess**(`keySystem`, `supportedConfigurations`): `Promise`\<[`MediaKeySystemAccess`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysystemaccess)\>

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/requestMediaKeySystemAccess)

#### Parameters

| Name | Type |
| :------ | :------ |
| `keySystem` | `string` |
| `supportedConfigurations` | [`MediaKeySystemConfiguration`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.MediaKeySystemConfiguration)[] |

#### Returns

`Promise`\<[`MediaKeySystemAccess`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#mediakeysystemaccess)\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15913

___

### sendBeacon

▸ **sendBeacon**(`url`, `data?`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/sendBeacon)

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` \| `URL` |
| `data?` | ``null`` \| [`BodyInit`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#bodyinit) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15915

___

### setAppBadge

▸ **setAppBadge**(`contents?`): `Promise`\<`void`\>

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/setAppBadge)

#### Parameters

| Name | Type |
| :------ | :------ |
| `contents?` | `number` |

#### Returns

`Promise`\<`void`\>

#### Inherited from

[NavigatorBadge](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorBadge).[setAppBadge](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.NavigatorBadge#setappbadge)

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15941

___

### share

▸ **share**(`data?`): `Promise`\<`void`\>

Available only in secure contexts.

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/share)

#### Parameters

| Name | Type |
| :------ | :------ |
| `data?` | [`ShareData`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E.ShareData) |

#### Returns

`Promise`\<`void`\>

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15921

___

### vibrate

▸ **vibrate**(`pattern`): `boolean`

[MDN Reference](https://developer.mozilla.org/docs/Web/API/Navigator/vibrate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `pattern` | [`VibratePattern`](../wiki/@ralphschuler.webgl-shader-factory.%3Cinternal%3E#vibratepattern) |

#### Returns

`boolean`

#### Defined in

node_modules/typescript/lib/lib.dom.d.ts:15923
