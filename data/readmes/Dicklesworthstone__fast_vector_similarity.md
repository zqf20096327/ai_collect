# Fast Vector Similarity Library

## Introduction

The Fast Vector Similarity Library is a high-performance Rust-based tool for efficiently computing similarity measures between vectors. It is ideal for data analysis, machine learning, and statistical tasks where comparing vectors is essential. The library now includes several advanced measures, performance optimizations, and Python bindings, allowing seamless integration with Python workflows.

## Features

### Similarity Measures

The library implements a range of classical and modern similarity measures, including:

1. **Spearman's Rank-Order Correlation (`spearman_rho`)**
2. **Kendall's Tau Rank Correlation (`kendall_tau`)** (optimized for faster computation with large datasets)
3. **Approximate Distance Correlation (`approximate_distance_correlation`)** (linear working storage)
4. **Jensen-Shannon Dependency Measure (`jensen_shannon_dependency_measure`)** (revised for improved utility in dependency measurement)
5. **Hoeffding's D Measure (`hoeffding_d`)**
6. **Normalized Mutual Information (`normalized_mutual_information`)** (newly introduced for analyzing variable dependence)
7. **Cosine Similarity (`cosine_similarity`)** (scale-safe directional similarity for embeddings)
8. **Full-Data Distance Correlation (`distance_correlation`)** (deterministic O(n log n) dependence measurement)
9. **Pearson Product-Moment Correlation (`pearson_correlation`)** (signed linear association after mean centering)

### Bootstrapping Technique

The library includes robust bootstrapping functionality to estimate the distribution of similarity measures. Bootstrapping offers improved confidence in the results by randomly resampling the dataset multiple times.

For each measure, the summary removes `floor(B / 4)` scores from each tail, where
`B` is the number of bootstrap replicates. It reports the mean and population
standard deviation of the remaining scores. Both tails lose the same number of
scores, including when `B` is not divisible by four; with two or three replicates,
all scores are retained.

### Performance Optimizations

Several enhancements have been introduced for optimal efficiency:

- **Parallel Processing**: Utilizing the `rayon` crate for parallel computation, ensuring that operations scale with the number of CPU cores.
- **Efficient Algorithms**: Algorithms like merge sort are used for inversion counting, which improves the speed of measures like Kendall's Tau.
- **Vectorized Operations**: Many functions leverage vectorized operations using the `ndarray` crate to maximize performance in Rust.

All-measure scalar and bootstrap requests share compatible preparation:
Spearman and Hoeffding reuse one pair of average-rank arrays. The same
dominance-count sweep computes Hoeffding's joint ranks and Kendall's exact
concordant, discordant, and tied pair counts. NMI and JSD
reuse discretized labels and marginal statistics. Single-measure requests keep
their scalar paths. The shared work preserves metric-specific random streams,
logical observation order, undefined-value conventions, and bootstrap summaries
and intervals.

### Benchmarking and Verification

The library now includes a benchmarking suite that verifies the correctness of the numerical results while measuring performance gains from recent improvements. This ensures that any changes in computational speed do not affect accuracy (except in intended changes like the Jensen-Shannon measure).

## Python Bindings

The Python interface exposes three JSON functions and reusable native search classes:

- `py_compute_vector_similarity_stats`: For computing various vector similarity measures.
- `py_compute_bootstrapped_similarity_stats`: For bootstrapping-based similarity calculations.
- `py_compute_batch_similarity_stats`: For parallel query-to-corpus scoring or top-k search in one call.

All three functions return results in JSON format, making them easy to work with in Python environments.

`CosineIndex` keeps a prepared corpus in Rust and returns native Python lists.
Use it for repeated cosine searches without serializing the corpus for each query.
`SimilarityIndex` extends the same search engine to every supported metric,
including reproducible single-query and many-query scoring and ranking.

## Installation

### Rust

Add the library to your Rust project by including it in your `Cargo.toml` file.

### Python

The Python bindings can be installed directly from PyPI:

```bash
pip install fast_vector_similarity
```

## Use with Text Embedding Vectors from LLMs

