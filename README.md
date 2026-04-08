# Extracting Subtopic Ratings from Yelp Review Text

This project extracts feedback subtopics from Yelp restaurant reviews and rates each restaurant
on 9 dimensions: food quality, customer service, wait time, atmosphere, ordering, cleanliness,
menu options, value, and retention.

Originally built with LDA and token-overlap tagging. Modernized with BERTopic, zero-shot
classification, and an LLM insight layer.

## The Problem

A star rating tells you *how much* someone liked a restaurant. It doesn't tell you *why*. A
3-star review could mean "great food, terrible service" or "mediocre everything." If you could
break reviews into what specifically the reviewer was talking about, you could give restaurants
(and diners) much more useful information.

## Original Approach (LDA)

The original project trained an LDA model on 496,000 Arizona restaurant reviews and extracted
50 topics, which were manually pruned to 9 subtopics. Reviews were tagged via token-overlap
counting: if enough keywords from a subtopic appeared in the review text, that subtopic was
assigned.

This worked, but LDA doesn't understand meaning. "Terrible wait" and "waited forever" could
land in different topics because they share no tokens. The token-overlap tagger compounded
this by missing reviews that expressed concepts in different words.

## Modernized Approach

### BERTopic for Topic Discovery

BERTopic uses sentence embeddings (`all-MiniLM-L6-v2`) to cluster reviews by semantic meaning.
UMAP reduces dimensions, HDBSCAN clusters, and c-TF-IDF extracts representative words.

The first pass found 598 micro-topics. After tuning with stopword removal and topic merging,
29 topics remained with clean representations. Cleanliness, customer service, and ordering
emerged as distinct clusters without any guidance.

### Zero-Shot Classification for Subtopic Assignment

Each review is scored against all 9 subtopic labels using `facebook/bart-large-mnli`. Unlike
BERTopic (which assigns one topic per review), zero-shot classification is multi-label: a
review can score high on food quality, atmosphere, and value simultaneously.

### LLM Insight Layer

Claude generates human-readable labels and summaries for each BERTopic cluster, replacing
the manual "look at the word list and name the topic" step.

### Formal Evaluation

A 200-review gold set with precision/recall metrics per subtopic. The original project
had no evaluation layer.

## Results

> **Note:** These results are from a 5K review sample used to validate the pipeline end-to-end.
> A full run against all 120K reviews is planned and will update these numbers. The pipeline,
> evaluation framework, and comparison tooling are all in place and will run identically on the
> full dataset.

### Evaluation (5K sample, 0.5 threshold)

| Subtopic | Precision | Recall | F1 |
|----------|-----------|--------|------|
| food_quality | 0.85 | 0.87 | 0.86 |
| cleanliness | 0.75 | 0.77 | 0.76 |
| ordering | 0.59 | 0.87 | 0.70 |
| customer_service | 0.67 | 0.70 | 0.68 |
| wait_time | 0.55 | 0.86 | 0.67 |
| menu_options | 0.48 | 0.75 | 0.59 |
| atmosphere | 0.44 | 0.80 | 0.57 |
| retention | 0.29 | 0.92 | 0.44 |
| value | 0.29 | 0.90 | 0.44 |
| **macro avg** | **0.55** | **0.83** | **0.63** |

Optimal threshold is 0.80 (macro F1 = 0.70). Retention and value over-trigger because positive
reviews implicitly signal both even when the reviewer doesn't explicitly discuss them.

![Confusion Matrices](charts/confusion_matrices.png)

![Precision and Recall](charts/precision_recall.png)

![Threshold Analysis](charts/threshold_analysis.png)

### Comparison Reporting Tool

The comparison tool benchmarks any restaurant against its peers on all 9 subtopics:

- **Chain comparison**: this location vs all other locations of the same chain
- **Zip code comparison**: this restaurant vs all others in the same zip code
- **Cuisine comparison**: this restaurant vs all others serving similar food

