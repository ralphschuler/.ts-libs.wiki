# Interface: FileCitation

[MessageContentText](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentText).[Text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentText.Text).FileCitation

A citation within the message that points to a specific quote from a specific
File associated with the assistant or the message. Generated when the assistant
uses the "retrieval" tool to search files.

## Table of contents

### Properties

- [end\_index](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentText.Text.FileCitation#end_index)
- [file\_citation](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentText.Text.FileCitation#file_citation)
- [start\_index](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentText.Text.FileCitation#start_index)
- [text](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentText.Text.FileCitation#text)
- [type](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentText.Text.FileCitation#type)

## Properties

### end\_index

• **end\_index**: `number`

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:73

___

### file\_citation

• **file\_citation**: [`FileCitation`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Beta.Threads.Messages.MessageContentText.Text.FileCitation.FileCitation)

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:74

___

### start\_index

• **start\_index**: `number`

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:75

___

### text

• **text**: `string`

The text in the message content that needs to be replaced.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:79

___

### type

• **type**: ``"file_citation"``

Always `file_citation`.

#### Defined in

node_modules/openai/resources/beta/threads/messages/messages.d.ts:83
