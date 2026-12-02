
# Sparse Retrieval Engine & Index Compression

A hands-on Information Retrieval project implementing sparse retrieval, inverted indexing, TF-IDF ranking, and posting list compression from scratch.

This project explores the fundamental data structures and algorithms behind traditional search engines and evaluates the storage efficiency and computational overhead of index compression.

## 1. Project Overview

Sparse retrieval represents documents and queries using term-based features.

An inverted index enables efficient access to documents containing specific terms, while ranking methods such as TF-IDF and cosine similarity estimate document relevance.

As document collections grow, posting lists can require substantial storage. Index compression reduces storage requirements by exploiting the distribution of document IDs.

This project investigates three questions:

1. How can a sparse retrieval engine be implemented from scratch?
2. How can documents be ranked using TF-IDF and cosine similarity?
3. How effectively can D-Gap and Variable-Byte encoding reduce posting list storage requirements?

## 2. Implementation

The project is organized into two Jupyter Notebooks.

### Notebook 01: Build Inverted Index

**File:** [01_build_inverted_index.ipynb](notebooks/01_build_inverted_index.ipynb)

Implements the fundamental components of sparse retrieval using a small collection of seven documents.

Key components:

- Text preprocessing and tokenization
- Inverted index construction
- Single-term retrieval
- Boolean AND retrieval using two-pointer posting list intersection
- Term Frequency (TF) and Inverse Document Frequency (IDF)
- TF-IDF weighting and L2 normalization
- Cosine similarity and Top-K ranking
- D-Gap encoding and decoding
- Variable-Byte encoding and decoding
- Lossless reconstruction verification

### Notebook 02: Compression Experiment

**File:** [02_compression_experiment.ipynb](notebooks/02_compression_experiment.ipynb)

Extends the compression implementation to a larger, real-world document collection.

Key components:

- Loading and preprocessing the 20 Newsgroups dataset
- Inverted index construction for 1,000 documents
- Posting list compression using D-Gap and Variable-Byte encoding
- Compression ratio and storage reduction evaluation
- Encoding and decoding runtime benchmarking
- Warm-up runs and repeated measurements
- Lossless reconstruction verification

## 3. Retrieval Methods

### 3.1 Inverted Index

An inverted index maps each term to a sorted list of document IDs containing that term.

This enables direct access to matching documents without scanning the entire document collection.

### 3.2 Boolean Retrieval

Boolean AND retrieval identifies documents containing all query terms by intersecting their posting lists.

A two-pointer algorithm is used to intersect two sorted posting lists.

For posting lists of lengths m and n:

- Time complexity: O(m + n)
- Auxiliary space complexity: O(1), excluding the output list

### 3.3 TF-IDF Ranking

TF-IDF assigns weights to terms based on their frequency within a document and their rarity across the document collection.

The resulting sparse document and query vectors are L2-normalized.

Cosine similarity is then computed using the inner product of normalized vectors.

Documents are ranked by their similarity scores, and the Top-K results are returned.

## 4. Index Compression

### 4.1 D-Gap Encoding

D-Gap encoding replaces absolute document IDs with differences between consecutive document IDs.

Example:

- Original posting list: [1, 3, 4, 6]
- D-Gap representation: [1, 2, 1, 2]

This transformation produces smaller integer values that can be encoded more efficiently.

### 4.2 Variable-Byte Encoding

Variable-Byte encoding represents integers using a variable number of bytes.

Each byte contains seven data bits and one termination bit.

Smaller integers require fewer bytes, making this technique particularly suitable for D-Gap encoded posting lists.

### 4.3 Compression Pipeline

Original Posting List → D-Gap Encoding → Variable-Byte Encoding

The decompression pipeline reverses these operations to reconstruct the original posting lists.

## 5. Dataset

The compression experiment uses a subset of the 20 Newsgroups dataset.

| Property | Value |
|---|---:|
| Dataset | 20 Newsgroups |
| Available Training Documents | 11,314 |
| Indexed Documents | 1,000 |
| Unique Terms | 19,216 |
| Total Posting Entries | 94,333 |

Document headers, footers, and quoted text are removed during dataset loading.

