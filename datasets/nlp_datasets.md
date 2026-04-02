# NLP Datasets

---

## Text Classification

| Dataset | Task | Classes | Size | Link |
|---------|------|---------|------|------|
| ⭐ IMDb Reviews | Sentiment | 2 (pos/neg) | 50K | `datasets.load_dataset('imdb')` |
| SST-2 | Sentiment | 2 | 67K | HuggingFace `sst2` |
| AG News | Topic classification | 4 | 120K | HuggingFace `ag_news` |
| 20 Newsgroups | Topic classification | 20 | 18K | `sklearn.datasets.fetch_20newsgroups()` |
| Yelp Reviews | Sentiment | 2 or 5 | 650K | HuggingFace |
| Yahoo Answers | Topic QA | 10 | 1.4M | HuggingFace |
| Emotion | Emotion detection | 6 | 20K | HuggingFace `emotion` |
| SMS Spam Collection | Spam detection | 2 | 5.5K | UCI |

---

## Question Answering

| Dataset | Task | Size | Link |
|---------|------|------|------|
| ⭐ SQuAD 1.1 | Extractive QA | 100K | HuggingFace `squad` |
| SQuAD 2.0 | QA with unanswerable | 150K | HuggingFace `squad_v2` |
| Natural Questions | Open-domain QA | 300K | HuggingFace |
| TriviaQA | Reading comprehension | 95K | HuggingFace |

---

## Named Entity Recognition (NER)

| Dataset | Entities | Size | Link |
|---------|---------|------|------|
| ⭐ CoNLL-2003 | PER, ORG, LOC, MISC | 22K sentences | HuggingFace `conll2003` |
| OntoNotes 5.0 | 18 entity types | 75K | LDC (license required) |
| WNUT-17 | Emerging entities | 5.7K | HuggingFace |

---

## Machine Translation and Summarisation

| Dataset | Task | Size | Link |
|---------|------|------|------|
| ⭐ CNN/DailyMail | Abstractive summarisation | 300K | HuggingFace `cnn_dailymail` |
| XSum | Extreme summarisation | 227K | HuggingFace `xsum` |
| WMT (various) | Machine translation | GB-scale | HuggingFace WMT |
| OPUS | Parallel corpora (100+ languages) | Multi-billion | opus.nlpl.eu |

---

## Language Model Pre-training

| Dataset | Size | Link |
|---------|------|------|
| ⭐ Common Crawl | Petabytes | [commoncrawl.org](https://commoncrawl.org/) |
| The Pile | 825GB | [pile.eleuther.ai](https://pile.eleuther.ai/) |
| OpenWebText | 40GB | HuggingFace |
| Wikipedia | Latest dump | HuggingFace `wikipedia` |
| BookCorpus | 11K books | HuggingFace |
| RedPajama | 1.2T tokens | HuggingFace |
| Dolma | 3T tokens | HuggingFace |

---

## GLUE and SuperGLUE Benchmarks

| Benchmark | Tasks | Link |
|-----------|-------|------|
| ⭐ GLUE | SST-2, MNLI, QQP, MRPC, STS-B, CoLA, QNLI, RTE, WNLI | HuggingFace `glue` |
| SuperGLUE | BoolQ, CB, COPA, MultiRC, ReCoRD, RTE, WiC, WSC | HuggingFace `super_glue` |
