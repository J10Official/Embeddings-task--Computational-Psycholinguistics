# Word Embeddings: Similarity and Analogies

A computational psycholinguistics notebook exploring distributional word representations through cosine similarity, nearest neighbors, and word analogies using 50-dimensional GloVe vectors.

## Contents

- [CP.ipynb](CP.ipynb): the complete exercise, commentary, and saved outputs.
- Related but separate coursework: [APROCSA speech analysis](https://github.com/J10Official/Computational_Psycholinguistics_A1) and [reading-time analysis](https://github.com/J10Official/readingtime).

The exercises include comparing related and opposing word pairs, inspecting nearest neighbors, and considering why words such as `good` and `bad` can occur close together in a distributional embedding space.

## Open or rerun

Read the notebook directly on GitHub or open it in Jupyter/Kaggle with NumPy and pandas available. The original notebook loads vectors from:

```text
../input/glove-global-vectors-for-word-representation/glove.6B.50d.txt
```

The GloVe vector file is external and is not bundled here. Recreate the expected input-directory layout before rerunning; the original notebook and its paths have been preserved. Stored similarity scores describe the included experiment, rather than a general benchmark of embedding quality.
