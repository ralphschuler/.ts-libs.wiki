# Interface: CallSite

[errors/NormalizedError.error](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error).[\<internal\>](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E).CallSite

## Table of contents

### Methods

- [getColumnNumber](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#getcolumnnumber)
- [getEvalOrigin](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#getevalorigin)
- [getFileName](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#getfilename)
- [getFunction](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#getfunction)
- [getFunctionName](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#getfunctionname)
- [getLineNumber](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#getlinenumber)
- [getMethodName](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#getmethodname)
- [getThis](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#getthis)
- [getTypeName](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#gettypename)
- [isConstructor](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#isconstructor)
- [isEval](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#iseval)
- [isNative](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#isnative)
- [isToplevel](../wiki/@ralphschuler.ts-error.errors.NormalizedError.error.%3Cinternal%3E.CallSite#istoplevel)

## Methods

### getColumnNumber

▸ **getColumnNumber**(): ``null`` \| `number`

Current column number [if this function was defined in a script]

#### Returns

``null`` \| `number`

#### Defined in

node_modules/@types/node/globals.d.ts:193

___

### getEvalOrigin

▸ **getEvalOrigin**(): `undefined` \| `string`

A call site object representing the location where eval was called
[if this function was created using a call to eval]

#### Returns

`undefined` \| `string`

#### Defined in

node_modules/@types/node/globals.d.ts:199

___

### getFileName

▸ **getFileName**(): `undefined` \| `string`

Name of the script [if this function was defined in a script]

#### Returns

`undefined` \| `string`

#### Defined in

node_modules/@types/node/globals.d.ts:183

___

### getFunction

▸ **getFunction**(): `undefined` \| `Function`

Current function

#### Returns

`undefined` \| `Function`

#### Defined in

node_modules/@types/node/globals.d.ts:165

___

### getFunctionName

▸ **getFunctionName**(): ``null`` \| `string`

Name of the current function, typically its name property.
If a name property is not available an attempt will be made to try
to infer a name from the function's context.

#### Returns

``null`` \| `string`

#### Defined in

node_modules/@types/node/globals.d.ts:172

___

### getLineNumber

▸ **getLineNumber**(): ``null`` \| `number`

Current line number [if this function was defined in a script]

#### Returns

``null`` \| `number`

#### Defined in

node_modules/@types/node/globals.d.ts:188

___

### getMethodName

▸ **getMethodName**(): ``null`` \| `string`

Name of the property [of "this" or one of its prototypes] that holds
the current function

#### Returns

``null`` \| `string`

#### Defined in

node_modules/@types/node/globals.d.ts:178

___

### getThis

▸ **getThis**(): `unknown`

Value of "this"

#### Returns

`unknown`

#### Defined in

node_modules/@types/node/globals.d.ts:152

___

### getTypeName

▸ **getTypeName**(): ``null`` \| `string`

Type of "this" as a string.
This is the name of the function stored in the constructor field of
"this", if available.  Otherwise the object's [[Class]] internal
property.

#### Returns

``null`` \| `string`

#### Defined in

node_modules/@types/node/globals.d.ts:160

___

### isConstructor

▸ **isConstructor**(): `boolean`

Is this a constructor call?

#### Returns

`boolean`

#### Defined in

node_modules/@types/node/globals.d.ts:219

___

### isEval

▸ **isEval**(): `boolean`

Does this call take place in code defined by a call to eval?

#### Returns

`boolean`

#### Defined in

node_modules/@types/node/globals.d.ts:209

___

### isNative

▸ **isNative**(): `boolean`

Is this call in native V8 code?

#### Returns

`boolean`

#### Defined in

node_modules/@types/node/globals.d.ts:214

___

### isToplevel

▸ **isToplevel**(): `boolean`

Is this a toplevel invocation, that is, is "this" the global object?

#### Returns

`boolean`

#### Defined in

node_modules/@types/node/globals.d.ts:204
