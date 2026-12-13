# CEFR Text Classification

NLP project that predicts the difficulty level of an English text on the CEFR scale (A2, B1, B2, C1, C2).

## Goal
Take a sample of English text and classify its reading level, to help
language learners find texts that match their level.

## Datasets
| Dataset | Levels | Use |
|---|---|---|
| Cambridge Readability Dataset (Xia, Kochmar & Briscoe, 2016) | A2, B1, B2, C1, C2 | Final model |
| OneStopEnglish Corpus (Vajjala & Lučić, 2018) | Elementary, Intermediate, Advanced | Extra training data (experiments) |

Sources:
- Cambridge: https://ilexir.co.uk/datasets/index.html
- OneStopEnglish: https://github.com/nishkalavallabhi/OneStopEnglishCorpus
- CEFR word lists: https://github.com/openlanguageprofiles/olp-en-cefrj

## Preprocessing
- **Data cleaning (Cambridge):** removed titles, headings and list items; removed
  duplicate files; fixed spacing; organized documents with their CEFR labels.
- **OneStopEnglish preparation:** read the text files, split documents into
  sentences and segments, computed basic text statistics, standardized apostrophes.
- **NLP functions:** noise and punctuation removal, lowercase conversion,
  stopword removal, lemmatization and stemming (NLTK).

## Feature extraction
- **Text vectorization:** Bag of Words and TF-IDF (used in the first experiments)
- **Linguistic features (final model):**
  - number of words at each CEFR level (vocabulary complexity)
  - parts-of-speech counts: nouns, verbs, adjectives... (grammar complexity)
  - total number of words
  - average word length

## Models and results
| Experiment | Train acc. | Validation acc. |
|---|---|---|
| Naive Bayes + Bag of Words (Cambridge, sentence level) | ~80% | ~50% |
| Logistic Regression (OvR) + TF-IDF (OneStop) | ~75% | ~44% |
| LSTM neural network (OneStop, 3 classes) | 85.8% | 25.1% |
| **Multinomial Naive Bayes + linguistic features (final)** | **72.0%** | **69.7%** |

The first models and the LSTM overfitted the training data. The final model was
chosen for its balance between bias and variance. Most errors happen between
adjacent levels, mainly among B2, C1 and C2.

## Limitations and future work
- Small dataset (a few hundred documents for the final model)
- Possible improvements: ratio-based features, ensemble models, word
  embeddings (Word2Vec) and Transformers
