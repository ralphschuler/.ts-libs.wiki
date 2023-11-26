# Class: Logger

[@ralphschuler/logger](../wiki/@ralphschuler.logger).[Logger](../wiki/@ralphschuler.logger.Logger).Logger

## Table of contents

### Constructors

- [constructor](../wiki/@ralphschuler.logger.Logger.Logger#constructor)

### Properties

- [breadcrumbs](../wiki/@ralphschuler.logger.Logger.Logger#breadcrumbs)
- [buffer](../wiki/@ralphschuler.logger.Logger.Logger#buffer)
- [level](../wiki/@ralphschuler.logger.Logger.Logger#level)
- [outputFormat](../wiki/@ralphschuler.logger.Logger.Logger#outputformat)
- [stdout](../wiki/@ralphschuler.logger.Logger.Logger#stdout)
- [instance](../wiki/@ralphschuler.logger.Logger.Logger#instance)

### Methods

- [addBreadcrumb](../wiki/@ralphschuler.logger.Logger.Logger#addbreadcrumb)
- [debug](../wiki/@ralphschuler.logger.Logger.Logger#debug)
- [error](../wiki/@ralphschuler.logger.Logger.Logger#error)
- [fatal](../wiki/@ralphschuler.logger.Logger.Logger#fatal)
- [formatMessage](../wiki/@ralphschuler.logger.Logger.Logger#formatmessage)
- [getCurrentTimestamp](../wiki/@ralphschuler.logger.Logger.Logger#getcurrenttimestamp)
- [info](../wiki/@ralphschuler.logger.Logger.Logger#info)
- [log](../wiki/@ralphschuler.logger.Logger.Logger#log)
- [logAtLevel](../wiki/@ralphschuler.logger.Logger.Logger#logatlevel)
- [profile](../wiki/@ralphschuler.logger.Logger.Logger#profile)
- [profileSync](../wiki/@ralphschuler.logger.Logger.Logger#profilesync)
- [showBreadcrumbs](../wiki/@ralphschuler.logger.Logger.Logger#showbreadcrumbs)
- [trace](../wiki/@ralphschuler.logger.Logger.Logger#trace)
- [warn](../wiki/@ralphschuler.logger.Logger.Logger#warn)
- [write](../wiki/@ralphschuler.logger.Logger.Logger#write)
- [getInstance](../wiki/@ralphschuler.logger.Logger.Logger#getinstance)

## Constructors

### constructor

• **new Logger**(`outputFormat?`, `level?`, `stdout?`): [`Logger`](../wiki/@ralphschuler.logger.Logger.Logger)

Constructs a new Logger instance.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `outputFormat` | `string` | `"{timestamp} - {level} - {message}"` | The format for log messages. |
| `level?` | [`LogLevel`](../wiki/@ralphschuler.logger.enums.LogLevel.LogLevel) | `undefined` | Optional - The log level to show |
| `stdout` | [`WriteStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WriteStream) & \{ `fd`: ``1``  } | `process.stdout` | - |

#### Returns

[`Logger`](../wiki/@ralphschuler.logger.Logger.Logger)

#### Defined in

[packages/logger/src/Logger.ts:32](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L32)

## Properties

### breadcrumbs

• `Private` **breadcrumbs**: `string`[]

#### Defined in

[packages/logger/src/Logger.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L9)

___

### buffer

• `Private` **buffer**: [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)[]

#### Defined in

[packages/logger/src/Logger.ts:10](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L10)

___

### level

• `Private` **level**: [`LogLevel`](../wiki/@ralphschuler.logger.enums.LogLevel.LogLevel)

#### Defined in

[packages/logger/src/Logger.ts:11](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L11)

___

### outputFormat

• `Private` **outputFormat**: `string`

#### Defined in

[packages/logger/src/Logger.ts:8](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L8)

___

### stdout

• `Private` **stdout**: [`WriteStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WriteStream)

#### Defined in

[packages/logger/src/Logger.ts:12](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L12)

___

### instance

▪ `Private` `Static` **instance**: [`Logger`](../wiki/@ralphschuler.logger.Logger.Logger)

#### Defined in

[packages/logger/src/Logger.ts:14](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L14)

## Methods

### addBreadcrumb

▸ **addBreadcrumb**(`crumb`): `void`

Adds a breadcrumb to the logger's history.

#### Parameters

| Name | Type |
| :------ | :------ |
| `crumb` | `string` |

#### Returns

`void`

#### Defined in

[packages/logger/src/Logger.ts:271](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L271)

___

### debug

▸ **debug**(`message`, `...meta`): `void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

Logs a debug message with optional metadata.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | The debug message. |
| `...meta` | `any` | Additional metadata for the log message. |

#### Returns

`void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Defined in

[packages/logger/src/Logger.ts:215](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L215)

___

### error

▸ **error**(`message`, `...meta`): `void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

Logs an error message with optional metadata.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | The error message. |
| `...meta` | `any` | Additional metadata for the log message. |

#### Returns

`void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Defined in

[packages/logger/src/Logger.ts:242](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L242)

___

### fatal

▸ **fatal**(`message`, `...meta`): `void`

Logs a fatal message with optional metadata.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | The fatal message. |
| `...meta` | `any` | Additional metadata for the log message. |

#### Returns

`void`

#### Defined in

[packages/logger/src/Logger.ts:251](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L251)

___

### formatMessage

▸ **formatMessage**(`level`, `message`, `meta`): `string`

Formats a log message with placeholders replaced by their corresponding values.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `level` | [`LogLevel`](../wiki/@ralphschuler.logger.enums.LogLevel.LogLevel) | The log level. |
| `message` | `string` | The log message. |
| `meta` | `any` | Additional metadata for the log message. |

#### Returns

`string`

The formatted log message.

#### Defined in

[packages/logger/src/Logger.ts:63](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L63)

___

### getCurrentTimestamp

▸ **getCurrentTimestamp**(): `string`

Gets the current timestamp in ISO 8601 format.

#### Returns

`string`

The current timestamp.

#### Defined in

[packages/logger/src/Logger.ts:52](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L52)

___

### info

▸ **info**(`message`, `...meta`): `void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

Logs an info message with optional metadata.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | The info message. |
| `...meta` | `any` | Additional metadata for the log message. |

#### Returns

`void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Defined in

[packages/logger/src/Logger.ts:224](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L224)

___

### log

▸ **log**(`level`, `message`, `...meta`): `void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

Logs a message with the given log level and optional metadata.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `level` | [`LogLevel`](../wiki/@ralphschuler.logger.enums.LogLevel.LogLevel) | The log level. |
| `message` | `string` | The log message. |
| `...meta` | `any` | Additional metadata for the log message. |

#### Returns

`void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Defined in

[packages/logger/src/Logger.ts:113](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L113)

___

### logAtLevel

▸ **logAtLevel**(`level`, `message`, `...meta`): `void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

Logs a message at the specified log level with optional metadata.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `level` | [`LogLevel`](../wiki/@ralphschuler.logger.enums.LogLevel.LogLevel) | The log level. |
| `message` | `string` | The log message. |
| `...meta` | `any` | Additional metadata for the log message. |

#### Returns

`void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Defined in

[packages/logger/src/Logger.ts:263](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L263)

___

### profile

▸ **profile**\<`Response`\>(`method`, `name?`): `Promise`\<`Response`\>

Profiles a method by measuring its execution time.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Response` | extends `unknown` = `void` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `method` | `Promise`\<`Response`\> | The method to be profiled. |
| `name?` | `string` | - |

#### Returns

`Promise`\<`Response`\>

A wrapped version of the method that profiles its execution time.

#### Defined in

[packages/logger/src/Logger.ts:165](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L165)

___

### profileSync

▸ **profileSync**\<`Response`\>(`method`, `name?`): `Response`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Response` | extends `unknown` = `void` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `method` | () => `Response` |
| `name?` | `string` |

#### Returns

`Response`

#### Defined in

[packages/logger/src/Logger.ts:183](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L183)

___

### showBreadcrumbs

▸ **showBreadcrumbs**(): `void`

Displays the breadcrumbs stored in the logger's history.

#### Returns

`void`

#### Defined in

[packages/logger/src/Logger.ts:278](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L278)

___

### trace

▸ **trace**(`message`, `...meta`): `void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

Logs a trace message with optional metadata.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | The trace message. |
| `...meta` | `any` | Additional metadata for the log message. |

#### Returns

`void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

A wrapped version of the method that profiles its execution time.

#### Defined in

[packages/logger/src/Logger.ts:206](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L206)

___

### warn

▸ **warn**(`message`, `...meta`): `void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

Logs a warning message with optional metadata.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | The warning message. |
| `...meta` | `any` | Additional metadata for the log message. |

#### Returns

`void` \| [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Defined in

[packages/logger/src/Logger.ts:233](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L233)

___

### write

▸ **write**(`message`): [`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

[`IMessage`](../wiki/@ralphschuler.logger.interfaces.IMessage.IMessage)

#### Defined in

[packages/logger/src/Logger.ts:124](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L124)

___

### getInstance

▸ **getInstance**(`outputFormat?`, `level?`, `stdout?`): [`Logger`](../wiki/@ralphschuler.logger.Logger.Logger)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `outputFormat` | `string` | `"{timestamp} - {level} - {message}"` |
| `level?` | [`LogLevel`](../wiki/@ralphschuler.logger.enums.LogLevel.LogLevel) | `undefined` |
| `stdout` | [`WriteStream`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.WriteStream) & \{ `fd`: ``1``  } | `process.stdout` |

#### Returns

[`Logger`](../wiki/@ralphschuler.logger.Logger.Logger)

#### Defined in

[packages/logger/src/Logger.ts:15](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/logger/src/Logger.ts#L15)
