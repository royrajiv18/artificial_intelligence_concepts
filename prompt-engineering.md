// Prompt Engineering 
A strong prompt usually contains these building blocks:
1. Role

2. Goal or Task

3. Context

4. Input Data

5. Constraint

6. Output Format

Types - 
1. Instruction-based prompting - means telling the model clearly what to do
2. Zero-shot prompting - means giving only the task instructions, with no examples
3. Few-shot prompting - means giving the task instruction plus a small number of examples to demonstrate the expected pattern

Terminologies used - 
Prompt, instruction, Context, Example Pair, Constraint, Output schema, token
  --Temperature - A model setting controlling creativity or randomness. Lower values are usually better for deterministic tasks like extraction or classification.

How to choose the right prompting strategy - 
  --zero shot- task is straightforward, instruction is clear, you want the fastest setup, consistency requirements are moderate. Ex - Summarization, headline generation, basic classification
  -- instruction based prompting - you need tone, structure or role guidance, o/p style matters, you want behavior controlled by explicit directions. Ex - rewriting text professionally, generating beginner friendly explanations, formatting as bullets or tables
  -- few shot - o/p shape is inconsistent, the task is nuanced, examples clarify what "good o/p" looks like, categories or formatting are subtle. Ex - support ticket labelling, domaiin specific extraction, specialized text transformation
  -- structured o/p prompting - code depends on exact fields, responses are stored or processed programmatically, reliability matters more than creative freedom. Ex - workflow automation, dashboards, ticket routing, report generation
  -- 
