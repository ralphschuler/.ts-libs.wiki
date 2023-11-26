# Interface: ImageCreateVariationParams

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Images](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Images).ImageCreateVariationParams

## Table of contents

### Properties

- [image](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Images.ImageCreateVariationParams#image)
- [model](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Images.ImageCreateVariationParams#model)
- [n](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Images.ImageCreateVariationParams#n)
- [response\_format](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Images.ImageCreateVariationParams#response_format)
- [size](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Images.ImageCreateVariationParams#size)
- [user](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Images.ImageCreateVariationParams#user)

## Properties

### image

• **image**: [`Uploadable`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E#uploadable)

The image to use as the basis for the variation(s). Must be a valid PNG file,
less than 4MB, and square.

#### Defined in

node_modules/openai/resources/images.d.ts:47

___

### model

• `Optional` **model**: ``null`` \| `string` & {} \| ``"dall-e-2"``

The model to use for image generation. Only `dall-e-2` is supported at this
time.

#### Defined in

node_modules/openai/resources/images.d.ts:52

___

### n

• `Optional` **n**: ``null`` \| `number`

The number of images to generate. Must be between 1 and 10. For `dall-e-3`, only
`n=1` is supported.

#### Defined in

node_modules/openai/resources/images.d.ts:57

___

### response\_format

• `Optional` **response\_format**: ``null`` \| ``"url"`` \| ``"b64_json"``

The format in which the generated images are returned. Must be one of `url` or
`b64_json`.

#### Defined in

node_modules/openai/resources/images.d.ts:62

___

### size

• `Optional` **size**: ``null`` \| ``"256x256"`` \| ``"512x512"`` \| ``"1024x1024"``

The size of the generated images. Must be one of `256x256`, `512x512`, or
`1024x1024`.

#### Defined in

node_modules/openai/resources/images.d.ts:67

___

### user

• `Optional` **user**: `string`

A unique identifier representing your end-user, which can help OpenAI to monitor
and detect abuse.
[Learn more](https://platform.openai.com/docs/guides/safety-best-practices/end-user-ids).

#### Defined in

node_modules/openai/resources/images.d.ts:73
