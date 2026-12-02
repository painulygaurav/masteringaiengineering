# Hugging Face
## Agenda
### Hugging Face Pipelines
### Building projects with Huggingface Pipelines
### Working with closed-source models

`transformer` library: helps you loan models directly from Hugging face.

**What is pipeline?**
Example: If you want to do a Text Generation task.
You load SLM/LLM model -> 

Raw text > tokenized > token IDs > Embeddings > Positional encoding > self attention > Stacked layers > Output logits

there are a lot of intermediate steps. These are different modules.

Similarly we have Hugging face pipelines.

Pipeline 1 example:
# 1. Sentiment Analysis
