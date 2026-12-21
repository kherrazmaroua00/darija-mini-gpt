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

## Model
| Setting | Value |
|---|---|
| Context | 64 characters |
| Numbers per character (embedding) | 128 |
| Transformer blocks | 4 |
| Attention heads per block | 4 |
| Parameters | 848,573 |
| Training | 5,000 steps, AdamW, learning rate 0.001, T4 GPU |

## Results so far
| Model | Validation loss |
|---|---|
| Untrained model | about 5.4 |
| Bigram (sees only the last character) | 2.77 |
| **GPT (sees the last 64 characters)** | **1.96** |

**Bigram output:** looks like Arabic, but the words are not real, because it sees only one character.

**GPT output** (start: `ربي`):
> ان ندبحم بناء الله ربي يحفظكم وين شهب القانون ويققدوك في المرض لنا عقولهم زوافية وبارك الله فرجو اللهم فيكم و العالمين 💪

The GPT writes real Darija phrases like `ربي يحفظكم` and `بارك الله فيكم`. Some words are still not real, and the sentences have no clear meaning yet.

## Progress
- [x] Load and clean the data
- [x] Character tokenizer
- [x] Training batches
- [x] Train the bigram baseline (validation loss 2.77)
- [x] Attention, many heads and feed-forward
- [x] Transformer block and full GPT
- [x] Train the GPT and compare with the baseline (validation loss 1.96)
- [ ] Experiments (longer training, model size, only Arabic letters vs all comments)
- [ ] Demo

## Tools
Python, PyTorch, pandas, Google Colab
