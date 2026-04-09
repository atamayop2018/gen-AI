# Project 5 — Generative AI Applications

Implementation of **Generative Models and Responsible Innovation** for the Udacity Nanodegree project.

## Overview
This project builds a **small character-level Transformer** in PyTorch to generate short literary text inspired by a public-domain excerpt from *Alice's Adventures in Wonderland*. The work focuses on:

- implementing a generative model correctly,
- training and evaluating the model in a Jupyter Notebook,
- examining generated outputs and failure cases,
- reflecting on ethical issues such as bias, misuse, and creative ownership.

## Project Deliverables
The repository includes the required submission files:

- `generative_model.ipynb` — main notebook with data loading, preprocessing, model training, generation, and evaluation
- `generative_ai.ipynb` — duplicate notebook under the alternate assignment filename
- `Generative_AI_Analysis_Report.md` — written analysis and ethics report with citations and references
- `requirements.txt` — environment dependencies generated from `pip freeze`
- `data/alice_excerpt.txt` — local dataset used for training

## Model and Dataset
- **Task:** character-level text generation
- **Model:** decoder-only Transformer
- **Framework:** PyTorch
- **Dataset:** public-domain excerpt from *Alice's Adventures in Wonderland*

The notebook uses a compact Transformer architecture so it can train quickly on a local machine while still producing visible generative behavior for evaluation.

## Environment Setup
It is recommended to use a virtual environment with **Python 3.12**.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## How to Run
### Option 1: VS Code
1. Open the project folder in VS Code.
2. Open `generative_model.ipynb`.
3. Select the `.venv` kernel.
4. Run the notebook from top to bottom.

### Option 2: Jupyter
```bash
source .venv/bin/activate
jupyter notebook
```
Then open `generative_model.ipynb` and run all cells.

## Notebook Contents
The notebook includes:
1. dataset loading and inspection,
2. character-level tokenization,
3. Transformer model definition,
4. training and validation loss tracking,
5. generated text samples from multiple prompts,
6. qualitative evaluation of strengths and limitations,
7. a short final summary.

## Verified Results
The notebook was executed successfully in the project environment and produced:

- working imports for `numpy`, `pandas`, `matplotlib`, `seaborn`, and `torch`
- loss improvement during training from approximately **4.198 → 2.112** on the training set
- validation loss around **4.235 → 2.521**
- multiple generated text samples and evaluation plots

## Responsible AI Focus
This project explicitly discusses:
- the effect of narrow training data on outputs,
- misleading fluency and misuse risk,
- creative ownership concerns related to stylistic imitation,
- limitations and future improvements.

## Notes
- The model is intentionally small and designed for educational use.
- Generated outputs are not intended for factual or high-stakes applications.
- The detailed written discussion and citations are included in `Generative_AI_Analysis_Report.md`.
