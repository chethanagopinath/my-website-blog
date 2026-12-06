---
title: 'What I learned testing my first Hugging Face model'
description: 'Running an emotion classifier, breaking it with sarcasm, and comparing classifiers, typed decision models and LLMs'
pubDate: 'Dec 05 2026'
heroImage: '/first-hugging-face-model-hero.png'
---

I have been confused about what to study in AI. I don't want to do prompt engineering, and I am not interested in building frontier models. What I want to understand is how people build real apps on top of models, and how they run them at scale.

So I stopped reading and started a small repo: [models](https://github.com/chethanagopinath/models). Each experiment is small and runs on its own. This post is about the first one.

### The experiment

I picked an open emotion model from Hugging Face: `j-hartmann/emotion-english-distilroberta-base`. It reads a sentence and picks one of 7 emotions: anger, disgust, fear, joy, neutral, sadness or surprise.

The code is tiny:

```python
from transformers import pipeline

classifier = pipeline(
    "text-classification",
    model="j-hartmann/emotion-english-distilroberta-base",
    top_k=3,
)

while True:
    text = input("> ")
    for result in classifier(text)[0]:
        print(f"  {result['label']:<10} {result['score']:.2f}")
```

The first run downloads the model (about 330 MB). After that it loads from a cache in a few seconds.

### The results

| Input | Top result | What it tells me |
|-------|-----------|------------------|
| This is nice | joy 0.92 | Clear sentences are easy. |
| ugh | disgust 0.53 | One word gives little context, so the scores spread out. |
| Why is the world in a constantly changing state | surprise 0.58 | "Why" questions look like surprise. There is no label for curious or tired. |
| Oh great, another Monday | joy 0.92 | Sarcasm fails. The model reads "great", not the tone. |
| I got the job but I will miss my team | sadness 0.99 | Mixed feelings collapse into one label. |

The last two were my favourite. They show what a model really is.

### What I learned

**A model only knows its labels and its training data.** It does not understand meaning like people do. This model was fine-tuned on about 20,000 labeled English sentences. Sarcasm needs tone and context, and it never learned that.

**Single-label models make emotions compete.** The scores always add up to 1, so joy and sadness fight and one wins. A multi-label model gives each emotion its own score, so both can be high.

**Non-English text breaks it.** The tokenizer cuts unknown words into small pieces and the model guesses. For other languages you need a multilingual model, like one built on XLM-RoBERTa.

### Three kinds of models

While I was digging, I found a newer kind of model and it helped me see the bigger picture.

| | Fixed classifier | Typed decision model | LLM |
|---|---|---|---|
| Example | My emotion model | Laya, Jev | Claude, GPT |
| Labels | Set at training time | Set by me in each request | No labels, writes any text |
| Size | Small | Medium | Very large |
| Speed and cost | Very fast, almost free | Fast, cheap | Slower, more expensive |
| Reasoning | None | A little | Strong |

[Laya](https://huggingface.co/convaiinnovations/laya) is an open typed decision model. You give it text plus questions like "How urgent is this? today, this week, later", and it returns probabilities in one fast pass. Jev is a similar hosted model from TypeSafe AI. An [early review of these models](https://arxiv.org/pdf/2609.32160) says the speed and cost gains are real, but the accuracy gains are not proven yet, and the probabilities need recalibration. So: test before you trust.

LLMs are general because of scale. They learn from trillions of tokens, then get post-training to follow instructions. Small models still win when the job is narrow and the volume is high.

The pattern I keep seeing in real systems: a small, fast model handles most cases, and only the unsure ones go to an LLM or a person.

### What's next

Next I want to build a small task prioritizer. Laya sorts tasks by urgency and impact, and anything it is unsure about goes to an LLM. I also want to serve the emotion model behind an API and load test it, to see what "scale" really means.

I'll keep logging results in the [repo](https://github.com/chethanagopinath/models).
