# Analysis

## Layer 2, Head 2

This attention head appears to capture a positional relationship where each token attends strongly to the token immediately preceding it in the sentence. This helps the model track local word order and adjacent context.

Example Sentences:
- We turned down a narrow lane and passed through a small [MASK].
- Then I picked up a [MASK] from the table.

## Layer 8, Head 10

This attention head appears to focus on the relationship between verbs and their direct objects or prepositional complements, where object nouns attend back to the main action verb in the clause.

Example Sentences:
- Then I picked up a [MASK] from the table.
- She gave the [MASK] to her friend after class.