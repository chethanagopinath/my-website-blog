---
title: 'What I am building in the next six weeks, and why'
description: 'A six-week plan to train, serve, and deploy open models, from one Hugging Face model to a smart LLM router on Baseten'
pubDate: 'Dec 06 2026'
---

For the next six weeks, I train, serve, and deploy open models. I start with one model on my laptop. I finish with a smart LLM router that runs on Baseten. This post is the outline. Each week, I publish one post with the results.

### Why I am doing this

Most AI apps send every prompt to the largest and most expensive model. Many prompts are easy, so teams pay large-model prices for small-model work.

I am a backend engineer. I think about cost, latency, and scale every day. AI products have the same problems. I want to know what happens below the API call, not only how to call it.

This plan makes me train, measure, and serve models myself. It also makes me show each result with numbers.

### What I am building

The final project is a smart router. A router is a small model that sends each prompt to the cheapest model that gives a good answer. My router has three routes:

1. Easy: a small LLM answers the prompt.
2. Plannable: a large LLM writes a short plan. A small LLM does the work from the plan.
3. Hard: the large LLM does the full task.

My own model selects the route. I train it to rate the difficulty of a prompt in about 10 milliseconds.

The project answers one question. When is "plan with a large model, do the work with a small model" better than "do all the work with the large model"? I measure the cost, the quality, and the latency of each route.

### The outline, week by week

| Week | Topic | What I build |
|------|-------|--------------|
| 1 | Model types | I compare four kinds of text classifiers on sentences that are hard to classify, such as sarcasm. |
| 2 | Evals and labels | I run about 2,000 prompts through a small, a medium, and a large LLM. Then I label each prompt easy, plannable, or hard. |
| 3 | Serving basics | I put my first model API in a Docker container and load test it. |
| 4 | Training | I fine-tune a small model on my labels. This model is the difficulty predictor. |
| 5 | Deployment | I deploy the difficulty predictor on Baseten with [Truss](https://github.com/basetenlabs/truss). |
| 6 | The router | I connect the predictor and the three routes, add a simple UI, and measure each route. |

Some terms from the table:

- Fine-tune: train an existing model more, on your own data.
- Load test: send many requests to a service at the same time to measure its speed.
- Truss: an open-source tool from Baseten that packages a model and deploys it.

### How I work

Each week has the same four parts. I learn one concept, build one experiment, commit the results, and write one post. All the code and results go in my [models repo](https://github.com/chethanagopinath/models).

I write these posts in plain English. I use the rules from [Simple English](https://github.com/AminBlg/SimpleEnglish), which come from ASD-STE100, the controlled English that aerospace uses for its manuals.

If a week is late, I make the experiment smaller. I do not skip the post.
