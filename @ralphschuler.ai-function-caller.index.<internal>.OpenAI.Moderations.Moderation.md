# Interface: Moderation

[OpenAI](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI).[Moderations](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations).Moderation

## Table of contents

### Properties

- [categories](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations.Moderation#categories)
- [category\_scores](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations.Moderation#category_scores)
- [flagged](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations.Moderation#flagged)

## Properties

### categories

• **categories**: [`Categories`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations.Moderation.Categories)

A list of the categories, and whether they are flagged or not.

#### Defined in

node_modules/openai/resources/moderations.d.ts:14

___

### category\_scores

• **category\_scores**: [`CategoryScores`](../wiki/@ralphschuler.ai-function-caller.index.%3Cinternal%3E.OpenAI.Moderations.Moderation.CategoryScores)

A list of the categories along with their scores as predicted by model.

#### Defined in

node_modules/openai/resources/moderations.d.ts:18

___

### flagged

• **flagged**: `boolean`

Whether the content violates
[OpenAI's usage policies](/policies/usage-policies).

#### Defined in

node_modules/openai/resources/moderations.d.ts:23
