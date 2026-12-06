---
title: 'How far can an LLM router go? Part 0: the plan'
description: 'A six-week experiment to measure how much an LLM router can save, and how well it scales on Baseten'
pubDate: 'Dec 06 2026'
tags: ['AI', 'Inference', 'Career']
---

I want to answer two questions. How much can an LLM router lower cost without a drop in quality? And how well does it scale when the traffic grows? For the next six weeks, I will run experiments to find out, and I will publish the results each week. This post is the plan.

### Why I am doing this

The AI industry changes fast, and I am excited to watch it change. A large part of that change is inference, the work of running a trained model to answer requests. Companies like [Baseten](https://www.baseten.co) build platforms that run open models in production, fast and at low cost. The more I read about how they do it, the more curious I got.

I am a backend engineer. I think about cost, latency, and scale every day. AI products have the same problems, at a larger size. For example, most AI apps send every prompt to the largest and most expensive model. Many prompts are easy, so teams pay large-model prices for small-model work.

I want to know what happens between sending a prompt and getting an answer back, not only how to call an API. Here is the path one prompt takes:

<img class="diagram" src="/diagrams/prompt-lifecycle.svg" alt="A prompt goes through the API and queue, batching, and tokenizing, then runs on a GPU in two phases, prefill and decode, and streams back as text." />

Each step on that path decides some of the cost and the speed. With this plan, I will train, measure, and serve models myself, and I will show each result with numbers. In week 5, I will deploy on Baseten with their open-source tool, Truss, so I can learn their workflow from the inside.

### What I am building

The final project is a smart router. A router is a small model that sends each prompt to the cheapest model that gives a good answer. My router will have three routes:

1. Easy: a small LLM answers the prompt.
2. Plannable: a large LLM writes a short plan. A small LLM does the work from the plan.
3. Hard: the large LLM does the full task.

My own model will select the route. I will train it to rate the difficulty of a prompt in about 10 milliseconds.

<img class="diagram" src="/diagrams/router-flow.svg" alt="A prompt goes to my difficulty predictor, which sends it to one of three routes: easy to a small LLM, plannable to a large LLM that plans and a small LLM that does the work, and hard to the large LLM." />

The project will answer one question. When is "plan with a large model, do the work with a small model" better than "do all the work with the large model"? I will measure the cost, the quality, and the latency of each route.

### Why a small model is faster

A model writes its answer one token at a time. This phase is called decode. For each token, the GPU must read all the weights of the model from memory, and that read is the slow part. A small model has far fewer weights to read, so each token comes faster and costs less. So the router will do more than pick a cheaper price. It will also send easy prompts to the model that decodes faster. In week 6, I will measure the time per token for a small and a large LLM on the same GPU, to see how big that difference is.

### The outline, week by week

| Week | Topic | What I will build |
|------|-------|--------------|
| 1 | Model types | I will compare four kinds of text classifiers on sentences that are hard to classify, such as sarcasm. |
| 2 | Evals and labels | I will run about 2,000 prompts through a small, a medium, and a large LLM. Then I will label each prompt easy, plannable, or hard. |
| 3 | Serving basics | I will put my first model API in a Docker container and load test it. |
| 4 | Training | I will fine-tune a small model on my labels. This model will be the difficulty predictor. |
| 5 | Deployment | I will deploy the difficulty predictor on Baseten with [Truss](https://github.com/basetenlabs/truss). |
| 6 | The router | I will connect the predictor and the three routes, add a simple UI, and measure each route. |

Some terms from the table:

- Fine-tune: train an existing model more, on your own data.
- Load test: send many requests to a service at the same time to measure its speed.
- Truss: an open-source tool from Baseten that packages a model and deploys it.

### How I work

Each week has the same four parts. I learn one concept, build one experiment, commit the results, and write one post. All the code and results will go in my [models repo](https://github.com/chethanagopinath/models).

I write these posts in plain English. I use the rules from [Simple English](https://github.com/AminBlg/SimpleEnglish), which come from ASD-STE100, the controlled English that aerospace uses for its manuals.

If a week is late, I make the experiment smaller. I do not skip the post.
