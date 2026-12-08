# Shrink-Trace

Group members -> Jacob Wolf, Carson Stanton-Sharpless, Finley Horrowitz

Proposal:

Project Title: Shrink Trace: Quantizing Network Trace Embeddings for Similarity Search

Project Summary

There are already strong encoders that turn network traces into embedding vectors, and those embeddings are useful for things like finding related traces. The problem is storage. Full precision embeddings take up a lot of memory once you have millions of traces, which makes large scale search expensive. Quantization shrinks each vector down to less bits so you can store more traces in the same memory, then do a fast search over the compressed vectors and rerank the top candidates with the full versions. So our research question is: how much can we compress trace embeddings before search quality deteriorates?edu

Data

We plan to use public network trace datasets with labels, like CIC-IDS2017 and UNSW-NB15 (attack/benign traffic) and ISCX VPN-nonVPN (application traffic).

Machine Learning

We won’t train a new encoder. Instead we’ll take an existing pretrained traffic encoder (either ET-BERT or netFound) to generate embeddings. Then we’ll apply known quantization methods at increasing levels of compression: scalar quantization (float32 to int8 and int4), binary quantization (1 bit per dimension, about 32x smaller), and product quantization through FAISS.

Evaluation

Our ground truth is exact nearest-neighbor search on the full float32 embeddings. For each quantization level we’ll measure recall@k against that ground truth, memory per vector, and query time. We’ll also check label agreement (do the top-k neighbors share the query’s class?). The main result will be a recall vs. bits-per-vector curve for each method, with and without reranking.

Learning Objective

We want to find the point where more compression starts costing real recall. We’re also curious whether trace embeddings hold up to quantization as well as text embeddings do, since network data has pretty different structure. More generally, we expect to get hands-on with embedding search, FAISS, and the trade-offs behind real vector databases.

Group Members

Jacob: Data preprocessing and generating embeddings with the pretrained encoder.

Carson: Implementing quantization methods and the search pipeline.

Finley: Evaluation, plots, and writeup.

Question
We just wanted to ask if there would be compute allocated for the project?

