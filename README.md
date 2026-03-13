Project Overview

This notebook was developed as the final assignment for the Introduction to Computational Cognitive Neuroscience course. It reflects my working understanding of representational similarity analysis (RSA) and representational geometry. The original project contributed to a poster presentation at the Computational and Mathematical Models in Vision (MODVIS) workshop, and the current notebook is a refined version of the code developed for that project.

The notebook simulates how a structured representational space for faces is affected by noisy measurement. Each face is represented as a high-dimensional feature vector that defines the underlying representational space. A ground-truth representational dissimilarity matrix (RDM) is first computed from the noise-free embeddings. Gaussian noise is then added to simulate noisy measurements, and the recovered similarity structure is evaluated using multiple distance matrices.
