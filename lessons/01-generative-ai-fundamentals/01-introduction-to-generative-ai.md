# Lecture: Introduction to Generative AI

## Overview
Generative AI creates new content such as text, images, audio, video, code, and synthetic data. It sits inside a nested field: AI contains machine learning, which contains deep learning, which contains generative AI.

## Key Points
- **Predictive vs. generative:** Predictive AI picks a label or number from fixed options (for example, fraud yes/no). Generative AI produces new content (for example, a drafted reply or image).
- **Multimodal models:** Current frontier models can read images, answer in text, write code, and sometimes produce audio or video in one session.
- **Business use cases:** The lecture cites customer examples in customer service, document intelligence, content and search, and developer productivity (for example, Experian, First American, Scribd, and Novo Nordisk).
- **Foundation models and LLMs:** A foundation model is a broad pretrained model. A large language model (LLM) is a foundation model specialized for language. All LLMs are foundation models, but not all foundation models are LLMs.
- **Proprietary vs. open-weight:** Examples of proprietary models are GPT, Claude, and Gemini. Examples of open-weight models are Llama, Gemma, and Qwen.
- **How an LLM answers:** The prompt is split into tokens, each token becomes an embedding (a vector), the Transformer weighs each token against the others, and the model predicts the next token, one at a time. An LLM predicts text. It does not look up facts unless you supply them.
- **Choosing a model:** Weigh privacy, quality (test on your own data), cost per query, and latency.
- **Adapting models to your data:** Context engineering (changing what the model sees) is the primary approach. Retrieval Augmented Generation (RAG) is the highest-leverage form of it. Fine-tuning and pre-training are rare and used only when changing context is not enough.
- **Agents:** Classic RAG runs one fixed retrieve-then-generate step. An agent loops through reason, act, and observe, and decides for itself when to search again or stop.

## Takeaway
Generative AI creates content, LLMs predict tokens rather than retrieving facts, and most teams should adapt models through context rather than training them.
