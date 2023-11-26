# Module: types/AIFunction

## Table of contents

### Type Aliases

- [AIFunction](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunction)
- [AIFunctionCall](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncall)
- [AIFunctionCallArguments](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncallarguments)
- [AIFunctionDescription](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctiondescription)
- [AIFunctionExample](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionexample)
- [AIFunctionName](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionname)
- [AIFunctionParameter](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionparameter)
- [AIFunctionParameterName](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionparametername)
- [AIFunctionParameters](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionparameters)
- [AIFunctionProperty](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionproperty)
- [AIFunctionPropertyName](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionpropertyname)
- [AIPropertyDescription](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aipropertydescription)
- [AIPropertyType](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aipropertytype)

## Type Aliases

### AIFunction

Ƭ **AIFunction**\<`AiFunctionCallResponse`\>: `Object`

Represents an AI function, including its name, description, parameters, and the method to execute it.

#### Type parameters

| Name | Description |
| :------ | :------ |
| `AiFunctionCallResponse` | The expected response type from the AI function call. |

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `description` | [`AIFunctionDescription`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctiondescription) | A description of the AI function. |
| `example?` | [`AIFunctionExample`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionexample) | An optional example of how the AI function can be used. |
| `method` | (`args`: [`AIFunctionCallArguments`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncallarguments)) => `Promise`\<`AiFunctionCallResponse`\> | The method to execute the AI function. |
| `name` | [`AIFunctionName`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionname) | The name of the AI function. |
| `parameters` | [`AIFunctionParameters`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionparameters) | The parameters required by the AI function. |

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:84](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L84)

___

### AIFunctionCall

Ƭ **AIFunctionCall**: `Object`

Represents a call to an AI function, including the function name and arguments.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `arguments` | [`AIFunctionCallArguments`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctioncallarguments) | The arguments passed to the AI function. |
| `name` | [`AIFunctionName`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionname) | The name of the AI function being called. |

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:63](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L63)

___

### AIFunctionCallArguments

Ƭ **AIFunctionCallArguments**: `string`

Represents the arguments passed in an AI function call.

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:73](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L73)

___

### AIFunctionDescription

Ƭ **AIFunctionDescription**: `string`

Describes an AI function.

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:9](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L9)

___

### AIFunctionExample

Ƭ **AIFunctionExample**: `string`

Represents an example usage of an AI function.

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:78](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L78)

___

### AIFunctionName

Ƭ **AIFunctionName**: `string`

Represents the name of an AI function.

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:4](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L4)

___

### AIFunctionParameter

Ƭ **AIFunctionParameter**: `string` \| `number` \| `boolean`

Represents a parameter value in an AI function call, which can be a string, number, or boolean.

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:58](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L58)

___

### AIFunctionParameterName

Ƭ **AIFunctionParameterName**: `string`

Represents the name of a parameter in an AI function.

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:14](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L14)

___

### AIFunctionParameters

Ƭ **AIFunctionParameters**: `Object`

Represents the parameters of an AI function, including their types and required status.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `properties` | \{ `[key: AIFunctionParameterName]`: [`AIFunctionProperty`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionproperty);  } | The properties of the parameters, keyed by the parameter name. |
| `required` | [`AIFunctionParameterName`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aifunctionparametername)[] | An array of parameter names that are required. |
| `type` | ``"object"`` | The type of the parameters, typically an object. |

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:44](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L44)

___

### AIFunctionProperty

Ƭ **AIFunctionProperty**: `Object`

Represents a property of an AI function, including its type and description.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `description` | [`AIPropertyDescription`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aipropertydescription) | The description of the property. |
| `type` | [`AIPropertyType`](../wiki/@ralphschuler.ai-function-caller.types.AIFunction#aipropertytype) | The type of the property. |

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:34](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L34)

___

### AIFunctionPropertyName

Ƭ **AIFunctionPropertyName**: `string`

Represents the name of a property in an AI function.

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:24](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L24)

___

### AIPropertyDescription

Ƭ **AIPropertyDescription**: `string`

Describes a property in an AI function.

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:29](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L29)

___

### AIPropertyType

Ƭ **AIPropertyType**: ``"string"`` \| ``"integer"`` \| ``"boolean"`` \| ``"object"``

Enumerates the possible types for AI function properties.

#### Defined in

[packages/ai-function-caller/src/types/AIFunction.ts:19](https://github.com/ralphschuler/ts-libs/blob/88fa685/packages/ai-function-caller/src/types/AIFunction.ts#L19)