Example: Subway in Tucson vs chain average and zip code peers.

![Chain Comparison](charts/reports/subway_chain_comparison.png)
![Zip Code Comparison](charts/reports/subway_zipcode_comparison.png)
![Cuisine Comparison](charts/reports/subway_cuisine_comparison.png)

## Repo Structure

```
yelpsubtopics/
├── README.md
├── requirements.txt
├── .gitignore
├── docs/
│   ├── prd/                              # product requirements
│   └── trd/                              # technical requirements
├── notebooks/
│   ├── 00_data_wrangling.ipynb           # filter to AZ restaurants + reviews
│   ├── 01_bertopic_pipeline.ipynb        # BERTopic first pass
│   ├── 01b_bertopic_tuning.ipynb         # tune clusters + stopword removal
│   ├── 02_zero_shot_classification.ipynb # full run (120K reviews)
│   ├── 02_zero_shot_classification_5k.ipynb # validation sample
│   ├── 03_llm_insight_layer.ipynb        # Claude API cluster labeling
│   ├── 04_evaluation.ipynb               # gold set + confusion matrix
│   └── 05_comparison_reporting.ipynb     # benchmarking tool
├── clean_data/                           # gitignored, generated by notebooks
├── models/                               # gitignored, generated by notebooks
├── charts/                               # evaluation and comparison charts
├── source_data/                          # gitignored, Yelp Open Dataset
├── DataWrangling/                        # original notebooks (preserved)
├── TopicModelling/                       # original notebooks (preserved)
└── SubTopicReviews/                      # original notebooks (preserved)
```

## Reproduce This Work

### Prerequisites

- Python 3.12+ (via [pyenv](https://github.com/pyenv/pyenv))
- [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/)

### Setup

```bash
# install Python 3.12
pyenv install 3.12.13
pyenv local 3.12.13

# create virtual environment
python -m venv .venv
source .venv/bin/activate

# install dependencies
pip install -r requirements.txt

# download Yelp dataset and place in source_data/
# you need: yelp_academic_dataset_business.json and yelp_academic_dataset_review.json
```

### Order of Operations

Run notebooks sequentially. Each reads the output of the previous:

1. `notebooks/00_data_wrangling.ipynb`
2. `notebooks/01_bertopic_pipeline.ipynb`
3. `notebooks/01b_bertopic_tuning.ipynb`
4. `notebooks/02_zero_shot_classification.ipynb` (or `_5k` for a quick test)
5. `notebooks/03_llm_insight_layer.ipynb` (requires `ANTHROPIC_API_KEY` in `.env`)
6. `notebooks/04_evaluation.ipynb`
7. `notebooks/05_comparison_reporting.ipynb`

### Environment Variable

The LLM insight layer requires an Anthropic API key:

```bash
echo "ANTHROPIC_API_KEY=sk-ant-..." > .env
```

## Data

[Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/). The current
release yields 1,381 Arizona restaurants and 120,968 reviews (the original project used a
different release with 7,066 restaurants and 496K reviews).

## Built With

- [BERTopic](https://maartengr.github.io/BERTopic/) for semantic topic modeling
- [sentence-transformers](https://www.sbert.net/) for review embeddings
- [HuggingFace Transformers](https://huggingface.co/docs/transformers/) for zero-shot classification
- [Anthropic Claude API](https://docs.anthropic.com/) for cluster labeling
- [scikit-learn](https://scikit-learn.org/) for evaluation metrics
- [pandas](https://pandas.pydata.org/), [matplotlib](https://matplotlib.org/), [seaborn](https://seaborn.pydata.org/)

## Author

**Sam Gutentag** - [GitHub](https://github.com/samgutentag) - [gutentag.world](https://gutentag.world)

## Acknowledgments

- The [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/)
- Original project mentorship from [Simon Worgan](https://www.linkedin.com/in/simon-worgan-44613138/) and [Springboard](https://www.springboard.com)
