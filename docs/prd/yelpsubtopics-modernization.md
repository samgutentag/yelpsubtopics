# Yelpsubtopics Modernization

## Problem Statement

The original yelpsubtopics project extracts feedback subtopics from Yelp restaurant reviews
using LDA (Latent Dirichlet Allocation) and assigns subtopic ratings via token-overlap matching.
LDA operates on word co-occurrence, not meaning — "terrible wait" and "waited forever" can land
in different topics because they share no tokens. The token-overlap tagger compounds this: it
counts keyword matches against a fixed list, missing reviews that express the same concept in
different words.

There is no evaluation layer. The original project has no way to measure whether the 9 identified
subtopics are correctly assigned. Decisions were made by gut-checking topic word lists, not by
measuring precision or recall against labeled data.

This limits the project's value as a portfolio artifact and leaves a gap in demonstrating
product-level thinking around feedback intelligence.

## Product Goals

- Replace the LDA pipeline with a semantic embedding approach (BERTopic) that clusters reviews
  by meaning, not word overlap
- Replace token-overlap tagging with zero-shot classification for subtopic assignment
- Add an LLM insight layer that generates human-readable cluster labels and summaries
- Add a formal evaluation layer with a labeled gold set, confusion matrix, and precision/recall
  metrics
- Preserve the comparative benchmarking tool — the strongest product-layer thinking in the
  original project
- Ship as a published portfolio artifact (blog post + clean GitHub repo)

## Success Criteria

- BERTopic pipeline running on 50k+ reviews with meaningful cluster output
- Zero-shot classifier assigning subtopic labels with measurable accuracy
- Claude API generating cluster labels and one-sentence insight summaries
- 150-200 review gold set manually labeled
- Confusion matrix and precision/recall computed and charted
- Comparison benchmarking tool working on new pipeline output
- Blog post published on gutentag.world
- GitHub repo cleaned up with updated README including charts
- Both links ready to drop into resume Projects section

## Scope

### In Scope (v1)

- BERTopic pipeline on a 50-100k review sample (not full 496k unless time permits)
- Zero-shot classification using facebook/bart-large-mnli via HuggingFace
- Claude API insight layer for cluster labeling and summaries
- Gold set labeling (150-200 reviews, timeboxed to 2 hours)
- Evaluation notebook with confusion matrix and precision/recall
- Port of the comparison benchmarking tool to new pipeline output
- Data wrangling port (same AZ restaurant filter, same business.json + review.json source)
- Blog post and README writeup

### Out of Scope (v1)

- Full 496k review run (only if time permits after sample validation)
- Production deployment or serving infrastructure
- Real-time inference or streaming pipeline
- Multi-state or multi-city expansion beyond Arizona
- Custom model fine-tuning (using pre-trained models only)
- Automated labeling pipeline (gold set is manually labeled)
- UI or dashboard beyond static charts

## User Experience

Three audiences consume the output of this project:

**The analyst (Sam):** Runs notebooks sequentially to produce subtopic ratings and comparison
reports. The workflow is: wrangle data, run BERTopic, run zero-shot classifier, generate LLM
labels, evaluate against gold set, produce comparison reports. Each notebook reads the output
of the previous one.

**The blog reader:** Sees a before/after narrative — what the original project did, what changed,
and why. Key visuals are the BERTopic cluster chart and the confusion matrix. The reader should
come away understanding why semantic embeddings beat bag-of-words for feedback analysis.

**The interviewer:** Reviews the repo and blog post as a portfolio artifact. The comparison
benchmarking tool demonstrates product thinking. The evaluation layer demonstrates PM rigor.
The LLM insight layer demonstrates awareness of current tooling.

## Architecture

```mermaid
flowchart LR
    subgraph Data["Data Wrangling"]
        A[business.json] --> B[Filter to AZ restaurants]
        C[review.json] --> D[Filter to restaurant reviews]
        B --> D
        D --> E[Clean + prune short reviews]
    end

    subgraph Pipeline["BERTopic Pipeline"]
        E --> F[Sentence embeddings\nall-MiniLM-L6-v2]
        F --> G[UMAP\ndimension reduction]
        G --> H[HDBSCAN\nclustering]
        H --> I[c-TF-IDF\ntopic representation]
    end

    subgraph Classification["Subtopic Assignment"]
        I --> J[Zero-shot classifier\nBART-large-MNLI]
        J --> K[Map clusters to\n9 subtopic taxonomy]
    end

    subgraph Insight["LLM Layer"]
        K --> L[Claude API\ncluster labels + summaries]
    end

    subgraph Evaluation["Evaluation"]
        K --> M[Gold set\n150-200 labeled reviews]
        M --> N[Confusion matrix\nprecision / recall]
    end

    subgraph Reporting["Comparison Reports"]
        K --> O[Subtopic ratings\nper restaurant]
        O --> P[Benchmarking tool\nchain / zip / cuisine peers]
    end
```

## Non-Functional Requirements

- **Performance**: BERTopic pipeline should complete on 50k reviews within 2 hours on a modern
  MacBook. Embedding is the bottleneck — sentence-transformer inference dominates wall time.
- **Security**: Anthropic API key stored in environment variable, never committed. No other
  sensitive data — Yelp dataset is public.
- **Observability**: Notebook cell timing via simple `time_marker()` pattern carried over from
  original project. No production logging needed.

## Alternatives Considered

- **LDA (status quo)**: The original approach. LDA finds topics through word co-occurrence
  statistics and has no concept of semantic meaning. Preprocessing (lemmatization, frequency
  pruning) partially compensates, but fundamentally "terrible wait" and "waited forever" may
  still land in different topics. Rejected because modern embedding-based approaches handle
  this natively.

- **Fine-tuned classifier instead of BERTopic + zero-shot**: Train a supervised classifier
  directly on the 9 subtopic labels. Would require a large labeled training set upfront (not
  just 150-200 reviews) and wouldn't demonstrate the unsupervised discovery aspect. The
  two-layer approach (BERTopic for discovery, zero-shot for assignment) mirrors how products
  like Unwrap.ai handle the cold-start problem — you don't always have labels when you start.

- **LLM for everything (skip BERTopic, classify entirely with Claude/GPT)**: Send each review
  to an LLM for subtopic classification. Would work but at significant cost (~$50-100 for 50k
  reviews at current API pricing) and wouldn't demonstrate the embedding + clustering pipeline
  that underpins most production feedback intelligence systems. The LLM is more valuable as an
  insight layer on top of structured clusters than as a brute-force classifier.

## Future Considerations (v2+)

- Full 496k review run with performance benchmarks
- Drift detection — how subtopic distributions shift over time
- Automated labeling pipeline to expand the gold set beyond 200 reviews
- Interactive dashboard (Streamlit or similar) for comparison reports
- Multi-city expansion to validate that the 9 subtopic taxonomy generalizes
- Fine-tuned embedding model on restaurant review domain
- Enterprise readiness assessment — what would need to be true to ship this as a product
