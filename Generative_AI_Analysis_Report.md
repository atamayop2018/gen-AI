# Generative AI Analysis and Ethics Report

## Overview
This project implements a **small character-level Transformer** in PyTorch to generate short literary text passages inspired by a public-domain excerpt from *Alice's Adventures in Wonderland*. A Transformer-based decoder is appropriate for this task because masked self-attention lets the model predict each next token using the sequence that came before it, which is a standard approach for autoregressive text generation (Vaswani et al., 2017). I selected a compact architecture so the full workflow could run locally in a notebook while still demonstrating core generative modeling ideas such as tokenization, embedding, sampling, and qualitative evaluation.

## Dataset or Prompt Description
The dataset is stored locally in `data/alice_excerpt.txt`. It contains a short, public-domain excerpt from Lewis Carroll's *Alice's Adventures in Wonderland* obtained from Project Gutenberg (Carroll, 1865/2008). I treated the excerpt as a character-level corpus rather than a word-level dataset, which kept preprocessing simple and made it possible to train a model quickly on CPU.

Preprocessing steps included:
- loading the text into Python from the local file,
- building a character vocabulary from the observed symbols,
- encoding each character as an integer token,
- splitting the sequence into training and validation portions,
- sampling short contiguous blocks during training.

This dataset is appropriate for the project because it is real text, locally available, easy to document, and small enough for reproducible experimentation in a student environment.

## Model Design and Training Approach
The notebook defines a decoder-only Transformer with the following components:
- token embeddings,
- positional embeddings,
- masked self-attention,
- feed-forward layers,
- layer normalization,
- an output projection back to the vocabulary.

The model is trained with **AdamW** using next-character prediction as the objective. During training, the notebook records both training and validation loss so that behavior can be monitored over time. After training, the model generates several new text samples from short prompts such as `Alice`, `The`, and `Rabbit`.

This design choice fits the task because a Transformer can learn local syntax, punctuation, and recurring names even from a relatively small corpus. At the same time, the small dataset and limited model size make it likely that the generated outputs will show weaknesses such as repetition, drift, or invented words. Those limitations are useful for analysis because they make the model behavior visible rather than hidden.

## Output Evaluation and Interpretation
I evaluated the system using two complementary approaches:

1. **Training diagnostics** — the notebook plots training and validation loss across iterations to check whether the model is learning recognizable structure instead of producing purely random text.
2. **Qualitative inspection** — I reviewed several generated samples and compared them with the source text for style, punctuation, repetition, and readability.

The generated text generally preserves some surface-level features of the corpus, such as sentence openings, quotation marks, and names like Alice or Rabbit. However, the model also shows clear failure modes typical of very small language models: repeated fragments, abrupt topic changes, and strings that look word-like without being fully coherent. This matters because good-looking local patterns can create an illusion of deeper understanding even when the model is only imitating statistical structure (Bommasani et al., 2021).

A concrete failure case from this implementation is that the model sometimes loops on short phrases or produces grammatically broken sentences after a promising opening. That behavior reflects both the limited size of the training corpus and the limited capacity of the model.

## Ethical Considerations and Responsible Use
This project raises several ethical issues that are directly connected to the model and data:

### 1. Bias and narrow representation
Because the model is trained on a single literary source, its outputs reflect a very narrow slice of language, tone, and cultural framing. A larger generative system trained on unbalanced data could amplify social stereotypes or exclude underrepresented voices. Even this small example shows how training data shapes what a model can and cannot generate.

### 2. Misuse through misleading fluency
Some outputs may appear plausible at first glance even when they contain factual or logical errors. This is a small-scale example of a broader problem in generative AI: fluent text can be mistaken for reliable content. Responsible use therefore requires human review, especially when text might be interpreted as educational, historical, or factual.

### 3. Creative ownership and stylistic imitation
Although this notebook uses public-domain text, the experiment still illustrates a broader concern about creative ownership. Generative models can imitate the style of specific authors or artistic traditions, raising questions about consent, attribution, and fair use when the underlying material is not public domain (Bender et al., 2021).

To use systems like this responsibly, I would clearly label generated text as machine-produced, restrict use in contexts requiring factual accuracy, and document the training source so users understand the limits and provenance of the outputs.

## Limitations and Future Improvements
This implementation is intentionally small and has several important limitations:
- the training dataset is tiny and stylistically narrow,
- the model works at the character level, which limits long-range coherence,
- evaluation is mostly qualitative rather than benchmark-based,
- the outputs are not suitable for factual or high-stakes use.

Possible improvements include training on a broader and better-documented corpus, experimenting with word- or subword-level tokenization, tuning the architecture and training schedule, and adding more systematic evaluation criteria such as diversity or repetition metrics. A stronger future version should also include a more explicit data governance plan and clearer documentation of acceptable use cases.

## References
Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021). On the dangers of stochastic parrots: Can language models be too big? *Proceedings of the 2021 ACM Conference on Fairness, Accountability, and Transparency*, 610-623. https://doi.org/10.1145/3442188.3445922

Bommasani, R., Hudson, D. A., Adeli, E., Altman, R., Arora, S., von Arx, S., ... & Liang, P. (2021). On the opportunities and risks of foundation models. *arXiv preprint arXiv:2108.07258*. https://arxiv.org/abs/2108.07258

Carroll, L. (2008). *Alice's Adventures in Wonderland*. Project Gutenberg. (Original work published 1865). https://www.gutenberg.org/ebooks/11

Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). Attention is all you need. *Advances in Neural Information Processing Systems, 30*. https://papers.nips.cc/paper/7181-attention-is-all-you-need
