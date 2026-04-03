# NLTK-Library
# Notebook Overview: Word Sense Disambiguation (WSD) and Data Loading

This notebook demonstrates Word Sense Disambiguation (WSD) using NLTK's Lesk algorithm and performs initial data loading and inspection using Pandas.

## Table of Contents
1.  [Setup and Library Imports](#Setup-and-Library-Imports)
2.  [NLTK Downloads and WSD Examples](#NLTK-Downloads-and-WSD-Examples)
3.  [Data Loading and Initial Exploration](#Data-Loading-and-Initial-Exploration)

## 1. Setup and Library Imports
This section imports necessary libraries for data manipulation, visualization, and Natural Language Processing.

*   `pandas` for data handling
*   `numpy` for numerical operations
*   `matplotlib.pyplot` and `seaborn` for plotting
*   `nltk` for natural language processing tasks
*   `spacy` for advanced NLP (though not fully utilized in current cells)

## 2. NLTK Downloads and WSD Examples
This section focuses on Word Sense Disambiguation. It downloads essential NLTK data and then uses the Lesk algorithm to differentiate between different meanings of the word 'bank' in various contexts. It also demonstrates how to retrieve definitions for different parts of speech (e.g., noun, verb) for a given word using WordNet.

### Key Concepts:
*   **Word Sense Disambiguation (WSD):** The process of identifying which sense of a word is used in a sentence when the word has multiple meanings.
*   **Lesk Algorithm:** A WSD algorithm that works by comparing the dictionary definition of an ambiguous word with the context of the sentence.
*   **WordNet:** A lexical database for the English language, grouping words into sets of synonyms called synsets, providing short definitions and usage examples.

## 3. Data Loading and Initial Exploration
This part of the notebook loads a dataset named `TUANDROMD.csv (1).zip` into a pandas DataFrame. It then displays the head of the DataFrame and creates a subset `df_permission` for initial exploration of specific columns.

### Key Operations:
*   Loading a CSV file into a DataFrame.
*   Displaying the first few rows (`df.head()`).
*   Slicing the DataFrame to create a new one with selected columns (`df_permission`).
