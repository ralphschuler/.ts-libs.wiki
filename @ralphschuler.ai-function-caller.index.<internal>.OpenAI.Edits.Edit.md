# Interface: Edit

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Edits](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits).Edit

## Table of contents

### Properties

- [choices](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit#choices)
- [created](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit#created)
- [object](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit#object)
- [usage](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit#usage)

## Properties

### choices

• **choices**: [`Choice`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Edits.Edit.Choice)[]

A list of edit choices. Can be more than one if `n` is greater than 1.

#### Defined in

node_modules/openai/resources/edits.d.ts:19

___

### created

• **created**: `number`

The Unix timestamp (in seconds) of when the edit was created.

#### Defined in

node_modules/openai/resources/edits.d.ts:23

___

### object

• **object**: ``"edit"``

The object type, which is always `edit`.

#### Defined in

node_modules/openai/resources/edits.d.ts:27

___

### usage

• **usage**: [`CompletionUsage`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Completions.CompletionUsage)

Usage statistics for the completion request.

#### Defined in

node_modules/openai/resources/edits.d.ts:31
