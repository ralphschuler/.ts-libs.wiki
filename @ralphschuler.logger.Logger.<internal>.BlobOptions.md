# Interface: BlobOptions

[Logger](../wiki/@ralphschuler.logger.Logger).[\<internal\>](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E).BlobOptions

## Table of contents

### Properties

- [encoding](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.BlobOptions#encoding)
- [type](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E.BlobOptions#type)

## Properties

### encoding

• `Optional` **encoding**: [`BufferEncoding`](../wiki/@ralphschuler.logger.Logger.%3Cinternal%3E#bufferencoding)

**`Default`**

```ts
'utf8'
```

#### Defined in

node_modules/@types/node/buffer.d.ts:133

___

### type

• `Optional` **type**: `string`

The Blob content-type. The intent is for `type` to convey
the MIME media type of the data, however no validation of the type format
is performed.

#### Defined in

node_modules/@types/node/buffer.d.ts:139
