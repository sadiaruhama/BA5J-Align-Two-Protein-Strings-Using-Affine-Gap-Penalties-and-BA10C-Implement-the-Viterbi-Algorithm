# Rosalind – Align Two Protein Strings Using Affine Gap Penalties (BA5J)

Python solution to the **BA5J: Align Two Protein Strings Using Affine Gap Penalties** problem from the Rosalind Bioinformatics Textbook Track.

## Problem Description

Given two protein sequences, compute an optimal global alignment using the **BLOSUM62 substitution matrix** and an **affine gap penalty model**.

Unlike a constant gap penalty, affine gap penalties distinguish between opening a gap and extending an existing gap, producing biologically more realistic sequence alignments.

## Algorithm

The solution implements dynamic programming with three scoring matrices:

- Match/Mismatch matrix
- Gap in the first sequence
- Gap in the second sequence

The optimal alignment is recovered through traceback.

## Technologies

- Python
- Dynamic Programming
- Sequence Alignment
- BLOSUM62
- Affine Gap Penalties
- Bioinformatics



## How to Run

```bash
python solution.py
```

## Concepts Covered

- Global Sequence Alignment
- Dynamic Programming
- Affine Gap Penalties
- Protein Sequence Analysis
- Computational Biology

## Source

- Rosalind Textbook Track – BA5J
- https://rosalind.info/problems/ba5j/

# Rosalind – Implement the Viterbi Algorithm (BA10C)

Python solution to the **BA10C: Implement the Viterbi Algorithm** problem from the Rosalind Bioinformatics Textbook Track.

## Problem Description

Given a Hidden Markov Model (HMM) and an observed sequence, determine the most probable hidden-state path that generated the observations using the **Viterbi algorithm**.

## Algorithm

The solution implements the Viterbi dynamic programming algorithm by:

1. Initializing state probabilities.
2. Computing the most probable transition for each observation.
3. Recording backtracking information.
4. Recovering the optimal hidden-state sequence.

## Technologies

- Python
- Hidden Markov Models (HMM)
- Viterbi Algorithm
- Dynamic Programming
- Bioinformatics



## How to Run

```bash
python solution.py
```

## Concepts Covered

- Hidden Markov Models
- Viterbi Algorithm
- Probabilistic Modeling
- Dynamic Programming
- Sequence Analysis

## Source

- Rosalind Textbook Track – BA10C
- https://rosalind.info/problems/ba10c/

## License

This repository is intended for educational purposes.
