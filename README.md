# Chat-bot-Sentiment-BERT

## Repository overview

**Repository:**
[michaelventura01/Chat-bot-Sentiment-BERT](https://github.com/michaelventura01/Chat-bot-Sentiment-BERT)\
**Topic:** Sentiment classification for short social-media text using
BERT-family models and hybrid recurrent architectures.

This repository documents an experimental study of sentiment
classification for short social-media messages. The README summarizes a
research paper published in the *Journal of Big Data* in 2023 and links
to a Hugging Face model resource.

The task is to classify text into three sentiment categories:

-   **Positive**
-   **Negative**
-   **Neutral**

> **Scope clarification:** The repository README describes a research
> study and its methods/results. It does not, by itself, establish that
> this repository contains a deployed chatbot, production inference
> service, complete training pipeline, or independently reproduced
> benchmark results.

## Research reference

-   **Paper:** *Sentiment analysis classification system using hybrid
    BERT models*
-   **Authors:** Amira Samy Talaat et al.
-   **Publication:** *Journal of Big Data*, Volume 10, Article 110
    (2023)
-   **Paper:**
    https://journalofbigdata.springeropen.com/articles/10.1186/s40537-023-00781-w
-   **Hugging Face resource linked in the repository:**
    https://huggingface.co/verneylmavt/bert-base-uncased_sentiment-analysis

The README presents the paper as the basis for the repository's study
summary.

## Problem and objective

Short social-media messages contain informal language, hashtags, URLs,
punctuation, numbers, and emojis. These elements can affect how
sentiment is expressed and interpreted.

The research objective is to improve sentiment classification by
combining pretrained transformer representations with bidirectional
recurrent layers, then comparing those hybrid approaches with classical
machine-learning methods and pretrained transformer baselines.

## Methods described

The README describes three broad model families.

### 1. Classical machine-learning baselines

The comparison includes:

-   Decision trees
-   Support Vector Machines (SVM)
-   Naive Bayes
-   Logistic regression

These methods provide conventional machine-learning baselines for the
sentiment-classification task.

### 2. Pretrained transformer models

The study compares pretrained transformer approaches, including:

-   BERT-family models
-   RoBERTa-style models
-   DistilBERT

### 3. Hybrid transformer and recurrent architectures

The hybrid approaches add bidirectional recurrent layers to pretrained
transformer representations. The recurrent components described are:

-   **BiGRU** --- Bidirectional Gated Recurrent Unit
-   **BiLSTM** --- Bidirectional Long Short-Term Memory

The README gives examples of stacked combinations such as BERT followed
by BiGRU/BiLSTM layers. These are descriptions of the study's
experimental architectures; the README alone does not confirm which
model implementations or checkpoints are present in this repository.

## Data and preprocessing

The study summary refers to **three public, labeled tweet datasets**,
with positive, negative, and neutral sentiment labels.

The preprocessing steps described include:

1.  Text normalization.
2.  Handling or removal of hashtags.
3.  Handling or removal of URLs.
4.  Processing numbers and punctuation.
5.  Optional emoji removal.
6.  Tokenization for transformer-based models.

### Why emojis matter

The README highlights that emojis can carry sentiment information. In
the reported experiments, removing emojis reduced performance on some
datasets. Emoji handling should therefore be treated as an experimental
preprocessing choice rather than an automatic cleaning step.

## Experimental configuration reported

The README lists the following training configuration:

  Parameter            Reported setting
  ------------------ ------------------
  Training split                    80%
  Validation split                  10%
  Test split                        10%
  Optimizer                       AdamW
  Learning rate                    5e-5
  Batch size                         16
  Epochs                             10

These values are reproduced from the repository's research summary. They
should not be interpreted as verified settings for every artifact in the
repository without inspecting the corresponding training code.

## Results summarized in the README

The repository's README reports the following findings from the
referenced study:

-   Hybrid BERT-based models outperform the classical baselines in the
    reported comparisons.
-   A RoBERTa configuration with three BiGRU layers is reported at
    approximately **91.72%** on the smallest dataset.
-   A DistilBERT hybrid configuration identified as GLG (BiGRU → BiLSTM
    → BiGRU) is reported to improve accuracy by up to **1.84 percentage
    points** on the Apple dataset compared with DistilBERT without the
    additional recurrent layers.
-   Removing emojis negatively affects performance on some datasets.
-   GRU-based layers are described as more computationally efficient
    than LSTM layers in this experimental context, without a clear loss
    of accuracy.

**Interpretation caution:** These are results reported in the README's
summary of the 2023 paper. They are not presented here as independently
reproduced measurements from this GitHub repository.

## Conceptual workflow

The research approach can be summarized as:

``` text
Labeled social-media text
          |
          v
Text preprocessing
(normalization, hashtags, URLs, punctuation, numbers, emojis)
          |
          v
Transformer tokenization
          |
          v
Pretrained encoder
(BERT / RoBERTa / DistilBERT family)
          |
          v
Optional bidirectional recurrent layers
(BiGRU / BiLSTM)
          |
          v
Sentiment classification
     /      |      \
 Positive  Neutral  Negative
```

This diagram represents the methodology described in the README, not a
verified source-code execution graph.

## Technology and concepts

The README explicitly references the following technologies and
concepts:

  -----------------------------------------------------------------------
  Technology / concept                Role in the study
  ----------------------------------- -----------------------------------
  BERT                                Pretrained transformer model family

  RoBERTa                             Transformer model variant used in
                                      comparisons

  DistilBERT                          Lighter pretrained transformer
                                      model

  BiGRU                               Bidirectional recurrent layer used
                                      in hybrid architectures

  BiLSTM                              Bidirectional recurrent layer used
                                      in hybrid architectures

  AdamW                               Optimizer named in the reported
                                      configuration

  Hugging Face                        Model resource linked by the
                                      repository

  Tweet datasets                      Public labeled text datasets used
                                      in the study summary
  -----------------------------------------------------------------------

No additional programming language, framework, application server,
database, API, deployment platform, or repository directory structure is
asserted here because the available README content does not document
those details.

## Strengths and research considerations

### Strengths described by the study

-   Compares classical machine-learning methods with transformer and
    hybrid architectures.
-   Evaluates multiple pretrained transformer families.
-   Investigates the contribution of bidirectional recurrent layers.
-   Examines emoji handling as a meaningful preprocessing decision.
-   Includes both model-performance and computational-efficiency
    considerations.

### Considerations when reproducing the study

-   Confirm the exact datasets, versions, and label mappings.
-   Preserve the original train/validation/test separation.
-   Document preprocessing consistently, especially emoji handling.
-   Record the exact pretrained checkpoint and tokenizer.
-   Fix random seeds and report repeated-run variation where possible.
-   Evaluate per-class precision, recall, and F1 in addition to
    accuracy.
-   Check for data leakage between splits.
-   Distinguish results reproduced locally from figures quoted from the
    paper.

## Limitations of this documentation

This document is based on the repository's `README.md` research summary.
It does not claim to have inspected or validated additional notebooks,
source files, model weights, dependency manifests, or execution logs.
Consequently, it avoids inventing installation instructions, commands,
folder names, APIs, or implementation details.

## References

1.  Amira Samy Talaat et al. (2023). *Sentiment analysis classification
    system using hybrid BERT models*. **Journal of Big Data**, 10,
    Article 110.
    https://journalofbigdata.springeropen.com/articles/10.1186/s40537-023-00781-w
2.  Hugging Face model resource linked by the repository:
    https://huggingface.co/verneylmavt/bert-base-uncased_sentiment-analysis
3.  GitHub repository:
    https://github.com/michaelventura01/Chat-bot-Sentiment-BERT
