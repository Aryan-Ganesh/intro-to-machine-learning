# Lecture 1 – Linear Classifiers

## Overview

This module explores the mathematical foundations of linear classification and the implementation of a binary classifier from scratch using Python and NumPy.

## Concepts Explored

- Linear classifiers and decision boundaries
- Dot products and scalar projections
- Linear separability
- 0-1 loss function
- Training error and test error
- Parameters and hyperparameters
- Random search learning algorithm
- Maximum-margin intuition

## Implementation

- Developed a binary linear classifier from scratch.
- Implemented a random search algorithm to identify suitable model parameters.
- Evaluated classifier performance on training and unseen test data.
- Visualized and compared decision boundaries using Matplotlib.

## Experimental Results

| Metric | Classifier A | Classifier B |
|---|---|---|
| Training Error | 0% | 0% |
| Test Error | 16.67% | 0% |

## Key Takeaways

- Zero training error does not guarantee zero test error.
- Different decision boundaries can achieve identical training performance.
- A larger margin can improve resistance to small changes in input features.
- Increasing the number of random parameter samples can improve the chances of finding a better classifier.

## Libraries Used

- NumPy
- Matplotlib

## Reference

MIT Introduction to Machine Learning — Lecture 1.