Text preprocessing includes lowercase conversion and regular expression-based tokenization.

## 6. Experimental Results

### 6.1 Posting List Compression

The uncompressed baseline assumes that each document ID requires four bytes using a 32-bit integer representation.

| Metric | Toy Collection | 20 Newsgroups |
|---|---:|---:|
| Documents | 7 | 1,000 |
| Uncompressed Size | 128 bytes | 377,332 bytes |
| Compressed Size | 32 bytes | 118,851 bytes |
| Compression Ratio | 0.2500 | 0.3150 |
| Storage Reduction | 75.00% | 68.50% |
| Compression Factor | 4.00x | 3.17x |

On the 20 Newsgroups collection, D-Gap and Variable-Byte encoding reduce the estimated posting list storage size by **68.50%**.

The compressed representation requires approximately 31.5% of the original fixed-width integer storage.

All posting lists are successfully reconstructed without information loss.

### 6.2 Runtime Benchmark

Encoding and decoding execution times are measured using Python's `time.perf_counter()`.

The final benchmark configuration consists of:

- 5 warm-up iterations
- 30 measured iterations
- Full inverted index processing per iteration
- Mean, median, and standard deviation reporting

| Metric | Encoding | Decoding |
|---|---:|---:|
| Mean Time | 147.0 ms | 121.6 ms |
| Median Time | 123.9 ms | 90.4 ms |
| Standard Deviation | 62.9 ms | 68.7 ms |

Decoding achieves lower mean and median execution times than encoding in the final benchmark.

Both operations exhibit runtime variability, highlighting the importance of repeated measurements and robust performance statistics.

The reported measurements reflect the local experimental environment and may vary across different hardware and software configurations.

### 6.3 Correctness Verification

The entire decoded inverted index is compared with the original inverted index.

All terms, document IDs, and posting list ordering are preserved.

**Lossless reconstruction: Verified**

## 7. Project Structure

```text
sparse-retrieval-engine/
├── notebooks/
│   ├── 01_build_inverted_index.ipynb
│   └── 02_compression_experiment.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

## 8. Installation and Usage

### Installation

Clone the repository:

```bash
git clone https://github.com/Weiting-Pan/sparse-retrieval-engine.git
cd sparse-retrieval-engine
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Launch JupyterLab:

```bash
jupyter lab
```

### Execution Order

Run the notebooks in the following order:

1. `01_build_inverted_index.ipynb`
2. `02_compression_experiment.ipynb`

The 20 Newsgroups dataset is downloaded automatically when the dataset-loading code is executed for the first time.

## 9. Key Findings

- Inverted indexes enable efficient term-based document retrieval.
- Sorted posting list intersection supports Boolean AND retrieval.
- TF-IDF and cosine similarity provide a baseline approach to ranked retrieval.
- D-Gap and Variable-Byte encoding substantially reduce estimated posting list storage requirements.
- Index compression introduces additional encoding and decoding costs.
- Repeated measurements provide a more informative performance evaluation than single-run timing.

## 10. Limitations and Future Work

### Limitations

- Ranked retrieval currently scores all documents rather than restricting scoring to candidate documents.
- Retrieval effectiveness has not been evaluated against ground-truth relevance judgments.
- The compression experiment uses only 1,000 documents.
- Storage measurements represent encoded posting list payload sizes rather than actual Python memory consumption.
- Vocabulary storage and index metadata are excluded from the compression measurements.
- Query latency using compressed posting lists is not evaluated.

### Future Work

- Implement more efficient candidate generation for ranked retrieval.
- Evaluate compression on larger document collections.
- Compare different integer compression techniques.
- Use compact binary representations for compressed posting lists.
- Measure actual index storage and runtime memory consumption.
- Investigate query processing directly on compressed indexes.
- Explore integration with dense retrieval for hybrid retrieval systems.

## 11. Technologies

- Python
- Scikit-learn
- Jupyter Notebook
- Regular Expressions
- Python Standard Library

## 12. References

- [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/)
- [20 Newsgroups Dataset](https://scikit-learn.org/stable/datasets/real_world.html#the-20-newsgroups-text-dataset)
