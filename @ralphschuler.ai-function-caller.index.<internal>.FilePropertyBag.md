# Interface: FilePropertyBag

[index](../wiki/@ralphschuler.ai-function-caller.index).[\<internal\>](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E).FilePropertyBag

## Hierarchy

- [`BlobPropertyBag`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobPropertyBag)

  ↳ **`FilePropertyBag`**

## Table of contents

### Properties

- [lastModified](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FilePropertyBag#lastmodified-1)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.FilePropertyBag#type-1)

## Properties

### lastModified

• `Optional` **lastModified**: `number`

The last modified date of the file as the number of milliseconds since the Unix epoch (January 1, 1970 at midnight). Files without a known last modified date return the current date.

#### Defined in

node_modules/formdata-node/@type/File.d.ts:29

___

### type

• `Optional` **type**: `string`

The [`MIME type`](https://developer.mozilla.org/en-US/docs/Glossary/MIME_type) of the data that will be stored into the blob.
The default value is the empty string, (`""`).

#### Inherited from

[BlobPropertyBag](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobPropertyBag).[type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.BlobPropertyBag#type-1)

#### Defined in

node_modules/formdata-node/@type/Blob.d.ts:19
