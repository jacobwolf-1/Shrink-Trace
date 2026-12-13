# Shrink Trace: Quantizing Network Trace Embeddings for Similarity Search

Jacob Wolf, Carson Stanton-Sharpless, and Finley Horrowitz

## Introduction

Pretrained encoders turn network traces into embeddings that let us find related flows. Storing a full-precision embedding for every flow can take considerable space when the collection reaches millions of traces. Quantization uses fewer bits per vector so the same storage budget can hold more flows. A search system can also use the compressed index to find candidates and rerank them with the original vectors.

**Research question.** How much can we compress network trace embeddings before search quality deteriorates? We measure how compression and reranking affect the quality of the first ten results, index size, and query time.

## Methods

### Data and embeddings

We used the ISCX VPN-nonVPN 2016 dataset. We labeled captures from their filenames, split them into flows with netFound's preprocessing tools, and kept up to 1,000 flows per class with at least three packets each. The resulting corpus has 8,756 flows in 37 classes defined by traffic category, application, and VPN status. Pretrained netFound-base (`snlucsb/netFound-base` revision `b812e62`, netFound code `6baa0b4`) produced one 768-dimensional `float32` embedding per flow by averaging start-of-burst representations with padding masked.

[make_embeddings.ipynb](make_embeddings.ipynb) generates [embeddings.npy](data/embeddings.npy) and [labels.csv](data/labels.csv). The CSV's `idx` identifies the corresponding embedding row. The raw capture download requires registration on the dataset site. Most VPN captures use raw IP, so preprocessing adds an Ethernet header before the netFound filter.

### Quantization and search

We normalized each embedding to unit length and used exact `float32` search as the baseline. We compared three quantization methods in FAISS.

| Method | Representation | Search distance |
| --- | --- | --- |
| Scalar (`int8`, `int4`) | Store a bin ID for each coordinate, with 256 bins for `int8` and 16 for `int4` | Squared Euclidean distance using the quantized database vectors |
| Binary (1 bit) | Store whether each coordinate is above its corpus mean | Hamming distance between codes |
| Product quantization (PQ) | Split the vector into $M$ blocks and store one centroid ID per block from a 256-centroid codebook. We tested 11 values of $M$ from 8 to 384. | Sum of squared distances from each query block to the stored centroid |

### Evaluation

We sampled 1,000 queries from the indexed corpus, excluded each query's own ID, and fitted quantizers on the indexed corpus. Search-only runs return the best ten by the compressed distance. Reranked runs retrieve 100 candidates, rescore them using cosine similarity on the original `float32` vectors, and return the best ten.

- **Tie-aware recall@10** counts returned neighbors whose cosine similarity reaches the exact tenth neighbor's score within a tolerance of $10^{-5}$.
- **Cosine loss** is the per-query drop in mean cosine similarity from the exact top ten to the returned top ten. **Label agreement** measures how often returned neighbors share the query's class, category, application, or VPN status.
- **Index size** is serialized bytes per vector, including quantizer parameters. **Query time** is batch-averaged milliseconds per query. For reranking, the timing includes shortlist search and rescoring. Index sizes exclude the original vectors required for rescoring.

## Results

### Storage and recall

`int8` retained 99.75% recall at roughly one-quarter of the exact index size, and `int4` retained 95.70% at roughly one-eighth. Binary codes use exactly $1/32$ of the storage of the original `float32` vectors. After index overhead, binary and PQ at $M=8$ both saved about 97% of serialized index storage, but binary retained more search-only recall. Reranking brought both above 97% recall.

| Method | Code bytes/vector | Index bytes/vector | Search-only recall@10 | Reranked recall@10 |
| --- | ---: | ---: | ---: | ---: |
| Exact `float32` | 3,072 | 3,072.0 | 100.00% | — |
| Scalar `int8` | 768 | 768.7 | 99.75% | 100.00% |
| Scalar `int4` | 384 | 384.7 | 95.70% | 100.00% |
| Binary (1 bit) | 96 | 96.4 | 79.31% | 99.19% |
| PQ, $M=8$ | 8 | 97.8 | 49.53% | 97.96% |
| PQ, $M=96$ | 96 | 185.8 | 81.79% | 99.98% |

![Recall at 10 versus serialized index size, before and after reranking](assets/storage_vs_recall.png)

### Query time

In the eight-thread FAISS run, exact search took 0.0156 ms per query. Search alone took 0.0119 ms for binary and 0.0082 ms for PQ at $M=8$. With reranking, those times rose to 0.0939 ms and 0.0808 ms. Every compressed configuration with reranking took longer than exact search in this batch benchmark.

![Recall at 10 versus batch-averaged query time, before and after reranking](assets/query_time_vs_recall.png)

### Binary label agreement and cosine loss

An independent binary search reproduction on the same embeddings and queries matched the FAISS recall before and after reranking. Combined-class agreement was 52.82% for exact search, 52.33% for binary search, and 52.78% after reranking. The category, application, and VPN agreement rates each changed by less than half a percentage point between exact search and binary search alone.

![Change in binary search label agreement relative to exact search, in percentage points](assets/binary_label_agreement.png)

Before reranking, binary search had a mean cosine loss of 0.00195, a 95th-percentile loss of 0.00940, and a 99th-percentile loss of 0.02464. After reranking, the 99th-percentile loss fell to 0.00076, and at least 95% of queries had zero measured loss.

![Share of binary search queries above each cosine-loss threshold, before and after reranking](assets/binary_cosine_loss.png)

## Reproduce the benchmark

From the repository root, install dependencies in a clean Python environment with `python -m pip install -r requirements.txt`. Open [Shrink_Trace.ipynb](Shrink_Trace.ipynb), select that environment as the kernel, and run all cells from a fresh kernel. The included embeddings and labels are sufficient to run the benchmark. Query timings vary by machine and runtime.

## References

- Canadian Institute for Cybersecurity, University of New Brunswick. [ISCX VPN-nonVPN 2016](https://www.unb.ca/cic/datasets/vpn.html). The dataset permits redistribution with citation.
- G. Draper-Gil, A. H. Lashkari, M. Mamun, and A. A. Ghorbani. “Characterization of Encrypted and VPN Traffic Using Time-Related Features.” *ICISSP*, 2016, pp. 407–414.
