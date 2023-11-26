# Interface: JSONSchema

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).JSONSchema

## Table of contents

### Properties

- [$comment](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#$comment)
- [$id](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#$id)
- [additionalItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#additionalitems)
- [additionalProperties](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#additionalproperties)
- [allOf](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#allof)
- [anyOf](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#anyof)
- [const](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#const)
- [contains](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#contains)
- [default](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#default)
- [description](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#description)
- [else](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#else)
- [enum](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#enum)
- [examples](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#examples)
- [exclusiveMaximum](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#exclusivemaximum)
- [exclusiveMinimum](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#exclusiveminimum)
- [format](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#format)
- [if](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#if)
- [items](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#items)
- [maxItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#maxitems)
- [maxLength](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#maxlength)
- [maxProperties](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#maxproperties)
- [maximum](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#maximum)
- [minItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#minitems)
- [minLength](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#minlength)
- [minProperties](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#minproperties)
- [minimum](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#minimum)
- [multipleOf](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#multipleof)
- [not](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#not)
- [oneOf](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#oneof)
- [pattern](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#pattern)
- [patternProperties](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#patternproperties)
- [properties](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#properties)
- [propertyNames](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#propertynames)
- [readOnly](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#readonly)
- [required](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#required)
- [then](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#then)
- [title](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#title)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#type)
- [uniqueItems](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#uniqueitems)
- [writeOnly](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.JSONSchema#writeonly)

## Properties

### $comment

• `Optional` **$comment**: `string`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:35

___

### $id

• `Optional` **$id**: `string`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:34

___

### additionalItems

• `Optional` **additionalItems**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:60

___

### additionalProperties

• `Optional` **additionalProperties**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:77

___

### allOf

• `Optional` **allOf**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)[]

**`See`**

https://tools.ietf.org/html/draft-handrews-json-schema-validation-01#section-6.7

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:88

___

### anyOf

• `Optional` **anyOf**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)[]

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:89

___

### const

• `Optional` **const**: [`JSONSchemaType`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschematype)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:41

___

### contains

• `Optional` **contains**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:64

___

### default

• `Optional` **default**: [`JSONSchemaType`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschematype)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:101

___

### description

• `Optional` **description**: `string`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:100

___

### else

• `Optional` **else**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:84

___

### enum

• `Optional` **enum**: [`JSONSchemaType`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschematype)[]

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:40

___

### examples

• `Optional` **examples**: [`JSONSchemaType`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschematype)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:104

___

### exclusiveMaximum

• `Optional` **exclusiveMaximum**: `number`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:47

___

### exclusiveMinimum

• `Optional` **exclusiveMinimum**: `number`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:49

___

### format

• `Optional` **format**: `string`

**`See`**

https://tools.ietf.org/html/draft-handrews-json-schema-validation-01#section-7

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:95

___

### if

• `Optional` **if**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

**`See`**

https://tools.ietf.org/html/draft-handrews-json-schema-validation-01#section-6.6

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:82

___

### items

• `Optional` **items**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition) \| [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)[]

**`See`**

https://tools.ietf.org/html/draft-handrews-json-schema-validation-01#section-6.4

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:59

___

### maxItems

• `Optional` **maxItems**: `number`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:61

___

### maxLength

• `Optional` **maxLength**: `number`

**`See`**

https://tools.ietf.org/html/draft-handrews-json-schema-validation-01#section-6.3

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:53

___

### maxProperties

• `Optional` **maxProperties**: `number`

**`See`**

https://tools.ietf.org/html/draft-handrews-json-schema-validation-01#section-6.5

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:68

___

### maximum

• `Optional` **maximum**: `number`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:46

___

### minItems

• `Optional` **minItems**: `number`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:62

___

### minLength

• `Optional` **minLength**: `number`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:54

___

### minProperties

• `Optional` **minProperties**: `number`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:69

___

### minimum

• `Optional` **minimum**: `number`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:48

___

### multipleOf

• `Optional` **multipleOf**: `number`

**`See`**

https://tools.ietf.org/html/draft-handrews-json-schema-validation-01#section-6.2

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:45

___

### not

• `Optional` **not**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:91

___

### oneOf

• `Optional` **oneOf**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)[]

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:90

___

### pattern

• `Optional` **pattern**: `string`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:55

___

### patternProperties

• `Optional` **patternProperties**: `Object`

#### Index signature

▪ [key: `string`]: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:74

___

### properties

• `Optional` **properties**: `Object`

#### Index signature

▪ [key: `string`]: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:71

___

### propertyNames

• `Optional` **propertyNames**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:78

___

### readOnly

• `Optional` **readOnly**: `boolean`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:102

___

### required

• `Optional` **required**: `string`[]

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:70

___

### then

• `Optional` **then**: [`JSONSchemaDefinition`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschemadefinition)

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:83

___

### title

• `Optional` **title**: `string`

**`See`**

https://tools.ietf.org/html/draft-handrews-json-schema-validation-01#section-10

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:99

___

### type

• `Optional` **type**: [`JSONSchemaTypeName`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschematypename) \| [`JSONSchemaTypeName`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#jsonschematypename)[]

**`See`**

https://tools.ietf.org/html/draft-handrews-json-schema-validation-01#section-6.1

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:39

___

### uniqueItems

• `Optional` **uniqueItems**: `boolean`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:63

___

### writeOnly

• `Optional` **writeOnly**: `boolean`

#### Defined in

node_modules/openai/lib/jsonschema.d.ts:103
