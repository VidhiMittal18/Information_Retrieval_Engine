
# Information Retrieval: Social Media Text Processing

An Information Retrieval project focused on analyzing and preprocessing informal social media text using Python, Natural Language Processing (NLP), tokenization techniques, and regular expressions.

## Overview

Social media platforms contain informal language, hashtags, mentions, URLs, emojis, abbreviations, and repeated characters. These elements introduce challenges for conventional text-processing and information-retrieval systems.

This project explores two major aspects of social media text preprocessing:

1. **Task 1 – Performance Analysis of Different Tokenization Tools**
2. **Task 2 – Regex-Based Normalization of Repeated Characters**

Both experiments use a public Tesla-related Twitter/X dataset and evaluate different approaches to handling noisy social media text.

---

## Task 1: Performance Analysis of Different Tokenization Tools

### Objective

Compare different tokenization techniques based on their ability to preserve social-media-specific elements.

### Tokenizers Evaluated

- NLTK TweetTokenizer
- spaCy
- NLTK Word Tokenize

### Dataset

- Source: Public Tesla-related Twitter/X dataset
- Original dataset: 10,016 posts
- Experimental subset: 50 unique English-language posts

### Evaluation Parameters

- Hashtag preservation
- Mention preservation
- URL preservation
- Emoji preservation
- Total number of tokens generated
- Average tokens per post

### Experimental Results

| Tokenizer | Hashtag | Mention | URL | Emoji |
|---|---:|---:|---:|---:|
| NLTK TweetTokenizer | 100% | 100% | 100% | 95.35% |
| spaCy | 0% | 0% | 97.78% | 95.35% |
| NLTK Word Tokenize | 0% | 0% | 0% | 34.88% |

### Token Generation

| Tokenizer | Total Tokens |
|---|---:|
| NLTK TweetTokenizer | 1,814 |
| spaCy | 2,013 |
| NLTK Word Tokenize | 2,151 |

### Key Finding

NLTK TweetTokenizer performed best overall for preserving social-media-specific structures. NLTK Word Tokenize generated the highest number of tokens, partly because it split certain social-media elements into smaller units.

---

## Task 2: Regex-Based Normalization of Repeated Characters

### Objective

Detect and normalize excessive character repetitions in informal social media posts while preserving important text structures.

### Dataset

- Source: Same Tesla-related Twitter/X dataset
- Task 1 posts excluded: 50
- Remaining matching posts: 159
- Experimental subset: 100 posts
- Sampling configuration: `random_state=42`

### Regex Pattern

```python
([A-Za-z])\1{2,}
```

The pattern identifies alphabetic characters repeated at least three consecutive times.

### Normalization Examples

| Original Text | Normalized Text |
|---|---|
| Goood morning Twitter | Good morning Twitter |
| Broooooooo congrats | Bro congrats |
| teslaaaaa | tesla |
| noooooothing | nothing |
| sweeeeet! | sweet! |
| Nyaaaaaaaaa... | Nya... |

### Normalization Pipeline

1. Inspect the dataset for repeated-character patterns.
2. Identify excessive alphabetic repetitions using regular expressions.
3. Temporarily protect URLs, mentions, and hashtags.
4. Apply repeated-character normalization to the remaining text.
5. Restore the protected elements.
6. Compare original and normalized posts.
7. Analyze successful corrections and potential errors.

### Key Findings

- Regular expressions provide an efficient way to identify repeated-character patterns.
- Lexical correction helps recover conventional word forms.
- URLs, mentions, and hashtags are protected during normalization.
- Excessive normalization can remove meaningful emphasis.
- Cashtags and other structured entities require additional protection.

---

## Technologies and Libraries

- **Programming Language:** Python
- **NLP Libraries:** NLTK, spaCy
- **Data Processing:** Pandas
- **Text Processing:** Regular Expressions (Regex)
- **Emoji Processing:** Python emoji library
- **Data Formats:** CSV, TXT

---

## Repository Structure

```text
IRassignment/
│
├── data/
│   ├── Tesla.csv
│   ├── task1_posts.csv
│   ├── task1_post.csv
│   ├── task1_ground_truth.csv
│   ├── task2_posts.csv
│   └── task2_normalized.csv
│
├── results/
│   ├── tokenizer_output.txt
│   ├── tokenizer_results.csv
│   ├── evaluation_summary.csv
│   ├── error_analysis.txt
│   └── task2_repeated_patterns.txt
│
├── src/
│   ├── check_dataset.py
│   ├── select_ds.py
│   ├── ground_truth.py
│   ├── tokenization.py
│   ├── evaluation.py
│   ├── error_analysis.py
│   ├── task2_post.py
│   ├── task2_inspect.py
│   ├── task2_normalize.py
│   └── task2_cpmparre.py
│
├── .gitignore
└── README.md
```

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/VidhiMittal18/IRassignment.git
```

### 2. Navigate to the Project Directory

```bash
cd IRassignment
```

### 3. Install Required Libraries

```bash
pip install pandas nltk spacy emoji
```

### 4. Download the spaCy English Model

```bash
python -m spacy download en_core_web_sm
```

### 5. Run the Python Scripts

Navigate to the `src/` directory and execute the relevant scripts according to the experiment.

---

## Limitations

- The experiments use a Tesla-focused dataset, which may not represent all social media domains.
- Task 1 uses a relatively small experimental subset of 50 posts.
- Complex Unicode emoji sequences can create tokenization difficulties.
- Regex-based normalization cannot always identify the intended word.
- Repeated characters may represent meaningful emphasis rather than spelling noise.
- Cashtags and other structured social-media elements require additional protection mechanisms.

---

## Project Reports

Detailed experimental methodology, results, observations, and conclusions are available in the project reports:

- **Task 1:** Performance Analysis of Different Tokenization Tools.
- **Task 2:** Regex-Based Normalization of Repeated Characters in Social Media Posts.

---

## GitHub Repository

[IRassignment – Information Retrieval Project](https://github.com/VidhiMittal18/IRassignment)

---

## Conclusion

This project demonstrates how different NLP preprocessing techniques affect the handling of informal social media text. The first experiment compares tokenization tools based on their ability to preserve social-media-specific elements, while the second explores regex-based normalization of repeated characters.

Together, these experiments highlight the importance of selecting appropriate text preprocessing strategies for building effective information-retrieval systems.

