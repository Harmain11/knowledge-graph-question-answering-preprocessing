# Knowledge Graph Question Answering Preprocessing

## Overview
This notebook provides comprehensive preprocessing and loading utilities for several benchmark knowledge graph question answering (KGQA) datasets and knowledge graphs. It supports datasets like ComplexWebQuestions (CWQ), SimpleQuestions (Wikidata version), WebQSP, and large-scale knowledge graphs from Freebase and Wikidata. It includes robust JSON handling, text cleaning, dataset splitting, triple loading, and knowledge graph construction.

## Features
- Load and clean multiple KGQA dataset splits (train, dev, test).
- Robust JSON loading with automatic minor error correction.
- Support for JSON Lines and tab-separated text dataset formats.
- Cleaning and normalization of textual data (questions, entities, relations).
- Load large KG triple files and build efficient in-memory knowledge graph structures.
- Merge additional triples into existing knowledge graphs.
- Dataset splitting support for training and development subsets.
- Handles knowledge graphs from Freebase and Wikidata.
- Utilities for downloading large resources and handling missing files gracefully.

## Tech Stack
- Python
- Jupyter Notebook / Google Colab
- Libraries: json, os, re, random, requests, tarfile

## How to Use
1. Clone or download this repository.
2. Place the required dataset and knowledge graph files as specified in the `FILES` dictionary.
3. Open the notebook `knowledge-graph-qa-preprocessing.ipynb` in Jupyter or Google Colab.
4. Execute the notebook cells to preprocess and load datasets and knowledge graphs.
5. Use the resulting cleaned and processed data for downstream KGQA model training or analysis.

## Status
This notebook is organized and prepared for GitHub presentation, focusing on clean code and clear data processing steps without including dataset downloads or API secrets.