# Mini GPT for Algerian Darija

A small GPT built from scratch in PyTorch that writes Algerian Darija text, one character at a time. This project is in progress.

## Goal
Learn how a GPT works inside by building every part myself: tokenizer, attention, Transformer blocks and training loop. No ready-made model is used.

## Data
45,000 YouTube comments in Algerian dialect, by Benmounah and Boulesnane (Mendeley Data, CC BY 4.0).
Download: https://doi.org/10.17632/zzwg3nnhsz.2

The data mixes Arabic letters (about 85% of comments), Arabizi, French and emojis, like real Darija on social media. Only the `text` column is used.

## Data preparation
| Step | Result |
|---|---|
| Join all comments into one text | 3,305,370 characters |
| Remove characters that appear 100 times or fewer | 934 → 189 characters, only 0.25% of the text removed |
| Character tokenizer (encode / decode) | Each character gets a number from 0 to 188 |
| Train / validation split | 90% / 10% |
| Batches | 32 pieces of 64 characters |

## Models
| Setting | Small GPT | Bigger GPT |
|---|---|---|
| Context | 64 characters | 64 characters |
| Numbers per character (embedding) | 128 | 192 |
| Transformer blocks | 4 | 6 |
| Attention heads per block | 4 | 6 |
| Dropout | 0 | 0.2 |
| Parameters | 848,573 | 2,751,165 |

Training: AdamW, learning rate 0.001, T4 GPU.

## Results so far
| Model | Validation loss |
|---|---|
| Untrained model | about 5.4 |
| Bigram (sees only the last character) | 2.77 |
| Small GPT, 5,000 steps | 1.96 |
| Small GPT, 15,000 steps | 1.87 |
| **Bigger GPT with dropout, 15,000 steps** | **1.836** |

**Bigram output:** looks like Arabic, but the words are not real, because it sees only one character.

**Small GPT output** (5,000 steps, start: `ربي`):
> ان ندبحم بناء الله ربي يحفظكم وين شهب القانون ويققدوك في المرض لنا عقولهم زوافية وبارك الله فرجو اللهم فيكم و العالمين 💪

**Bigger GPT output** (15,000 steps, start: `ربي`):
> ربي يفرج علينا ونحبك ياااارب
> عرفتها او قلتلي نشوف نهاية تاع ديڨاج

The GPT writes real Darija phrases like `ربي يحفظكم`, `بارك الله فيكم` and `ربي يفرج علينا`. Some words are still not real, and most sentences have no clear meaning yet.

## Experiments

### Experiment 1: train longer
**Question:** the loss was still going down at step 5,000. Does more training help?

| Steps | Train loss | Validation loss | Gap |
|---|---|---|---|
| 5,000 | 1.92 | 1.95 | 0.03 |
| 15,000 | 1.80 | 1.87 | 0.08 |

**What I learned:**
- Training 3 times longer improved the validation loss by only 0.08. The first 5,000 steps gave almost all the improvement.
- The gap between train and validation grew, so the model starts to memorize the train text.
- To improve more, the model must change, not only train longer.

### Experiment 2: bigger model with dropout
**Question:** does a bigger model write better Darija? A bigger model memorizes more easily, so dropout (20%) is added.

| | Small GPT | Bigger GPT + dropout |
|---|---|---|
| Parameters | 848,573 | 2,751,165 |
| Validation loss (15,000 steps) | 1.874 | **1.836** |
| Gap (train vs validation) | 0.076 | **0.053** |

**What I learned:**
- The bigger model is a little better (−0.04 validation loss).
- Dropout reduced memorizing, even with 3 times more parameters.
- 3 times more parameters gave only a small gain, so the model size is not the main limit. The amount of data is probably the next one.

## Progress
- [x] Load and clean the data
- [x] Character tokenizer
- [x] Training batches
- [x] Train the bigram baseline (validation loss 2.77)
- [x] Attention, many heads and feed-forward
- [x] Transformer block and full GPT
- [x] Train the GPT and compare with the baseline (validation loss 1.96)
- [x] Experiment 1: longer training (validation loss 1.87)
- [x] Experiment 2: bigger model with dropout (validation loss 1.836)
- [ ] Experiment 3: only Arabic letters vs all comments
- [ ] Experiment 4: more Darija data
- [ ] Demo

## Tools
Python, PyTorch, pandas, Matplotlib, Google Colab