This library is highly compatible with modern language models like Llama2, enabling easy analysis of text embeddings. It integrates with the output of services like [Llama2 Embeddings FastAPI Service](https://github.com/Dicklesworthstone/llama_embeddings_fastapi_service) and can handle high-dimensional embeddings (e.g., 4096-dimensional vectors).

### Example Workflow

1. **Load Embeddings into a DataFrame**: Convert text embeddings from a JSON format into a Pandas DataFrame.
2. **Compute Similarities**: Use the Fast Vector Similarity Library to compute similarity measures between embeddings, leveraging the optimized functions.
3. **Analyze Results**: Generate a ranked list of most similar vectors based on measures like Hoeffding's D.

### Example Python Code

Here’s a Python snippet demonstrating the use of the library with large embedding vectors:

```python
import time
import numpy as np
import json
import pandas as pd
import fast_vector_similarity as fvs
from random import choice

def convert_embedding_json_to_pandas_df(file_path):
    # Read the JSON file
    with open(file_path, 'r') as file:
        data = json.load(file)
    # Extract the text and embeddings
    texts = [item['text'] for item in data]
    embeddings = [item['embedding'] for item in data]
    # Determine the total number of vectors and the dimensions of each vector
    total_vectors = len(embeddings)
    vector_dimensions = len(embeddings[0]) if total_vectors > 0 else 0
    # Print the total number of vectors and dimensions
    print(f"Total number of vectors: {total_vectors}")
    print(f"Dimensions of each vector: {vector_dimensions}")
    # Convert the embeddings into a DataFrame
    df = pd.DataFrame(embeddings, index=texts)
    return df

def apply_fvs_to_vector(row_embedding, query_embedding):
    params = {
        "vector_1": query_embedding.tolist(),
        "vector_2": row_embedding.tolist(),
        "similarity_measure": "all"
    }
    similarity_stats_str = fvs.py_compute_vector_similarity_stats(json.dumps(params))
    return json.loads(similarity_stats_str)

def main():
    length_of_test_vectors = 15000
    print(f"Generating 2 test vectors of length {length_of_test_vectors}...")
    vector_1 = np.linspace(0., length_of_test_vectors - 1, length_of_test_vectors)
    vector_2 = vector_1 ** 0.2 + np.random.rand(length_of_test_vectors)
    print("Generated vector_1 using linear spacing and vector_2 using vector_1 with a power of 0.2 and some random noise.\n")

    similarity_measure = "all" # Or specify a particular measure
    params = {
        "vector_1": vector_1.tolist(),
        "vector_2": vector_2.tolist(),
        "similarity_measure": similarity_measure
    }
    
    # Time the exact similarity calculation
    print("Computing Exact Similarity Measures...")
    start_time_exact = time.time()
    similarity_stats_str = fvs.py_compute_vector_similarity_stats(json.dumps(params))
    similarity_stats_json = json.loads(similarity_stats_str)
    elapsed_time_exact = time.time() - start_time_exact
    print(f"Time taken for exact calculation: {elapsed_time_exact:.5f} seconds")

    # Print results
    print("_______________________________________________________________________________________________________________________________________________\n")
    print("Spearman's rho:", similarity_stats_json["spearman_rho"])
    print("Kendall's tau:", similarity_stats_json["kendall_tau"])
    print("Distance Correlation:", similarity_stats_json["approximate_distance_correlation"])
    print("Jensen-Shannon Dependency Measure:", similarity_stats_json["jensen_shannon_dependency_measure"])
    print("Normalized Mutual Information:", similarity_stats_json["normalized_mutual_information"])
    print("Hoeffding's D:", similarity_stats_json["hoeffding_d"])
    print("_______________________________________________________________________________________________________________________________________________\n")

    # Bootstrapped calculations
    number_of_bootstraps = 2000
    n = 15
    sample_size = int(length_of_test_vectors / n)

    print(f"Computing Bootstrapped Similarity Measures with {number_of_bootstraps} bootstraps and a sample size of {sample_size}...")
    start_time_bootstrapped = time.time()
    params_bootstrapped = {
        "x": vector_1.tolist(),
        "y": vector_2.tolist(),
        "sample_size": sample_size,
        "number_of_bootstraps": number_of_bootstraps,
        "similarity_measure": similarity_measure
    }
    bootstrapped_similarity_stats_str = fvs.py_compute_bootstrapped_similarity_stats(json.dumps(params_bootstrapped))
    bootstrapped_similarity_stats_json = json.loads(bootstrapped_similarity_stats_str)
    elapsed_time_bootstrapped = time.time() - start_time_bootstrapped
    print(f"Time taken for bootstrapped calculation: {elapsed_time_bootstrapped:.5f} seconds")

    time_difference = abs(elapsed_time_exact - elapsed_time_bootstrapped)
    print(f"Time difference between exact and robust bootstrapped calculations: {time_difference:.5f} seconds")
    
    # Print bootstrapped results
    print("_______________________________________________________________________________________________________________________________________________\n")
    print("Number of Bootstrap Iterations:", bootstrapped_similarity_stats_json["number_of_bootstraps"])
    print("Bootstrap Sample Size:", bootstrapped_similarity_stats_json["sample_size"])
    print("\nRobust Spearman's rho:", bootstrapped_similarity_stats_json["spearman_rho"])
    print("Robust Kendall's tau:", bootstrapped_similarity_stats_json["kendall_tau"])
    print("Robust Distance Correlation:", bootstrapped_similarity_stats_json["approximate_distance_correlation"])
    print("Robust Jensen-Shannon  Dependency Measure:", bootstrapped_similarity_stats_json["jensen_shannon_dependency_measure"])
    print("Robust Normalized Mutual Information:", bootstrapped_similarity_stats_json["normalized_mutual_information"])
    print("Robust Hoeffding's D:", bootstrapped_similarity_stats_json["hoeffding_d"])
    print("_______________________________________________________________________________________________________________________________________________\n")

    # Compute the differences between exact and bootstrapped results
    measures = ["spearman_rho", "kendall_tau", "approximate_distance_correlation", "jensen_shannon_dependency_measure", "normalized_mutual_information", "hoeffding_d"]
    for measure in measures:
        exact_value = similarity_stats_json[measure]
        bootstrapped_value = bootstrapped_similarity_stats_json[measure]
        absolute_difference = abs(exact_value - bootstrapped_value)
        percentage_difference = (absolute_difference / exact_value) * 100

        print(f"\nDifference between exact and bootstrapped {measure}: {absolute_difference}")
        print(f"Difference as % of the exact value: {percentage_difference:.2f}%")

    print("Now testing with a larger dataset, using sentence embedddings from Llama2 (4096-dimensional vectors) on some Shakespeare Sonnets...")
    # Load the embeddings into a DataFrame
    input_file_path = "sample_input_files/Shakespeare_Sonnets_small.json"
    embeddings_df = convert_embedding_json_to_pandas_df(input_file_path)
    
    # Select a random row for the query embedding
    query_embedding_index = choice(embeddings_df.index)
    query_embedding = embeddings_df.loc[query_embedding_index]
    print(f"Selected query embedding for sentence: `{query_embedding_index}`")

    # Remove the selected row from the DataFrame
    embeddings_df = embeddings_df.drop(index=query_embedding_index)

    # Apply the function to each row of embeddings_df
    json_outputs = embeddings_df.apply(lambda row: apply_fvs_to_vector(row, query_embedding), axis=1)

    # Create a DataFrame from the list of JSON outputs
    vector_similarity_results_df = pd.DataFrame.from_records(json_outputs)
    vector_similarity_results_df.index = embeddings_df.index

    # Add the required columns to the DataFrame
    columns = ["spearman_rho", "kendall_tau", "approximate_distance_correlation", "jensen_shannon_dependency_measure", "normalized_mutual_information", "hoeffding_d"]
    vector_similarity_results_df = vector_similarity_results_df[columns]
    
    # Sort the DataFrame by the hoeffding_d column in descending order
    vector_similarity_results_df = vector_similarity_results_df.sort_values(by="hoeffding_d", ascending=False)
    
    print("\nTop 10 most similar embedding results by Hoeffding's D:")
    print(vector_similarity_results_df.head(10))

if __name__ == "__main__":
    main()

```

## Usage

### In Rust

The core functions can be used directly within Rust projects. For example, use `compute_vector_similarity_stats` or `compute_bootstrapped_similarity_stats` with appropriate parameters for efficient computations.

### In Python

Install the Python package and use the exposed functions to compute vector similarity or perform bootstrapped analysis, as demonstrated in the example above.

### Batch scoring and top-k embedding search

Use one call to compare a query with a matrix of candidate rows. Cosine similarity
is the default for this API. It measures direction: aligned vectors score `1`,
orthogonal vectors score `0`, and opposite vectors score `-1`. The existing
statistical dependence measures remain available by name; their interpretation
differs from cosine, and all search rankings place larger scores first.

```python
import json
import fast_vector_similarity as fvs

params = {
    "query": [1.0, 0.0, 0.0],
    "candidates": [
        [2.0, 0.0, 0.0],
        [0.0, 1.0, 0.0],
        [1.0, 0.0, 0.0],
        [-1.0, 0.0, 0.0],
        [0.0, 0.0, 0.0],
    ],
    "similarity_measure": "cosine_similarity",
    "top_k": 2,
    "seed": 42,
}
result = json.loads(fvs.py_compute_batch_similarity_stats(json.dumps(params)))
# result["matches"] == [{"index": 0, "score": 1.0}, {"index": 2, "score": 1.0}]

params.pop("top_k")
scores = json.loads(fvs.py_compute_batch_similarity_stats(json.dumps(params)))["scores"]
# [1.0, 0.0, 1.0, -1.0, None]
```

Without `top_k`, `scores` preserves the candidate row order and represents an
undefined score as `null`. With `top_k`, `matches` contains at most that many
finite scores in descending order; exact score ties use the lower original row
index first. Undefined rows are excluded from ranking. Zero `top_k` and an empty
corpus return no matches. The response includes `input_vector_dimensions`,
`number_of_candidates`, and `similarity_measure`, plus the requested `top_k` for
ranked results. A missing or `null` measure defaults to cosine; `"all"` is not a
single ranking measure and is rejected by this API.

Every row must have the same dimension as the query, and all supplied coordinates
must be finite JSON numbers. All rows are validated even with `top_k: 0`. A zero
or empty query has undefined cosine scores. Cosine independently scales vectors
before multiplying and uses compensated sums, avoiding overflow for finite large
values and preserving vectors made entirely of subnormal values. Cosine is also
available through the existing pairwise and bootstrap functions.

The batch implementation parallelizes rows. Its cosine path prepares the query
once and reads candidate rows directly. Top-k scans the full corpus but keeps
bounded heaps instead of building and sorting all scores: result storage is
`O(workers * min(k, rows))`, plus the input matrix and metric working storage.
It is an exact scan under the selected metric; `approximate_distance_correlation`
retains its 1000-observation approximation and JSD retains its shuffled baseline.
The separate `distance_correlation` metric uses all observations.

For randomized metrics, `seed` fixes independent streams by original candidate
index. Batch scores and top-k scores agree for the same corpus, measure, and seed,
regardless of worker count. Reordering rows assigns different streams; a batch
row's stream is distinct from a standalone pairwise call with the same root seed.
For the README's DataFrame workflow, pass `embeddings_df.to_numpy().tolist()` as
`candidates` once and map each returned `index` back to `embeddings_df.index`.

Rust callers can avoid JSON entirely:

```rust
use fast_vector_similarity::{
    batch_similarity, cosine_similarity, top_k_similarity, SimilarityMeasure,
};
use ndarray::array;

let query = array![1.0, 0.0];
let candidates = array![[2.0, 0.0], [0.0, 1.0], [-1.0, 0.0]];
let scores = batch_similarity(&query, &candidates, SimilarityMeasure::CosineSimilarity, None);
let matches = top_k_similarity(&query, &candidates, 2, SimilarityMeasure::CosineSimilarity, None);
assert_eq!(scores, vec![1.0, 0.0, -1.0]);
assert_eq!(matches[0].index, 0);
assert_eq!(cosine_similarity(&[1.0, 0.0], &[-2.0, 0.0]), -1.0);
```

Rust shape mismatches assert, as in the existing scalar APIs. Non-finite rows
produce `NaN` in batch scores and are excluded from top-k. Reversed, strided, and
column-major `ndarray` layouts preserve logical coordinates and row indices.

### Pairwise matrices for clustering

`pairwise_similarity` and `pairwise_distances` compare every pair of rows in one
corpus in Rust, returning a symmetric square matrix as native Python lists.
Both accept the same finite numeric sequences and NumPy buffers as the index
APIs, support every measure, and release the GIL during computation.

```python
import numpy as np
import fast_vector_similarity as fvs

vectors = np.array([[1.0, 0.0], [0.0, 1.0], [-1.0, 0.0]])
similarities = np.asarray(fvs.pairwise_similarity(vectors))
distances = np.asarray(fvs.pairwise_distances(vectors))
assert np.array_equal(distances, [[0.0, 1.0, 2.0],
                                 [1.0, 0.0, 1.0],
                                 [2.0, 1.0, 0.0]])

rank_distances = fvs.pairwise_distances(
    vectors, "spearman_rho", seed=42,
)
```

The distance API returns **score-complement dissimilarities**: an off-diagonal
entry is `max(0, 1 - similarity)`, and every diagonal entry is exactly zero.
The nonnegative clipping handles scores that slightly exceed one. Undefined
off-diagonal statistics remain `nan`; an undefined self-statistic still has a
zero distance diagonal. The similarity API keeps the actual self-statistic on
its diagonal, which need not be one for every measure.

For clustering evaluation, pass a finite distance matrix to
[`silhouette_score`](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html)
with `metric="precomputed"`:

```python
from sklearn.metrics import silhouette_score

embeddings = np.array([[1.0, 0.0], [0.99, 0.01],
                       [-1.0, 0.0], [-0.99, 0.01]])
distances = np.asarray(fvs.pairwise_distances(embeddings))
score = silhouette_score(distances, [0, 0, 1, 1], metric="precomputed")
```

Choose the measure according to the relationship you want to group. Cosine,
Spearman, and Kendall can distinguish opposite directions, with dissimilarities
up to two. Dependence measures can treat inverse or nonlinear relationships as
similar. These complements do not generally satisfy the triangle inequality
or require distinct vectors to have positive distance. Handle undefined
off-diagonal values before using consumers that require finite distances.

Each unordered pair is evaluated only once, in the orientation where the lower
row index is the query, and then mirrored exactly. This guarantees symmetry
even for randomized JSD baselines and approximate distance-correlation samples.
An explicit seed gives reproducible pair streams independent of worker count;
row reordering changes the pair identities and can change randomized scores.
Pairwise streams are distinct from the existing query-to-corpus streams, so
`scores_many(vectors)` is not an interchangeable seeded matrix operation.

Cosine, Spearman, NMI, and JSD reuse prepared corpus state. Scoring uses the
upper triangle and one quadratic output buffer, plus corpus preparation and
metric working storage. The complete output still requires O(rows²) memory;
use top-k or streamed search when a full matrix is unnecessary. Empty corpora
return an empty list, and a one-row distance matrix is `[[0.0]]`.

Rust exposes `pairwise_similarity(&corpus, measure, seed)` and
`pairwise_distances(&corpus, measure, seed)`, both returning `Array2<f64>`.
Logical ndarray layouts and original row order are preserved, and non-finite
Rust inputs retain the existing undefined-score convention.

#### Condensed pairs for hierarchical clustering

Use `pairwise_distances_condensed` when a consumer accepts one distance per
distinct unordered pair, such as SciPy hierarchical clustering. This computes
the condensed vector directly: no square output matrix, diagonal, or mirrored
triangle is allocated. `pairwise_similarity_condensed` provides similarities
in the same order for consumers that need the original scores.

```python
import numpy as np
import fast_vector_similarity as fvs
from scipy.cluster.hierarchy import linkage

vectors = [[1.0, 2.0, 3.0], [2.0, -1.0, 4.0], [-2.0, 3.0, 1.0]]
distances = np.asarray(fvs.pairwise_distances_condensed(vectors), dtype=float)
clusters = linkage(distances, method="average")
```

For `n` input rows, each function returns `n * (n - 1) / 2` floats in the
[SciPy condensed order](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.squareform.html):
`(0, 1), (0, 2), ..., (0, n-1), (1, 2), ..., (n-2, n-1)`.
Empty and singleton inputs produce an empty list; no self-statistics are
included. All supported metrics, finite-input validation, array layouts, and seeds
follow the square API. With the same explicit seed, each value is bit-identical
to the corresponding upper-triangle square result. Undefined scores remain
`NaN`, which must be handled before using a consumer that requires finite values.
Distance values retain the square API's score-complement interpretation.

The output remains quadratic, but requires roughly half the numerical storage
of a square matrix: `4 * n * (n - 1)` bytes for Rust `f64` values, compared with
`8 * n * n` bytes. Python returns a flat list, whose objects have additional
overhead. Work is divided by pair count to balance the parallel scan, with a
bounded number of live query preparations. Rust exposes both functions with
the same arguments as the square versions and returns `Vec<f64>`.

#### Bounded pairwise chunks for large outputs

`pairwise_similarity_chunks` and `pairwise_distances_chunks` return a
`PairwiseChunks` iterator. Each iteration yields `(offset, values)`, where
`values` is a list of at most `chunk_size` floats and `offset` is its position
in the complete condensed result. The default chunk size is 65,536. Consume or
write each chunk before requesting the next to avoid retaining the complete
quadratic output.

```python
import numpy as np
import fast_vector_similarity as fvs

# candidates is your matrix of row vectors.
chunks = fvs.pairwise_distances_chunks(
    candidates, "cosine_similarity", seed=42, chunk_size=65_536,
)
if chunks.total_pairs:  # Empty and singleton corpora yield no pairs.
    output = np.memmap(
        "distances.f64", mode="w+", dtype=np.float64,
        shape=(chunks.total_pairs,),
    )
    for offset, values in chunks:
        output[offset:offset + len(values)] = values
    output.flush()
    del output
```

For an explicit seed, concatenating the chunks gives exactly the corresponding
`*_condensed` result, independently of chunk size and worker count. An omitted
seed is chosen once per iterator. Diagonal entries are omitted, undefined
values remain `NaN`, and distance values retain the score-complement
interpretation described above. The iterator exposes read-only `total_pairs`,
`offset` (the next condensed position), and `chunk_size` properties.

Input is validated and copied when the iterator is created, so later caller
mutations do not change its results. Rust retains one prepared corpus
representation; the input copy is moved into preparation without keeping a
second raw-coordinate matrix. Preparation runs once, and both preparation and
each `next()` release the GIL. The corpus must still fit in memory. Resident
storage is O(rows × dimensions + chunk_size), plus metric working storage.
Previously returned chunks are not retained by the iterator. Stopping early
avoids scoring the remaining pairs. Computing all pairs still takes quadratic
work in the number of rows, and consumers that collect all chunks or build a
complete matrix still need quadratic output storage.

Rust exposes the same `pairwise_similarity_chunks` and
`pairwise_distances_chunks` factories. They take ownership of an
`Array2<f64>` followed by the measure, optional seed, and chunk size, and
return `Result<PairwiseChunks, PairwiseChunksError>`. The iterator yields
`(usize, Vec<f64>)`, implements `ExactSizeIterator` and `FusedIterator`,
and rejects zero/oversized chunks or a pair count that cannot fit in `usize`
before preparing the corpus.


A saved condensed offset is sufficient to resume an interrupted write. Recreate
the iterator with the same row order, measure, and explicit seed, then call
`seek(offset)`. The next chunk starts at that offset, even in the middle of a
triangle row. Seeking to `total_pairs` marks the traversal complete. For
independent reads, `read_range(start, stop)` returns just those scores and
leaves the cursor in place. Each read is limited to `chunk_size` values.

```python
pairs = fvs.pairwise_distances_chunks(rows, seed=17, chunk_size=4096)
# Read a sample from the far end without scoring the preceding pairs.
tail = pairs.read_range(max(0, pairs.total_pairs - 10), pairs.total_pairs)
# Resume a sequential consumer at its first unwritten pair.
pairs.seek(first_unwritten_offset)
for offset, values in pairs:
    output[offset:offset + len(values)] = values
```

In Rust the same operations are `chunks.seek(offset)?` and
`chunks.read_range(start..stop)?`. Invalid ranges leave the cursor untouched.
Overlapping reads on one traversal reproduce the same pair values, including
when it chose a random seed at construction.

#### Exact nearest-neighbor graphs

Use `pairwise_top_k` to find the strongest neighbors of **every row in one
corpus**. It returns one list of `(neighbor_index, similarity)` tuples per
input row. An optional `min_score` includes neighbors whose score equals the
threshold. Self-pairs and undefined scores are omitted. Equal scores favor
the smaller original row index. Each row selects its own neighbors, so an
edge can appear in only one direction.

```python
import fast_vector_similarity as fvs

rows = [[1.0, 0.0], [1.0, 0.0], [0.0, 1.0], [-1.0, 0.0]]
neighbors = fvs.pairwise_top_k(rows, k=2, min_score=0.0)
assert neighbors == [
    [(1, 1.0), (2, 0.0)],
    [(0, 1.0), (2, 0.0)],
    [(0, 0.0), (1, 0.0)],
    [(2, 0.0)],
]
```

For a corpus of `n` rows, the search evaluates at most `n * (n - 1) / 2`
distinct pairs and retains up to `min(k, n - 1)` matches per row. You can
request a small graph without allocating the square or condensed score
matrix. All supported measures use the same pair scores as
`pairwise_similarity` with the same explicit seed, including randomized
measures. Rust exposes `pairwise_top_k(&corpus, k, measure, seed, min_score)`
and returns `Result<Vec<Vec<SimilarityMatch>>, SearchError>`.

#### Pairwise calculations directly from prepared or saved indexes

Both `SimilarityIndex` and `CosineIndex` expose all seven pairwise operations:
`pairwise_similarity`, `pairwise_distances`,
`pairwise_similarity_condensed`, `pairwise_distances_condensed`,
`pairwise_similarity_chunks`, `pairwise_distances_chunks`, and `pairwise_top_k`.
They use the index's stored measure, row order, and prepared representation.
An index loaded from a snapshot can build a neighbor graph or clustering input
without reconstructing the original vectors or preparing a second corpus.

```python
import fast_vector_similarity as fvs

index = fvs.SimilarityIndex.load("embeddings.fvs")

# Keep only the strongest neighbors; no dense pairwise matrix is allocated.
neighbors = index.pairwise_top_k(20, seed=42, min_score=0.0)

# For a consumer that accepts a complete condensed distance vector:
distances = index.pairwise_distances_condensed(seed=42)

# For larger outputs, consume chunks independently or resume at a saved offset.
pairs = index.pairwise_distances_chunks(seed=42, chunk_size=65_536)
del index  # The iterator keeps the shared prepared corpus alive.
for offset, values in pairs:
    write_distance_chunk(offset, values)  # Your file or database sink.
```

Square methods return nested lists; condensed methods return flat lists;
`pairwise_top_k(k, *, seed=None, min_score=None)` returns neighbor lists.
The other methods accept `seed` as a keyword, and chunk methods additionally
accept `chunk_size`. With the same explicit seed, results match the corresponding
raw-corpus pairwise functions, including sampled statistics and tie-breaking.
The unordered-pair seed streams differ from query-to-corpus search streams;
`scores_index(index, seed=...)` is therefore not a substitute for seeded pairwise
calculations. Undefined pairwise values remain `NaN`, including on `CosineIndex`.
Distance diagonals are exactly zero, and similarity diagonals retain the actual
self-statistics.

Prepared pairwise computations release the GIL. Each chunk iterator shares the
index's immutable corpus and owns its own seed and cursor. Creating several
iterators does not copy the corpus, and they remain usable after the original
index is released. The existing `seek` and `read_range` operations work unchanged.
In Rust, `SimilarityIndex::clone()` also shares prepared storage. Its seven
pairwise methods take the same seed, size, and threshold arguments as the
corresponding free functions, without the corpus and measure arguments. Rust
`CosineIndex` users can access these methods through `index.as_ref()`.

The prepared corpus must still fit in memory. Square and complete condensed
outputs remain quadratic; chunk iterators bound output storage, and top-k
graphs retain at most `min(k, rows - 1)` neighbors per row. Exhaustive scoring
still takes quadratic work. Applying a pairwise method separately to blocks
from `SimilarityIndexReader` computes only pairs within each block; it does
not include pairs across blocks.

#### Complete pairwise output when the corpus exceeds memory

`PairwiseFileTiles` computes a complete pairwise matrix directly from a saved
prepared index, including pairs that cross input-block boundaries. It retains
bounded query and candidate blocks, their metric preparation, and one output
tile. Each iteration yields `(row_offset, column_offset, values)`, where
`values` is a nested list with at most `block_rows` rows and columns. The default
block size is 128 rows. Only the upper triangle of the block grid is emitted,
in row-major block order; diagonal tiles are already symmetric. Mirror each
off-diagonal tile by transposing it to fill the lower triangle.

The following example writes a disk-backed distance matrix and publishes it
only after the complete input has validated:

```python
import os
from pathlib import Path
from tempfile import TemporaryDirectory
import numpy as np
import fast_vector_similarity as fvs

destination = Path("distances.f64")
with TemporaryDirectory(dir=destination.parent) as temporary:
    staged = Path(temporary) / "distances.f64"
    with fvs.PairwiseFileTiles(
        "embeddings.fvs", block_rows=128, seed=42, distances=True,
    ) as tiles:
        row_count = tiles.total_rows
        if row_count == 0:
            staged.write_bytes(b"")  # A zero-length file cannot be memory-mapped.
        else:
            output = np.memmap(
                staged, mode="w+", dtype=np.float64,
                shape=(row_count, row_count),
            )
            try:
                for row, column, values in tiles:
                    block = np.asarray(values, dtype=np.float64)
                    height, width = block.shape
                    output[row:row + height, column:column + width] = block
                    if row != column:
                        output[column:column + width, row:row + height] = block.T
                output.flush()
            finally:
                del output
    os.replace(staged, destination)
```

Omit `distances=True` to obtain similarities. With the same explicit seed, the
assembled output is bit-identical to `pairwise_similarity` or
`pairwise_distances` on the original corpus, independently of block size and
worker count. An omitted seed is selected once per iterator. Similarity
diagonals contain the actual self-statistics, distance diagonals are exactly
zero, and undefined off-diagonal scores remain `NaN`. Distances retain the
score-complement interpretation and limitations described above. All nine
measures and legacy Hoeffding snapshots are supported.

The iterator keeps one source file open and uses independent logical read
positions for query and candidate passes. Replacing its pathname does not
switch later passes to the replacement. The source contents must remain
unchanged: complete passes verify the checksum and exact EOF, and their
checksums must agree. Earlier tiles are provisional; the final tile is withheld
until validation succeeds. A read, decoding, or checksum error closes the
source, raises an exception, and permanently ends iteration. Stage output as
above so an error cannot publish a partial matrix.

`finish()` validates unfinished input with bounded memory and **skips remaining
pair calculations**. It closes the iterator and is idempotent after success.
`close()` and abandonment release the source without validation. A normal
context-manager exit calls `finish()`; an exceptional exit closes without
masking the original exception. An explicit early close followed by a normal
context exit raises `ValueError`, preserving the context's validation promise.
The read-only properties are `total_rows`, `dimensions`, `similarity_measure`,
`block_rows`, `distances`, `closed`, and `validated`. No collection length hint
is derived from untrusted file headers. Returned tiles remain usable after
closure, and the iterator does not retain previous output tiles.

For `n` rows, `d` dimensions, and a block size `b`, resident corpus and output
storage is O(b × d + b²), plus metric working storage and Python object
overhead. Kendall ordering and full distance-correlation query preparation are
retained across candidate blocks. Full distance-correlation tiles also share
candidate marginals when multiple nonconstant queries can reuse them. These
caches remain bounded by the active blocks. Candidate data is rescanned for
each query block; larger blocks
reduce repeated input decoding at the cost of more memory. Exhaustive pairwise
scoring and a complete matrix on disk still require quadratic work and output
space. File I/O and numerical work release the GIL; use separate iterators for
concurrent consumers.

Rust exposes `PairwiseFileTiles::open(path, seed, block_rows, distances)` and
an iterator of `io::Result<(usize, usize, Array2<f64>)>`. Its metadata, `finish`,
`close`, `is_closed`, and `is_validated` follow the same contracts. The iterator
is fused after exhaustion or error and retains no borrowed caller data.

#### Resuming and partitioning file-backed pairwise jobs

`PairwiseFileTiles` accepts `start_tile=0` and `stop_tile=None` to select a
half-open range of tile positions in the complete upper-triangle traversal.
These positions count tiles, not vector rows or individual pairs. A range can
start or end in the middle of a block-grid row. Skipped input is decoded with
bounded memory without scoring the preceding tiles, so an interrupted job can
restart at its next tile and independent workers can process disjoint ranges.

```python
import fast_vector_similarity as fvs

# Use the same immutable snapshot contents and block size for every partition.
with fvs.PairwiseFileTiles("embeddings.fvs", block_rows=128, seed=42) as plan:
    total_tiles = plan.total_tiles
    actual_seed = plan.seed
    # Context exit validates the source without computing the tile matrix.

worker_count = 4
worker_number = 2
start = total_tiles * worker_number // worker_count
stop = total_tiles * (worker_number + 1) // worker_count
with fvs.PairwiseFileTiles(
    "embeddings.fvs", block_rows=128, seed=actual_seed,
    start_tile=start, stop_tile=stop,
) as tiles:
    for row, column, values in tiles:
        write_tile(row, column, values)  # Your staged output sink.
        next_tile_to_save = tiles.tile_offset
```

The read-only `tile_offset` is the next actual tile position. Save it only after
durably writing that tile's output, together with `block_rows`, `distances`,
`seed`, and the immutable source version. Resuming with the saved seed also
reproduces a run that originally omitted `seed`: the chosen root seed is now
available through the property. A successful explicit `finish()` validates
input and skips omitted calculations; it does not advance `tile_offset` over
uncomputed work.

`start_tile` and `stop_tile` expose the chosen range, while `total_tiles` always
describes the whole source. For `m = ceil(total_rows / block_rows)` blocks,
there are `m * (m + 1) / 2` tiles. Rust uses `u128` tile positions and Python
uses integers, so valid positions do not overflow a machine-sized row index.
The mapping from tile positions to row/column offsets uses integer arithmetic.
Ranges must satisfy `0 <= start_tile <= stop_tile <= total_tiles`.

The final selected tile is withheld until the entire source validates, including
unselected prefixes and suffixes. An empty range performs validation and yields
no tiles. Each partition must complete successfully before its staged output
is published, and output from separate runs must refer to the same immutable
source contents. The existing lifetime, corruption, and no-allocation-hint
contracts apply to ranged traversal too.

Rust provides `PairwiseFileTiles::open_range(path, seed, block_rows, distances,
range)`, accepting standard `RangeBounds<u128>`, including `start..stop`,
`start..`, and `..`. Existing `open` calls still traverse the complete source.

#### Exact neighbor graphs from corpora larger than memory

`pairwise_top_k_file` builds a complete exact nearest-neighbor graph directly
from a saved prepared index. It uses the snapshot's stored measure and row
order, including all nine metrics and legacy Hoeffding snapshots. The corpus
does not have to fit in RAM, and no complete pairwise matrix is allocated or
written to disk.

```python
import fast_vector_similarity as fvs

neighbors = fvs.pairwise_top_k_file(
    "embeddings.fvs", 20, seed=42, block_rows=128, min_score=0.0,
)
for row_id, matches in enumerate(neighbors):
    # Each match is (original_neighbor_row_id, similarity).
    store_neighbors(row_id, matches)  # Your graph or database sink.
```

With the same explicit seed, results exactly match `pairwise_top_k` on the
original corpus, independently of block size and worker count. Every distinct
unordered pair is evaluated once and considered at both endpoints. Self-pairs
and undefined scores are excluded; duplicate vectors in different rows remain
eligible. The optional finite `min_score` is inclusive. Neighbors are ordered
by decreasing score, with smaller original row IDs winning exact ties, and
each row independently retains at most `min(k, rows - 1)` matches.

Input memory is bounded by two prepared blocks and one score tile. For `n`
rows, `d` coordinates, and block size `b`, resident storage is
O(b × d + b² + n × (1 + min(k, n - 1))), plus metric working storage and
Python objects. **The returned graph must fit in memory**, even though its
source corpus need not. Asking for every neighbor makes the result quadratic.
The exact scan still takes quadratic scoring work and rescans candidate data
for each query block. Larger blocks reduce repeated decoding at the cost of
more temporary memory.

The function pins one open source file throughout the computation. Keep its
contents unchanged in place; atomic pathname replacement does not switch the
scan to another snapshot. No graph is returned unless all source scans pass
checksum, exact-EOF, and consistency validation. A damaged or truncated file
raises an error without exposing a partial graph. `k=0`, empty indexes,
singletons, and zero-width rows still validate the full input; they skip
unnecessary scoring and return the corresponding empty neighbor lists.
Python accepts strings, bytes, and `os.PathLike` paths and releases the GIL
during I/O and numerical work.

Rust exposes `pairwise_top_k_file(path, k, seed, block_rows, min_score)` returning
`std::io::Result<Vec<Vec<SimilarityMatch>>>`. Invalid sizes and thresholds
report `InvalidInput`, malformed snapshots retain their I/O error categories,
and output allocation failures report `OutOfMemory`. The existing in-memory
and saved-file APIs share score preparation, pair seeds, and ranking rules.

#### Streaming graph rows when the neighbor lists exceed memory

Use `PairwiseFileTopK` to write the strongest neighbors for each row of a
saved index. Each batch contains a starting row ID and complete neighbor lists
for up to `block_rows` consecutive rows. Neighbor IDs refer to the entire
corpus. With an explicit seed, the lists match `index.pairwise_top_k` for
every supported measure, regardless of block size. Self-pairs and undefined
scores are omitted. Equal scores favor the smaller row ID, and `min_score`
includes the threshold itself.

This example writes one JSON line per row and publishes the graph after the
snapshot passes validation.

```python
import json
import os
from pathlib import Path
from tempfile import TemporaryDirectory
import fast_vector_similarity as fvs

destination = Path("neighbors.jsonl")
with TemporaryDirectory(dir=destination.parent) as tmp:
    staged = Path(tmp) / "neighbors.jsonl"
    with staged.open("w", encoding="utf-8") as output:
        with fvs.PairwiseFileTopK(
            "embeddings.fvs", k=10, block_rows=128, seed=42,
        ) as graph:
            for offset, neighbors in graph:
                for row_id, matches in enumerate(neighbors, start=offset):
                    print(json.dumps([row_id, matches]), file=output)
    os.replace(staged, destination)
```

For block size `b`, row width `d`, and corpus size `n`, working storage
is O(b × d + b² + b × min(k, n − 1)), plus per-worker metric workspace.
Each query block scans the file, so cross-block pairs can be evaluated twice.
Total scoring work remains quadratic in the row count. A zero `k` returns
empty lists while still validating the input. Snapshot pinning, `finish()`,
`close()`, and context-manager behavior follow `PairwiseFileTiles`.

Rust exposes `PairwiseFileTopK::open(path, k, seed, block_rows, min_score)`.
Its iterator yields `io::Result<(usize, Vec<Vec<SimilarityMatch>>)>`.

An omitted seed is chosen once per graph iterator. Read `graph.seed` and save
it with the immutable source identity to reproduce the graph in another run.
The existing `k`, `min_score`, schema, block-size, and lifecycle properties remain
available. Exhaust the iterator before publishing a complete graph; `finish()`
validates unread input while omitting any uncomputed neighbor batches.

To resume at a saved row or split the graph between workers, pass
`start_row` (inclusive) and `stop_row` (exclusive). Omitting `stop_row`
continues through the last row. Each requested row still searches the entire
corpus and emits global neighbor IDs. Use the same snapshot and explicit seed
for every partition. For example, `PairwiseFileTopK(path, 10, seed=42,
start_row=4000, stop_row=6000)` returns the same neighbor lists as rows
4000 through 5999 of the full graph. Complete query blocks outside the range
incur no pair scoring. Exhaustion and `finish()` validate the full snapshot,
including for an empty range. In Rust, pass a range such as `4000..6000`
or `4000..` as the final argument to `PairwiseFileTopK::open_range`.

#### Grouping duplicates by threshold connectivity

`connected_components_file` turns a saved index into native similarity groups
without materializing its full score matrix or edge graph. Two distinct rows
are connected when their finite pairwise similarity meets an inclusive
threshold. The result contains one integer label per original row; each label
is the smallest row ID in that connected component.

```python
import fast_vector_similarity as fvs

labels = fvs.connected_components_file(
    "embeddings.fvs", min_score=0.9, seed=42, block_rows=128,
)

# Keep the first original row from each connected group.
representative_rows = [row for row, label in enumerate(labels) if row == label]
duplicate_count = len(labels) - len(representative_rows)
```

Connectivity is transitive, also called single linkage. If A matches B and B
matches C, all three receive the same label even when A's direct similarity
to C is below the threshold. For example, labels `[0, 0, 0, 3, 3, 5]` describe
groups `{0, 1, 2}`, `{3, 4}`, and `{5}`. Labels follow snapshot row order and
need not be consecutive. Isolated rows, including rows with only undefined
similarities, label themselves; an empty snapshot returns an empty list.

All nine similarity measures and legacy Hoeffding snapshots are supported.
The threshold must be finite and uses the selected metric's score scale.
Pass an explicit seed to reproduce sampled pairwise statistics across runs
and block sizes. The result matches connected components of
`index.pairwise_similarity(seed=seed)` after applying the same finite, inclusive
threshold. `block_rows` defaults to 128 and must be positive.

The native implementation streams bounded edge chunks into a union-find
structure. With `n` rows, `d` coordinates, and block size `b`, storage is
O(n + b × d + b²), plus metric scratch space and Python object overhead. The
returned labels and component state must fit in memory, while the complete
corpus and graph may exceed it. General-case scoring is still quadratic. Once
every row belongs to one component, remaining scores cannot change the labels,
so the implementation skips those calculations and validates the remaining
input directly.

Labels are returned only after the complete pinned snapshot passes checksum,
exact EOF, and consistency checks. Corrupt inputs raise an error without
returning partial groups. Component storage grows from decoded edges, and the
final label allocation occurs after validation. File I/O, numerical work, and
component construction release the GIL. The labels can be passed directly to
the saved-index silhouette functions when the resulting grouping meets their
cluster-count and finite-distance requirements.

Rust exposes `connected_components_file(path, min_score, seed, block_rows)`
with an `io::Result<Vec<usize>>` result and the same semantics.
`dbscan_file(..., min_samples=1)` uses this same component scan, then remaps
representative IDs to its usual consecutive cluster labels.

#### Streaming complete similarity-threshold graphs

`PairwiseFileEdges` emits **every** unordered pair whose finite similarity
meets an inclusive threshold. It supports duplicate detection and similarity
graphs where different rows can have very different neighbor counts. There is
no per-row top-k limit. Each qualifying pair appears exactly once as
`(row_id, column_id, score)`, with `row_id < column_id`; self pairs and undefined
scores are omitted.

```python
import csv
import os
from pathlib import Path
from tempfile import TemporaryDirectory
import fast_vector_similarity as fvs

destination = Path("similarity_edges.csv")
with TemporaryDirectory(dir=destination.parent) as temporary:
    staged = Path(temporary) / "edges.csv"
    with staged.open("w", newline="", encoding="utf-8") as output:
        writer = csv.writer(output)
        writer.writerow(["row", "column", "similarity"])
        with fvs.PairwiseFileEdges(
            "embeddings.fvs", min_score=0.9, seed=42,
            block_rows=128, chunk_size=4096,
        ) as edges:
            for chunk in edges:
                writer.writerows(chunk)
    os.replace(staged, destination)
```

The threshold must be a finite real number in the selected metric's score
scale. All nine metrics and legacy Hoeffding snapshots are supported. With a
fixed seed, scores exactly match the strict upper triangle of
`index.pairwise_similarity(seed=seed)`, independently of block and chunk sizes.
Traversal follows the upper-triangle tile order and then row order inside
each tile. Changing `block_rows` can change edge order, while preserving the
same pairs and scores. Output chunks are nonempty and contain at most
`chunk_size` edges; both size parameters must be positive.

The source, a score tile, and the current edge chunk are bounded in memory.
For block size `b`, dimension `d`, and chunk size `e`, resident storage is
O(b × d + b² + e), plus metric working storage and Python object overhead.
The complete corpus and graph may both exceed memory. The threshold reduces
the emitted output, while exhaustive pair scoring still takes quadratic work.
Consume or write each chunk before requesting the next to bound retained
output as well.

Use `start_tile` and `stop_tile` to process a half-open range of the same tile
ordinals exposed by `PairwiseFileTiles`. Separate consumers can handle disjoint
tile ranges with the same immutable source, `block_rows`, threshold, and seed.
These bounds select tiles, not edge offsets; a tile can produce several chunks
or no edges. Complete each selected range before publishing its output.

Earlier chunks remain provisional until validation completes. The final
matching chunk is withheld until the whole snapshot validates, even when
trailing tiles contain no matches. Empty ranges and graphs still validate
the source. File identity stays pinned across scans. `finish()` validates
unread input while skipping remaining edge calculations; `close()` releases
the source without validation. Normal context exit finishes and exceptional
exit closes. A decoding or I/O error is raised once and permanently ends
iteration. File I/O and numerical work release the GIL.

Read-only metadata includes `total_rows`, `dimensions`, `similarity_measure`,
`block_rows`, `chunk_size`, `min_score`, `seed`, `total_tiles`, `start_tile`,
`stop_tile`, `closed`, and `validated`. Rust exposes
`PairwiseFileEdges::open(path, min_score, seed, block_rows, chunk_size)` and
`open_range` with a final `RangeBounds<u128>` argument. Items are
`io::Result<Vec<SimilarityEdge>>`; each edge has `row`, `column`, and `score`
fields with the same conventions.

### Complete threshold joins between saved corpora

`ScoreFileEdges` streams every finite query-to-candidate score at or above a
chosen inclusive threshold. Use it for record linkage, catalog matching, or
cross-corpus similarity joins when both inputs and the matching output can
exceed memory. It retains bounded input blocks, one score tile, and one output
chunk. There is no per-query `k` limit.

```python
import fast_vector_similarity as fvs

with fvs.ScoreFileEdges(
    "queries.fvs", "candidates.fvs", min_score=0.85, seed=42,
    query_block_rows=64, candidate_block_rows=512, chunk_size=4096,
) as matches:
    for chunk in matches:
        # Each tuple is (original_query_id, original_candidate_id, score).
        write_staged_matches(chunk)
# Publish the staged output only after the context exits successfully.
```

Each nonempty chunk contains at most `chunk_size` tuples; defaults are 128 rows
for both input block sizes and 4096 matches per chunk. The inputs must share
their measure and dimensions. Undefined scores are omitted. Equal IDs remain
eligible because query and candidate row numbers belong to independent
corpora, including when both paths refer to the same file. Every directed
qualifying matrix cell is emitted once. `PairwiseFileEdges` instead emits
canonical unordered pairs within one corpus.

Scores match `candidates.scores_index(queries, seed=seed)` exactly. An omitted
seed is selected once and exposed for replay. Global candidate IDs preserve
random streams across input and output chunk sizes; pairwise random streams
are not substituted. Order is query-block outer, candidate-block inner, then
row-major inside each tile. Changing block sizes can change output order.

Optional `start_tile` and `stop_tile` select the same half-open rectangular
tile range as `ScoreFileTiles`. Adjacent ranges partition the complete join
when snapshots, seed, threshold, and both block sizes are identical. A tile
may yield many chunks or none, so a chunk boundary is not a tile checkpoint.
Even empty ranges validate both complete inputs.

Both files stay pinned. Earlier chunks are provisional, and the final chunk
is withheld until both full inputs validate, including trailing tiles with
no qualifying scores. Normal context exit and `finish()` validate unread input
while discarding unreturned matches without scoring additional tiles;
`close()` and exceptional context exit abandon traversal without validation.
Errors close the iterator and are returned once. File I/O and numerical work
release the GIL; retained chunks own their data independently.

With block sizes `q` and `c`, dimensions `d`, and chunk size `e`, storage is
O((q + c) × d + q × c + e), plus metric working storage and Python objects.
Chunk allocations grow with discovered matches instead of reserving the
requested maximum up front. Thresholding reduces the output size; exhaustive
scoring still visits every pair in the selected tiles.

Read-only properties expose `query_rows`, `candidate_rows`, `dimensions`,
`similarity_measure`, `query_block_rows`, `candidate_block_rows`, `chunk_size`,
`min_score`, `seed`, `total_tiles`, `start_tile`, `stop_tile`, `closed`, and
`validated`. Rust exposes `ScoreFileEdges::open` and `open_range`, yielding
`io::Result<Vec<SimilarityEdge>>`; each edge has `row`, `column`, and `score`.

### Streaming full score matrices between saved corpora

`ScoreFileTiles` produces every score between a saved query corpus and a saved
candidate corpus while bounding both inputs and the output buffer. It yields
`(query_offset, candidate_offset, values)` in query-block outer order and
candidate-block inner order. Each tile has at most `query_block_rows` rows and
`candidate_block_rows` columns; both defaults are 128. The two snapshots must
use the same measure and dimensions, while their row counts may differ.

With an explicit seed, the complete result is exactly
`candidates.scores_index(queries, seed=seed)`. Original global candidate IDs
determine random streams across all blocks. This matters for sampled metrics:
calling `scores_index` separately on candidate blocks would restart their row
IDs at zero and change those streams. Every matrix cell is scored, including
diagonal cells when both paths refer to the same file. This API preserves
directed query-to-corpus semantics; `PairwiseFileTiles` separately provides
symmetric unordered-pair semantics. Undefined scores remain `NaN`.

For a complete matrix on disk, write a NumPy file directly. Both native writers
return the seed used and publish the destination after validating the inputs and
syncing the output. NumPy can open the result as a memory map, including its
shape and dtype, without loading the complete matrix into RAM.

```python
import numpy as np
import fast_vector_similarity as fvs

seed = fvs.write_score_matrix_npy(
    "queries.fvs", "candidates.fvs", "scores.npy",
    query_block_rows=64, candidate_block_rows=512, seed=42,
)
scores = np.load("scores.npy", mmap_mode="r")
first_ten = scores[0, :10]

# For symmetric pairwise distances within one corpus:
fvs.write_pairwise_matrix_npy(
    "candidates.fvs", "distances.npy", block_rows=128, seed=seed, distances=True,
)
```

The output is a row-major little-endian float64 array and occupies eight bytes
per cell plus a small header. Both functions accept a new or existing output
path distinct from the input. Empty axes retain their shape. For symmetric
similarities, omit `distances=True`. Rust exposes the same two functions.

Query scorers are prepared once per query block and reused for every candidate
block, including Kendall ordering and full-data distance-correlation caches.
For full distance correlation, a tile with at least two nonconstant queries
also prepares candidate normalization and marginal statistics once per
candidate block. The pair-dependent scoring step reuses both sets of marginals;
the additional cache is linear in the candidate block's size.
The candidate file is rescanned for each query block. With query block size
`q`, candidate block size `c`, and vector dimension `d`, resident storage is
O((q + c) × d + q × c), plus metric working storage and Python object overhead.
The complete output still contains `query_rows * candidate_rows` values; write
or consume each tile before requesting the next to keep output buffers bounded.

Both open file handles are retained throughout traversal, and input contents
must stay unchanged. Every completed candidate pass validates its checksum
and exact EOF and must agree with earlier passes. The final tile is withheld
until both complete inputs validate. Empty query or candidate corpora yield
no tiles but still validate both sources, including on normal context exit.
`finish()` validates unread input without computing omitted scores; `close()`
and exceptional context exits release resources without validation. Earlier
tiles remain provisional, so publish staged output only after successful
completion. The native NumPy writers handle staging and publication automatically.
Errors close and permanently end the iterator.

Read-only properties expose `query_rows`, `candidate_rows`, `dimensions`,
`similarity_measure`, both block sizes, `seed`, `total_tiles`, `start_tile`,
`stop_tile`, `tile_offset`, `closed`, and `validated`.
An omitted seed is chosen once and exposed for replay. File I/O, preparation,
and scoring release the GIL. Returned tiles own their data, and no collection
length hint is derived from input headers. Rust exposes
`ScoreFileTiles::open(query_path, candidate_path, seed, query_block_rows,
candidate_block_rows)` with the same metadata and lifecycle contracts and
items of type `io::Result<(usize, usize, Array2<f64>)>`.

#### Resuming and partitioning rectangular score jobs

`start_tile` and `stop_tile` select a half-open range of rectangular tile
ordinals. The default range covers the complete matrix. If there are `C`
candidate blocks, ordinal `t` selects query block `t // C` and candidate block
`t % C`, in the same order as an uninterrupted scan. The block sizes determine
this grid, so retain both sizes along with the immutable query/candidate
snapshots and `seed` when resuming or assigning partitions.

```python
# resume_tile is the next ordinal after the last durably staged output tile.
with fvs.ScoreFileTiles(
    "queries.fvs", "candidates.fvs", seed=saved_seed,
    query_block_rows=64, candidate_block_rows=512,
    start_tile=resume_tile, stop_tile=partition_stop,
) as tiles:
    for query, candidate, values in tiles:
        write_staged_tile(query, candidate, values)
        save_progress(tiles.seed, tiles.tile_offset)
```

Independent adjacent ranges produce exactly the same tiles and scores as the
complete traversal, including random measures and partial blocks at either
matrix edge. Omit `stop_tile` to continue to `total_tiles`. Positions are exact
integers, including grids larger than the platform's addressable memory.
`tile_offset` advances only when a tile is successfully returned; `finish()`
validates unread input without claiming that omitted tiles were computed.

Range scans skip preceding score calculations while still decoding skipped
input in bounded batches. They save numerical work, not the I/O required to
validate both complete snapshots. Every range, including an empty range,
validates both files. The selected final tile is withheld until this succeeds;
earlier tiles remain provisional. Continue to stage output until successful
completion, and keep both input files unchanged across all partitions.
In Rust, use `ScoreFileTiles::open_range(query_path, candidate_path, seed,
query_block_rows, candidate_block_rows, start..stop)` or `start..`.

#### Exporting condensed distances from a saved index

`write_pairwise_condensed_npy` writes a one-dimensional float64 NumPy file in
SciPy condensed order. For `n` rows it stores exactly `n * (n - 1) / 2` values.
The writer reads the prepared corpus in bounded blocks and writes strict
upper-triangle row segments directly into their final positions. It validates
the snapshot before publishing the file. Empty and singleton snapshots produce
shape `(0,)`.

```python
import fast_vector_similarity as fvs
import numpy as np
from scipy.cluster.hierarchy import linkage

seed = fvs.write_pairwise_condensed_npy("vectors.fvs", "distances.npy", block_rows=128)
distances = np.load("distances.npy", mmap_mode="r")
clusters = linkage(distances, method="average")
```

The default stores distances. Pass `distances=False` for similarities or pass
the returned `seed` to replay sampled statistics. As with the in-memory
condensed calculation, undefined statistics yield NaN. SciPy linkage requires
finite distances and has its own working-memory requirements.

### Density clustering a saved corpus

`dbscan_file` returns one integer cluster label per saved row. Pass an inclusive
similarity cutoff and the minimum neighborhood size, which includes the row
itself. Finite pair scores at or above the cutoff define neighbors. A label
of `-1` identifies noise. With `min_samples=1`, the labels identify connected
components of the threshold graph, including isolated rows.

```python
labels = fvs.dbscan_file("embeddings.fvs", min_score=0.88, min_samples=5,
                         seed=42, block_rows=128)
```

Clusters are numbered by their smallest core row ID. A border row adjacent
to multiple core components joins the lowest-numbered one. The algorithm
retains O(rows) clustering state and one bounded score tile. It can rescan
the pinned snapshot to resolve core membership and border assignments without
storing all matching edges. Reuse a seed for repeatable sampled similarities.
Rust exposes `dbscan_file` with the same threshold and labeling rules.

### Evaluating a clustering from a saved index

`silhouette_score_file` gives the mean silhouette for cluster labels in snapshot
row order. `silhouette_samples_file` returns each row's coefficient for inspecting
poorly assigned points. Both functions use the index's pairwise distance
semantics and accumulate cluster totals directly from bounded tiles.

```python
import fast_vector_similarity as fvs

# One label for each row of the saved index.
labels = ["blue", "blue", "green", "green", "green"]
score = fvs.silhouette_score_file("candidates.fvs", labels, block_rows=128, seed=42)
samples = fvs.silhouette_samples_file("candidates.fvs", labels, block_rows=128, seed=42)
```

A row compares its mean distance within its cluster with the smallest mean
distance to another cluster. Singleton clusters and rows with zero distance
to both clusters receive 0. Supply at least two clusters and fewer clusters
than rows. An undefined pairwise distance raises an error identifying its row
IDs. Both functions validate the snapshot before returning a result.

With `n` rows, `c` clusters, and a block size of `b`, the calculation retains
O(n + b × c + b²) labels, sums, and scores, plus the prepared input blocks and
metric working storage. Every row is compared with every other row. An explicit
seed reproduces sampled distances across block sizes. Rust exposes the same
functions and accepts a slice of integer labels.

To compare candidate clusterings, supply their label sequences together. Each
distance tile contributes to every clustering before it is released. Sampled
metrics use the same draws for every assignment, and scores are returned in
input order. Working cluster totals grow with the sum of the cluster counts.

```python
means = fvs.silhouette_scores_file(
    "candidates.fvs", [labels_k2, labels_k3, labels_k4], seed=42, block_rows=128,
)
best_k = [2, 3, 4][max(range(len(means)), key=means.__getitem__)]
```

#### Sampling rows for large-corpus silhouette evaluation

Pass `sample_indices` to evaluate selected original rows against **all members
of the original clusters**. Each returned coefficient matches the same row in
a full evaluation, including its seeded pairwise distances. This reduces score
work from O(n²) to O(m × n) for `m` distinct selected rows; it does not redefine
clusters using only the sample.

```python
import random

# Sample original row IDs uniformly without replacement, independently of
# the optional seed controlling randomized similarity measures.
sample = random.Random(42).sample(range(len(labels)), min(1000, len(labels)))
estimated_mean = fvs.silhouette_score_file(
    "candidates.fvs", labels, sample_indices=sample, block_rows=128, seed=42,
)
selected_coefficients = fvs.silhouette_samples_file(
    "candidates.fvs", labels, sample_indices=sample, block_rows=128, seed=42,
)
```

Supply the complete label sequence and IDs from the original saved corpus.
Returned coefficients follow `sample_indices` order. Repeated IDs appear in
the output repeatedly, but their distances are computed once; repeated IDs
also receive repeated weight in the selected mean. Use a sample without
replacement to avoid that weighting. A one-row selection is valid when the
full labeling has enough clusters. An empty selection returns no coefficients;
the mean function requires at least one selected row. Omitting `sample_indices`
or passing `None` retains complete evaluation. IDs must be nonnegative integers;
NumPy integer arrays, including strided arrays, are supported.

The mean over selected rows estimates the complete mean; its accuracy depends
on which rows are selected and how many. The selected coefficients themselves
use the full cluster denominators and original pairwise scoring order. Only
anchor-to-corpus distances are evaluated, so undefined distances exclusively
between unselected rows do not block the selected result. An undefined distance
involving a selected row raises an error with the original row IDs.

All source records, checksums, and end-of-file are validated, even for an empty
selection. Repeated scans retain the same opened file identity and reject
in-place changes. Input memory stays bounded by the source block size, plus
O(n + m + block_rows × cluster_count) label, selection, and accumulation
storage and metric preparation. Candidate data is reread for each source block
containing selected rows; storage bandwidth can therefore remain significant
even when pair scoring is greatly reduced. Rust exposes
`silhouette_samples_file_selected(path, labels, sample_indices, seed, block_rows)`;
average its returned coefficients for a selected mean.

### Reusable cosine index and native array inputs

For repeated queries over the same embeddings, construct a `CosineIndex` once.
It owns a snapshot of the corpus, prepares each candidate's scale and norm once,
and reuses those values for every query. The Python class accepts nested numeric
sequences and float32/float64 array buffers, including NumPy arrays. NumPy is
optional. Results are native lists, without JSON encoding or decoding.

```python
import fast_vector_similarity as fvs

index = fvs.CosineIndex([
    [2.0, 0.0],
    [0.0, 1.0],
    [1.0, 0.0],
    [-1.0, 0.0],
    [0.0, 0.0],
])

assert len(index) == 5
assert index.dimensions == 2
assert index.top_k([1.0, 0.0], k=2) == [(0, 1.0), (2, 1.0)]
assert index.scores([1.0, 0.0]) == [1.0, 0.0, 1.0, -1.0, None]

# Query order is preserved; each result contains (original_row_index, score).
matches = index.top_k_many([[1.0, 0.0], [-1.0, 0.0]], k=2)
scores = index.scores_many([[1.0, 0.0], [-1.0, 0.0]])

# For an empty list, retain the desired query dimension explicitly.
empty_index = fvs.CosineIndex([], dimensions=768)
```

For a NumPy corpus, pass the array directly: `index = fvs.CosineIndex(embeddings)`.
Native float32/float64 buffers are copied in logical row order; Fortran arrays,
reversed axes, noncontiguous slices, and read-only arrays are supported. Float32
values are promoted to float64. Nonnative-endian NumPy arrays use numeric
conversion. An empty two-dimensional array retains its column count. An optional
`dimensions` argument must agree with the corpus shape.

All supplied Python coordinates must be finite real numbers; complex and boolean
inputs are rejected, including NumPy scalars and arrays. Wrong dimensions and invalid
coordinates raise `ValueError`, including with `k=0`; every query row is validated.
Zero vectors have undefined cosine scores: `scores` returns `None` at their
original positions, and `top_k` excludes them. Ties prefer the smaller original
row index. `k` defaults to 10, and values larger than the corpus return every
finite match. A zero query produces no ranked matches. An empty query is valid
for a zero-dimensional index and also produces no ranked matches.

Changing the original corpus after construction does not change the index.
Python buffers are copied while holding the GIL, and numerical computation
releases it. The immutable index can be queried concurrently. Multiple query
rows are processed in parallel, with bounded top-k storage and no full score
matrix. `scores_many` explicitly requests that full matrix and therefore uses
`O(queries * rows)` output storage.

The Rust API exposes the same reusable operations:

```rust
use fast_vector_similarity::CosineIndex;
use ndarray::array;

let corpus = array![[1.0, 0.0], [0.0, 1.0], [-1.0, 0.0]];
let index = CosineIndex::new(&corpus);
let matches = index.top_k(&array![1.0, 0.0], 2);
assert_eq!(matches[0].index, 0);
let results = index.top_k_many(&array![[1.0, 0.0], [-1.0, 0.0]], 2);
assert_eq!(results[1][0].index, 2);
```

Rust callers receive `NaN` for undefined full scores; non-finite corpus rows
retain their indices and are excluded from ranking. Dimension mismatches assert.
Construction and queries support logical `ndarray` layouts. The cached
coordinates and norms preserve the existing cosine arithmetic and rankings,
including extreme finite values and subnormals. Index storage is
`O(rows * dimensions)`, plus one norm per row. Each search still scans the
complete corpus; this is an exact cosine index with no approximate-neighbor
recall tradeoff. The existing batch JSON API remains available for every metric.

To compare repeated searches with the existing JSON API, run
`python python/benchmark_cosine_index.py --threads 4 --repeats 9` from the repository
after building the release extension and installing NumPy. The benchmark uses
the bundled Shakespeare embeddings and a seeded synthetic corpus, verifies
rankings against both the existing API and NumPy, and reports index construction
separately from query latency. Its preencoded JSON baseline excludes serialization.

### Approximate nearest-neighbor retrieval for cosine embeddings

For repeated queries against a large cosine corpus, `CosineLshIndex` builds
random-hyperplane hash tables over an existing prepared index. Queries visit
selected buckets and deduplicate the original row IDs. The final ranking uses
exact cosine scores within that shortlist. A true nearest neighbor can fall
outside it.

```python
cosine = fvs.CosineIndex.load("embeddings.fvs")
lookup = fvs.CosineLshIndex(cosine, tables=8, bits=12, seed=42)
neighbors = lookup.top_k(query, 10, probes_per_table=4)
neighbor_batches = lookup.top_k_many(queries, 10, probes_per_table=16)

# Reuse the candidate IDs to rerank with a different measure on the same rows.
shortlists = lookup.candidates_many(queries, probes_per_table=4)
ranked = spearman_index.top_k_many(queries, 10, candidate_indices_by_query=shortlists)
```

One probe visits the matching bucket in each table. Additional probes cross
combinations of hyperplane boundaries, ordered by the sum of squared query
projection margins. A bounded best-first search visits each signature at most
once; it does not construct all possible bit combinations. Increasing probes
on a fixed index can only add candidates. The maximum is `min(2**bits, 65536)`,
also available as `lookup.max_probes_per_table`. With at most 16 bits, probing
all `2**bits` buckets recovers the exact cosine ranking. The probe budget counts
empty buckets as well as occupied ones, and larger budgets require more work.
More bits generally make individual buckets smaller. More tables cost build
time and memory but give neighbors more opportunities to collide. Use exhaustive
`CosineIndex.top_k` to measure recall on representative queries.

The default is 8 tables of 12 bits with seed 0. Rust exposes
`CosineLshIndex::from_index`, `candidates`, `candidates_many`, `top_k`, and
`top_k_many`. Batched ranking preserves query order, accepts an inclusive
`min_score` and one optional original row ID per query in `exclude_indices`,
and matches independent single-query calls. Active shortlists are limited to
the worker count and discarded after each query is ranked, so ranking a batch
does not retain a complete query-by-corpus score matrix or all its shortlists.
Python releases the GIL during retrieval and ranking; NumPy arrays and ordinary
sequences follow the same logical row order and input validation as exact search.
The index shares the prepared cosine coordinates and stores the hyperplanes
plus one signature and row ID per valid row per table. Zero or nonfinite rows
have no postings.

#### Metadata filters for approximate search

Apply the same original-row metadata selections used by exact search directly
to LSH ranking. `candidate_indices` accepts a sequence of row IDs or a reusable
`CandidateSelection`. The filter is intersected with the probed buckets before
deduplication and ranking, so ineligible rows do not occupy the shortlist or
consume its top-k slots.

```python
eligible = fvs.CandidateSelection(allowed_row_ids, corpus_size=len(lookup))
neighbors = lookup.top_k(
    query, 10, probes_per_table=16, candidate_indices=eligible,
    min_score=0.6,
)
neighbor_batches = lookup.top_k_many(
    queries, 10, probes_per_table=16,
    candidate_indices_by_query=[allowed_for_first_query, allowed_for_second_query],
    exclude_indices=[first_query_source_row, None],
)
```

For a batch, use either one shared `candidate_indices` selection or one entry
per query in `candidate_indices_by_query`. Each entry may be a sequence, a
`CandidateSelection`, or `None` to allow all rows; an empty selection allows
none. A shared `exclude_index` and per-query `exclude_indices` both apply.
Scores, tie ordering, and the inclusive `min_score` use the original corpus
IDs. All selections, bounds, query counts, and probe budgets are validated even
for `k=0` or empty inputs. Selection objects can be reused across concurrent
searches and restored LSH snapshots with the same row numbering.

Filtering does not expand the probe budget or make retrieval exhaustive. A
selective filter may yield fewer than `k` matches even if other eligible rows
exist outside the visited buckets. Increase probes for wider retrieval, or use
the exact index for an exhaustive filtered search. Rust exposes
`top_k_filtered`, `top_k_many_filtered`, and `top_k_many_with_options`, using
the existing `SearchOptions` and `CandidateSelection` types.

#### Prepared queries and approximate neighbor graphs

Query an angular index with a saved cosine query corpus using `top_k_index`.
Both `CosineIndex` and cosine `SimilarityIndex` queries are accepted. Their
stored coordinates and norms are reused, so the original query vectors are
unnecessary and normalization is not repeated. Contiguous rows are borrowed;
strided rows may need a temporary row copy during scoring. The query index
must have the same dimension and cosine measure, but may have a different
number of rows.

```python
queries = fvs.CosineIndex.load("queries.fvs")
lookup = fvs.CosineLshIndex.load("embeddings.fvslsh")
matches = lookup.top_k_index(queries, 10, probes_per_table=16)
shortlists = lookup.candidates_index(queries, probes_per_table=16)

# Build a directed neighbor graph from the stored corpus itself.
graph = lookup.pairwise_top_k(10, probes_per_table=16, min_score=0.6)
```

`top_k_index` accepts the same shared and per-query selections, exclusions,
threshold, and probe budget as `top_k_many`. Results retain query order and
original candidate row IDs, and match searches using the original raw queries.
It retains one active shortlist per worker rather than all shortlists at once.
`candidates_index` returns reusable selections for reranking with another index.

`pairwise_top_k` searches the stored corpus rows and excludes each row's own
ID. Distinct rows containing the same vector remain eligible, and undefined
rows have empty neighbor lists. The result contains one list per original row.
Each edge uses the same canonical lower-ID scoring order as the exact pairwise
API, preserving its score bits, inclusive threshold behavior, and tie ordering.
Exhausting all buckets with at most 16 bits therefore reproduces the exact
cosine neighbor graph. At smaller probe budgets, true neighbors can be missed
and retrieved edges need not be symmetric.

The approximate graph scores retrieved candidates instead of requiring every
pair. It keeps the existing index, worker-local shortlists and top-k heaps, plus
O(rows × min(k, rows - 1)) graph output; it never creates a dense score matrix.
Large buckets or exhaustive probing can still require quadratic scoring.
Python releases the GIL for both prepared search and graph construction, and
both work after restoring a complete LSH snapshot. Rust exposes
`candidates_index`, `top_k_index`, `top_k_index_filtered`,
`top_k_index_with_options`, and `pairwise_top_k`.

#### Saving an approximate search index

Save the complete LSH index to retain its actual hyperplanes and bucket entries
across process restarts. The snapshot includes the prepared cosine corpus, so
loading it does not need the original embedding matrix or a separate index file:

```python
lookup.save("embeddings.fvslsh")
restored = fvs.CosineLshIndex.load("embeddings.fvslsh")
neighbors = restored.top_k_many(queries, 10, probes_per_table=16)

# The same self-contained format can be stored in a database or object store.
snapshot = lookup.to_bytes()
restored = fvs.CosineLshIndex.from_bytes(snapshot)
```

Rust provides `save`, `load`, `write_to`, and `read_from`. The versioned
little-endian format stores the exact prepared coordinates, norms, hyperplane
float bits, sorted postings, and configuration. Loading uses the saved planes;
it does not regenerate them from the seed or sort the buckets again. Query
results and candidate IDs are preserved for the same execution platform.

The loader checks both the embedded corpus and the complete LSH checksum,
rejects inconsistent lengths, invalid configurations, malformed planes,
duplicate or incorrect postings, truncation, and trailing bytes, and allocates
storage only after reading its data. It verifies each posting against the
stored corpus and planes, so load validation costs
`O(tables * bits * dimensions * valid_rows)`. Checksums detect accidental
corruption; they do not authenticate a snapshot.

`save` writes and syncs a private sibling temporary file before atomically
replacing the destination; failures preserve the previous file. Existing file
permissions are retained, and new Unix files use mode `0600`. String, bytes,
and `os.PathLike` paths are accepted. LSH snapshots use a separate `FVSLSH`
format: restore them with `CosineLshIndex`, while ordinary `.fvs` prepared-corpus
snapshots continue to use `CosineIndex` or `SimilarityIndex`.

### Reusable indexes for every similarity measure

Build a `SimilarityIndex` once when a corpus will serve multiple queries. It owns
a snapshot of the candidate matrix and fixes the metric at construction. Cosine
is the default; its candidate scaling and compensated norms are computed once.
Each search then prepares its query and computes compensated dot products against
the cached corpus. Spearman indexes similarly cache centered average ranks and
their norms, so later queries do not re-sort the candidate rows. NMI and JSD
indexes store compact bin labels and marginal statistics instead of the raw
floating-point corpus. Every path uses the shared metric implementation and the
same seeded row streams as the JSON batch API.

Hoeffding indexes also cache average ranks, retaining one representation of
each candidate. A raw query is ranked once per search; a prepared query index
supplies its ranks directly. Only joint ranking and the statistic remain
pair-dependent.

```python
import numpy as np
import fast_vector_similarity as fvs

corpus = np.array([[2, 0], [0, 1], [1, 0], [-1, 0], [0, 0]], dtype=np.float32)
index = fvs.SimilarityIndex(corpus)
query = np.array([1, 0], dtype=np.float64)

assert len(index) == 5
assert index.dimensions == 2
assert index.similarity_measure == "cosine_similarity"
assert index.top_k(query, 2) == [(0, 1.0), (2, 1.0)]
scores = index.scores(query)  # [1.0, 0.0, 1.0, -1.0, nan]

queries = np.array([[1, 0], [0, 1]], dtype=np.float64)
matches = index.top_k_many(queries, 2)
# [[(0, 1.0), (2, 1.0)], [(1, 1.0), (0, 0.0)]]
all_scores = index.scores_many(queries)  # one corpus-ordered list per query

# Every supported measure is available, including reproducible random metrics:
dependence = fvs.SimilarityIndex(corpus, "jensen_shannon_dependency_measure")
replayed = dependence.top_k_many(queries, 2, seed=42)
```

The native input handling is shared with `CosineIndex`: numeric sequences and
float buffers are accepted, including reversed, sliced, and column-major arrays.
Native float32/float64 buffers use bulk copying; other numeric arrays, including
non-native byte order, use numeric conversion. Inputs are snapshotted while
the GIL is held; index preparation and searches release it. Later mutations of
the source matrix do not change the index, and concurrent searches may share it.

`SimilarityIndex` score lists use floating-point `nan` for undefined statistics, including
zero cosine rows. Top-k returns `(original_row_index, score)` pairs, excluding
undefined scores and breaking exact score ties by the lower row index. All
supplied coordinates must be finite; malformed shapes, NaN/infinity, invalid
metric names, and invalid sizes/seeds raise `ValueError`. Query validation still
runs with `k=0` or an empty index. For an empty sequence corpus, use
`SimilarityIndex([], dimensions=d)` to declare its width; a shaped empty buffer
already carries this information. Empty query lists return empty results.

The index is an exact scan under its chosen metric. `top_k_many` stores at most
`queries * min(k, rows)` returned matches and does not allocate a full score
matrix. Multiple queries run in bounded parallel chunks with one bounded heap
per active chunk. A single query instead parallelizes corpus partitions. Metric
working storage is additional. `scores_many` intentionally returns the full
`queries * rows` score matrix. With a seed, each many-query result equals a
separate single-query call using that same seed; splitting or reordering queries
does not change their scores.

Rust exposes the same reusable core:

```rust
use fast_vector_similarity::{SimilarityIndex, SimilarityMeasure};
use ndarray::array;

let index = SimilarityIndex::new(
    array![[2.0, 0.0], [0.0, 1.0], [-1.0, 0.0]],
    SimilarityMeasure::CosineSimilarity,
);
let matches = index.top_k(&array![1.0, 0.0], 2, None);
let batches = index.top_k_many(&array![[1.0, 0.0], [0.0, 1.0]], 2, None);
assert_eq!(matches[0].index, 0);
assert_eq!(batches[1][0].index, 1);
```

The existing `CosineIndex` API delegates to this same search engine and retains
its `None` convention for undefined Python scores and default `k=10`.

Rust `SimilarityIndex` construction takes ownership of an `Array2`; it reuses that storage for
cosine scaling or centered Spearman ranks and adds one norm per row. Rust methods retain the existing
dimension-assertion and NaN contracts, including non-finite corpus rows.

### Searching with prepared query indexes

`scores_index` and `top_k_index` use the rows of one prepared index as queries
against another. This supports comparing saved corpora without keeping the
original raw query vectors. Both indexes must have the same measure and
dimension; their row counts can differ.

```python
import fast_vector_similarity as fvs

candidates = fvs.SimilarityIndex.load("candidates.fvs")
queries = fvs.SimilarityIndex.load("queries.fvs")

# One ranked list per query row; each match ID belongs to candidates.
matches = candidates.top_k_index(queries, 10, seed=42, min_score=0.0)

# A dense query-by-candidate matrix, when every score is needed.
scores = candidates.scores_index(queries, seed=42)

# An index can query itself, excluding only each row's own candidate ID.
neighbors = candidates.top_k_index(
    candidates, 10, seed=42, exclude_indices=list(range(len(candidates))),
)
```

Cosine/Pearson coordinates and norms, Spearman and Hoeffding ranks, and NMI/JSD
histogram labels and marginals are borrowed directly from the query index.
They are not normalized, centered, ranked, or binned again. Raw-only metrics
and noncontiguous coordinate rows need at most one query-row copy per active
worker; no complete query corpus is duplicated. Both indexes stay immutable
and can be shared across concurrent searches, including when they are the same
object. Python releases the GIL during numerical work.

With an explicit seed or a deterministic metric, results match `scores_many`
and `top_k_many` on the original raw query rows, including score bits and tie
ordering. Query rows retain their order; result IDs refer to the candidate
index. The seed follows the query-to-corpus contract: each query uses the
same supplied seed independently, and candidate row IDs determine random
streams. Pairwise graph APIs use their separately documented pair streams.

`top_k_index` accepts `candidate_indices`, `exclude_index`,
`exclude_indices`, and `min_score`. Shared selections and exclusions refer
to candidate row IDs. Per-query `exclude_indices` contains one candidate ID
or `None` for each query row. All filters and both index schemas are validated
even for `k=0` or empty inputs, and filtering happens before top-k selection.

The dense `scores_index` result requires O(query rows × candidate rows) output
storage. `top_k_index` uses O(query rows × min(k, eligible candidates)) output,
bounded worker heaps, and metric working storage, without a dense intermediate.
Both prepared indexes remain resident in memory during these calls.

Both Python index classes expose these methods and accept either index class
when its measure matches. `SimilarityIndex.scores_index` retains undefined
scores as `NaN`; `CosineIndex.scores_index` uses `None`, following their
existing score methods. Top-k excludes undefined results in both classes.

Rust exposes `scores_index(&SimilarityIndex, seed)`,
`top_k_index(&SimilarityIndex, k, seed)`, and
`top_k_index_filtered(&SimilarityIndex, k, seed, SearchOptions, exclusions)`
on `SimilarityIndex`, with forwarding methods on `CosineIndex` that omit the
seed argument, matching its existing deterministic API. These return
`Result<_, SearchError>`; mismatched measures report
`SearchError::IndexMeasureMismatch`. Existing saved-index formats are unchanged.


For batched reranking, pass `candidate_indices_by_query` to `top_k_many`
or `top_k_index`. Supply one shortlist per query. Each entry can be a
sequence of original candidate IDs, a reusable `CandidateSelection`, or
`None` to search the full index. An empty shortlist yields no matches for
that query. This lets a first retrieval stage pass distinct candidates to an
exact scoring stage without first scoring their union.

```python
index = fvs.CosineIndex([[1, 0], [0, 1], [-1, 0], [1, 0]])
matches = index.top_k_many(
    [[1, 0], [-1, 0], [0, 1]], k=2,
    candidate_indices_by_query=[[3, 0, 3], [1, 2], []],
)
assert matches == [[(0, 1.0), (3, 1.0)], [(2, 1.0), (1, 0.0)], []]
```

Use either `candidate_indices_by_query` or the shared `candidate_indices`.
Shared and per-query exclusions and the inclusive score threshold still apply.
Scores, seeded sampling, and tie ordering refer to the original row IDs.
Rust exposes `SimilarityIndex::top_k_many_with_options` for raw queries and
`SimilarityIndex::top_k_index_with_options` for prepared queries. Pass a slice
of `SearchOptions` in query order and the optional per-query exclusions.

### Saving and restoring prepared indexes

Save a prepared `SimilarityIndex` or `CosineIndex` once and restore it in another
process without supplying the original embeddings. The snapshot stores the
fixed measure, dimensions, row order, and the representation already used for
search: scaled cosine coordinates and norms, centered Pearson coordinates and
Spearman ranks with their norms, compact NMI/JSD bins and marginals, or raw
coordinates for the other measures.
Loading restores that state directly, without reranking or rebinning it.

```python
from pathlib import Path
import fast_vector_similarity as fvs

index = fvs.SimilarityIndex(
    [[10, 20, 20, 40], [4, 3, 3, 1], [7, 7, 7, 7]],
    "spearman_rho",
)
path = Path("corpus.fvs")
index.save(path)

restored = fvs.SimilarityIndex.load(path)
query = [1, 2, 2, 4]
assert restored.top_k(query, 2, seed=42) == index.top_k(query, 2, seed=42)
assert restored.dimensions == 4
assert len(restored) == 3

payload = index.to_bytes()  # optional explicit transport as immutable bytes
copy = fvs.SimilarityIndex.from_bytes(payload)
```

Both classes accept string, bytes, and `os.PathLike` paths, including
`pathlib.Path`. `CosineIndex` shares the same format with a cosine
`SimilarityIndex` and rejects snapshots for other measures. Restored indexes
remain immutable and safe for concurrent searches, including filtered and
many-query operations. Original row IDs, empty-matrix dimensions, undefined
rows, and cached floating-point bits are retained. Within the same numerical
runtime, deterministic and explicitly seeded searches reproduce their saved
index's score bits and rankings. Queries, filters, and seeds are supplied when
searching and are not part of the snapshot.

The versioned little-endian format includes a checksum for accidental
corruption. Loading rejects unsupported versions, inconsistent shapes or
prepared data, truncated streams, checksum failures, and trailing bytes. It
validates sizes and grows allocations only after reading actual payload bytes.
The checksum does not authenticate a file's origin. Invalid snapshots raise
`ValueError` in Python; filesystem failures retain `OSError` subclasses.

Hoeffding snapshots use version 2 to store average ranks and row validity.
Existing version-1 raw Hoeffding snapshots remain readable and are ranked once
during loading or streamed chunk decoding. Saving them writes the prepared
version-2 representation. Other measures retain their existing version-1
encoding. Older library versions cannot read the new Hoeffding representation.

`save` writes and syncs a sibling temporary file before atomically replacing the
destination. Parent directories must already exist; a failed write preserves
an existing destination and cleans up its temporary file. Path-based save/load
stream the representation without constructing another serialized corpus in
memory. `to_bytes`/`from_bytes` explicitly hold the byte representation as well
as the index. Loading still creates an owned in-memory index.

Rust provides `write_to(impl Write)` and `read_from(impl Read)` for stream I/O,
and `save(path)` / `load(path)` for files, on both index types. All return
`std::io::Result`. Stream writes may leave partial output on failure; use
`save` when replacing a file. The reader consumes one complete snapshot and
requires EOF after its checksum.

### Building saved indexes from bounded input batches

`SimilarityIndexWriter` creates a saved prepared corpus without holding the
complete corpus in memory. Its measure and dimension are fixed at construction.
Each `add_block` prepares and writes just the supplied rows, and `add_index`
writes a matching prepared `SimilarityIndex` or `CosineIndex` directly.

```python
import fast_vector_similarity as fvs

# batches yields matrices with 768 coordinates per row.
with fvs.SimilarityIndexWriter(
    "corpus.fvs", dimensions=768, similarity_measure="cosine_similarity",
) as writer:
    for block in batches:
        writer.add_block(block)
    print(writer.rows_written)

# Search the resulting file without loading the complete index.
search = fvs.StreamingTopKMany(queries, 10, seed=42)
search.add_file("corpus.fvs", chunk_rows=2048)
neighbors = search.matches()
```

Raw and prepared blocks can be interleaved, including empty blocks. Their rows
are concatenated in append order, and undefined statistics retain their row
positions. All nine metrics are supported. For the same input rows and metric,
the resulting bytes match a snapshot saved from one complete index. The output
uses the existing format and works with `load`, `read_from`, and streamed
`add_file` searches.

The writer holds bounded I/O buffers plus the current block and its preparation;
it retains no previous blocks. Because the final row count and histogram payload
size may be unknown initially, `finish()` fills the final header and makes one
bounded sequential pass over the temporary file to compute its checksum. That
pass adds disk I/O without loading the corpus into memory.

The destination is published atomically only after finalization and syncing.
An existing destination remains unchanged while blocks are appended. On Unix,
the temporary file is private; the published file preserves an existing
destination's permission bits, or uses mode 0600 for a new file. Parent
directories must already exist. Python accepts strings, bytes, and
`os.PathLike` paths, and releases the GIL during preparation and I/O.

A normal context-manager exit calls `finish()`; an exception before publication
calls `abort()` and propagates the exception. Explicit `abort()` and abandoning
an unfinished writer also discard its temporary output. `finish()` is
idempotent after success. Appending after closure or finishing an aborted or
failed writer raises `ValueError`; aborting an already finished writer leaves
the published file intact.

Invalid block data, dimensions, or measures do not consume rows and leave the
writer usable. A write or publication failure closes the writer and preserves
the destination; filesystem errors retain their `OSError` subclasses. Read-only
properties expose `rows_written`, `dimensions`, `similarity_measure`,
`closed`, and `finished`. Serialize operations on one writer; separate writers
can build different files concurrently.

Rust exposes `SimilarityIndexWriter::create(path, dimensions, measure)`,
`add_block(Array2<f64>)`, `add_index(&SimilarityIndex)`, `finish()`, and
`abort()`, with `std::io::Result` errors and matching lifecycle behavior.
The writer takes ownership of raw blocks and borrows prepared indexes only
during each append. Dropping an unfinished writer abandons its temporary file.


### Reading saved indexes in bounded batches

`SimilarityIndexReader(path, chunk_rows=4096)` reads a saved index as successive
`(row_offset, prepared_index)` batches. It supports every measure and preserves
the saved row order, dimensions, undefined rows, and cached preparation. The
offset identifies each batch's rows in the complete file. A returned index owns
its data and remains usable after the reader closes.

For exact top-k retrieval across two saved indexes, `ScoreFileTopK` reads
a batch of queries, scans the candidate file, and emits
`(first_query_row, match_lists)`. Each list holds up to `k` pairs of global
candidate ID and similarity. Higher scores rank first, exact ties favor the
smaller ID, and `min_score` is inclusive. Matching query and candidate IDs
are eligible by default, including when the same snapshot supplies both inputs.

```python
import json
import os
from pathlib import Path
from tempfile import TemporaryDirectory
import fast_vector_similarity as fvs

destination = Path("neighbors.jsonl")
with TemporaryDirectory(dir=destination.parent) as staging:
    pending = Path(staging) / "neighbors.jsonl"
    with pending.open("w", encoding="utf-8") as output:
        with fvs.ScoreFileTopK(
            "queries.fvs", "candidates.fvs", 10, seed=42,
            query_block_rows=128, candidate_block_rows=2048,
        ) as neighbors:
            for offset, rows in neighbors:
                for local_row, matches in enumerate(rows):
                    output.write(json.dumps({
                        "query_index": offset + local_row,
                        "matches": matches,
                    }) + "\n")
    os.replace(pending, destination)
```

Both block sizes default to 128. Memory depends on the active query and
candidate blocks, the per-query top-k results, and the metric's work space.
The iterator pins both open files and validates the complete snapshots on
exhaustion or successful `finish()`. The example publishes staged output
after validation. Set `start_row` and `stop_row` to partition or resume work
on a half-open range of query IDs. Each selected query searches every
eligible candidate. Reuse the iterator's `seed` to reproduce randomized scores across
partitions. Rust exposes the same traversal through `ScoreFileTopK::open`
and `ScoreFileTopK::open_range`.

#### Filtering saved-file top-k searches

`ScoreFileTopK` accepts `candidate_indices`, `exclude_index`, and
`exclude_self=False` alongside `min_score`. Candidate IDs refer to the entire
saved candidate corpus, even when `start_row` resumes inside a query block.
A selection may be an integer sequence, a NumPy integer array, or a reusable
`CandidateSelection`. It is validated, sorted, deduplicated, and owned by the
iterator; the caller can release its original filter after construction.

```python
with fvs.ScoreFileTopK(
    "queries.fvs", "candidates.fvs", 10, seed=42,
    candidate_indices=eligible_candidate_ids,
    exclude_index=blocked_candidate_id, min_score=0.75,
    exclude_self=True, start_row=resume_query_row,
    query_block_rows=64, candidate_block_rows=512,
) as neighbors:
    for offset, rows in neighbors:
        write_staged_neighbor_rows(offset, rows)
```

`exclude_index` removes one candidate for every query. With `exclude_self=True`,
original query row `i` excludes candidate row `i`, regardless of the two paths;
use it when those ID spaces identify the same entities. A query ID beyond the
candidate count excludes nothing. Different rows containing identical vectors
remain eligible. By default matching IDs are included, preserving existing
directed retrieval behavior.

All filters combine before ranking. Returned IDs and sampled streams remain
global across sparse gaps, candidate blocks, and resumed query ranges. The
owned selection occupies O(m) IDs for m unique selected rows; additional filter
storage is bounded by the active query and candidate blocks. Unselected data
still passes schema, checksum, and EOF validation. Empty selections, `k=0`,
and empty query ranges preserve that validation contract and all argument
checks. No full score matrix is allocated.

The iterator also exposes read-only `exclude_index` and `exclude_self`.
Rust adds `ScoreFileTopK::open_filtered` and `open_range_filtered`, accepting
a `SearchOptions` value and an explicit `exclude_self` boolean. Existing Rust
constructors retain their signatures and behavior.

The reader exposes `total_rows`, `rows_read`, `dimensions`, `similarity_measure`,
`chunk_rows`, `closed`, and `validated`. `rows_read` counts successfully decoded
rows, including rows discarded by `finish()`. A checksum failure can leave
`rows_read == total_rows` while `validated` is false.

The checksum is stored at the end of the snapshot. **Earlier batches remain
provisional until exhaustion or successful `finish()`.** The last batch is
returned only after the checksum and exact end of file have been validated.
`finish()` consumes and validates any unread data with bounded memory; a normal
context-manager exit calls it automatically, including after an early `break`.
`close()` releases the input without validating unread data, and exceptional
context exits close without masking the original exception. A normal context
exit requires validation, so explicitly closing an unfinished reader inside
that context raises `ValueError` at exit. An I/O or data
error closes the reader and subsequent iteration stops. Keep the file unchanged
during reading; atomic replacement by the index writer leaves an already-open
reader attached to its original file.

The same reader composes with `SimilarityIndexWriter` for bounded copying,
repacking, and legacy Hoeffding snapshot upgrades:

```python
with fvs.SimilarityIndexReader("source.fvs", chunk_rows=512) as reader:
    with fvs.SimilarityIndexWriter(
        "copy.fvs", reader.dimensions, reader.similarity_measure,
    ) as writer:
        for _, block in reader:
            writer.add_index(block)
        reader.finish()  # Validate before the writer publishes its destination.
```

Rust exposes `SimilarityIndexReader::open(path, chunk_rows)` for files and
`SimilarityIndexReader::new(reader, chunk_rows)` for any `Read`, including
nonseekable streams. Its iterator yields `io::Result<(usize, SimilarityIndex)>`.
It provides the same metadata and lifecycle methods; Rust callers explicitly
exhau