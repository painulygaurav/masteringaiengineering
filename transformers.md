# **Hugging Face Transformers Library & Pipeline Module**

## **1. Transformers Library**

**Hugging Face Transformers** is a Python library that provides pre-trained models for Natural Language Processing (NLP), Computer Vision, Audio, and Multimodal AI tasks.

It allows developers to use pre-trained models without building and training them from scratch.

**Common use cases:**

- Text classification (sentiment analysis)
- Text generation
- Question answering
- Text summarization
- Translation
- Named Entity Recognition (NER)
- Image classification
- Speech recognition

### **Key components**

| Component      | Purpose                                       |
| -------------- | --------------------------------------------- |
| Models         | Pre-trained neural network models             |
| Tokenizers     | Convert text into tokens and numerical IDs    |
| Pipelines      | High-level API to perform AI tasks easily     |
| Trainer        | Simplifies model fine-tuning                  |
| Configurations | Model architecture and configuration settings |

### **Installation**

```
pip install transformers torch
```

## **2. Pipeline Module**

The `pipeline` API is a high-level abstraction provided by Hugging Face Transformers.

It simplifies the process of using pre-trained models by handling:

- Tokenization
- Model loading
- Model inference
- Post-processing results

Instead of manually managing each step, you can perform an AI task with just a few lines of code.

### **Architecture**

**Input text**

"I love Python"

**Tokenizer**

Text → Token IDs

**Pre-trained Model**

Neural network inference

**Post-processing**

Convert model output into readable results

**Output**

Sentiment: Positive

### **Basic syntax**

```
from transformers import pipelineclassifier = pipeline("sentiment-analysis")result = classifier("I love learning AI!")print(result)
```

Possible output:

```
[{    'label': 'POSITIVE',    'score': 0.9998}]
```

Here:

- `pipeline()` creates a task-specific pipeline.
- `"sentiment-analysis"` specifies the task.
- `classifier()` performs inference.
- `score` represents the model's confidence score.

## **3. Common Pipeline Tasks**

| Task                     | Pipeline identifier        | Purpose                                    |
| ------------------------ | -------------------------- | ------------------------------------------ |
| Sentiment analysis       | `sentiment-analysis`       | Detect positive/negative sentiment         |
| Text generation          | `text-generation`          | Generate text                              |
| Summarization            | `summarization`            | Summarize documents                        |
| Translation              | `translation`              | Translate text                             |
| Question answering       | `question-answering`       | Answer questions from context              |
| NER                      | `ner`                      | Identify entities                          |
| Fill mask                | `fill-mask`                | Predict masked words                       |
| Zero-shot classification | `zero-shot-classification` | Classify without task-specific fine-tuning |

### **Examples**

**A. Text generation**

```
from transformers import pipelinegenerator = pipeline("text-generation")result = generator(    "Artificial Intelligence is",    max_new_tokens=50)print(result)
```

**B. Summarization**

```
summarizer = pipeline("summarization")result = summarizer(    "Long text that needs to be summarized...")print(result)
```

**C. Question answering**

```
qa = pipeline("question-answering")result = qa(    question="What is Python?",    context="Python is a high-level programming language.")print(result)
```

**D. Zero-shot classification**

```
classifier = pipeline("zero-shot-classification")result = classifier(    "I enjoy building AI applications",    candidate_labels=["technology", "sports", "politics"])print(result)
```

## **4. How Pipeline Loads Models**

By default, Hugging Face can automatically select a suitable default model for a supported task.

You can also explicitly specify a model.

```
classifier = pipeline(    task="sentiment-analysis",    model="distilbert/distilbert-base-uncased-finetuned-sst-2-english")
```

You can specify the execution device:

```
classifier = pipeline(    "sentiment-analysis",    model="distilbert/distilbert-base-uncased-finetuned-sst-2-english",    device=-1)
```

| Device     | Value |
| ---------- | ----- |
| CPU        | `-1`  |
| First GPU  | `0`   |
| Second GPU | `1`   |

## **5. Pipeline vs Direct Model Usage**

| Pipeline API               | Direct Model API         |
| -------------------------- | ------------------------ |
| High-level abstraction     | Low-level control        |
| Minimal code               | More implementation code |
| Automatic tokenization     | Manual tokenization      |
| Automatic post-processing  | Manual output processing |
| Good for quick prototyping | Good for customization   |

**Direct model usage example:**

```
from transformers import AutoTokenizer, AutoModelForSequenceClassificationmodel_name = "distilbert/distilbert-base-uncased-finetuned-sst-2-english"tokenizer = AutoTokenizer.from_pretrained(model_name)model = AutoModelForSequenceClassification.from_pretrained(model_name)inputs = tokenizer("I love Python!", return_tensors="pt")outputs = model(**inputs)
```

Here, you manually control tokenization and model execution.

## **6. Important Concepts to Remember**

- **Hugging Face:** Platform and ecosystem for sharing and using AI models.
- **Transformers:** Python library for loading, training, and running transformer-based models and other supported architectures.
- **Pipeline:** High-level API that simplifies model inference.
- **Tokenizer:** Converts input text into numerical representations.
- **Pre-trained model:** A model already trained on a dataset.
- **Inference:** Using a trained model to generate predictions.
- **Fine-tuning:** Further training a pre-trained model on a specific dataset or task.

### **Interview quick revision**

1. What is Hugging Face Transformers?
2. What is the difference between a pipeline and a model?
3. What does a tokenizer do?
4. What happens internally when you call `pipeline()`?
5. What is the difference between inference and fine-tuning?
6. Why would you use `AutoTokenizer` and `AutoModel` instead of a pipeline?

**My recommendation:** For Applied AI Engineering, understand the Pipeline API first, but gradually learn `AutoTokenizer`, `AutoModel`, model loading, inference, and fine-tuning. These are important when building production AI applications.
