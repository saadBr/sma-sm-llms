# Sentiment Analysis Prompting Evaluation

This project evaluates **prompt engineering strategies for sentiment classification** on the **IMDb movie reviews** dataset using large language models.

The notebook compares three prompting approaches:
- **Zero-shot prompting**
- **Few-shot prompting**
- **Chain-of-thought inspired few-shot prompting**

It uses **micro F1-score** to measure classification performance and supports both:
- **OpenAI models** via `langchain-openai` (tested with `gpt-4o`)
- **Local Ollama models** via `langchain-ollama` (tested with `gemma3:latest`)

---

## Project Goal

The objective is to study how different prompting strategies affect sentiment classification performance on movie reviews.

Instead of training a traditional classifier, this notebook uses an LLM as the classifier and evaluates how well prompt design alone can solve the task.

---

## What the Notebook Does

The notebook follows this workflow:

1. Loads the **IMDb** dataset from Hugging Face.
2. Converts numeric labels into sentiment labels:
   - `1 -> positive`
   - `0 -> negative`
3. Splits the training data into:
   - an **examples set** for building few-shot prompts
   - a **gold evaluation set** for scoring predictions
4. Builds three types of prompts:
   - zero-shot
   - few-shot
   - chain-of-thought style few-shot
5. Sends each review to the selected model.
6. Extracts the predicted label (`positive` or `negative`).
7. Computes **micro F1-score**.
8. Repeats the evaluation several times to estimate stability.

---

## Prompting Strategies Implemented

### 1) Zero-shot prompting
The model receives only the instruction and the review text.

### 2) Few-shot prompting
The model receives labeled positive and negative review examples before predicting the new review.

### 3) CoT-style few-shot prompting
The prompt adds a reasoning-oriented instruction encouraging the model to think more carefully before returning only the final label.

> Note: the prompt still instructs the model to output only `positive` or `negative`.

---

## Tech Stack

- **Python**
- **Jupyter Notebook**
- **Hugging Face Datasets**
- **Pandas / NumPy**
- **scikit-learn**
- **LangChain**
- **OpenAI API**
- **Ollama**
- **tqdm**

---

## Main File

- `sa.ipynb` — main notebook containing the full experiment pipeline

---

## Installation

Create and activate a virtual environment, then install the required packages.

### Using `uv`

```bash
uv venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
uv add datasets numpy pandas scikit-learn tqdm langchain-openai langchain-ollama
```

Or with pip:

```bash
pip install datasets numpy pandas scikit-learn tqdm langchain-openai langchain-ollama
```

---

## Environment Variables

For OpenAI:

```bash
OPENAI_API_KEY=your_api_key_here
```

On Windows PowerShell:

```powershell
$env:OPENAI_API_KEY="your_api_key_here"
```

If you already configured the key globally in your system environment variables, you do **not** need a separate `.env` file.

---

## How to Run

Open the notebook and run the cells in order:

```bash
jupyter notebook
```

or

```bash
jupyter lab
```

Then open `sa.ipynb`.

---

## Evaluation Metric

The notebook uses:

- **Micro F1-score**

This metric is appropriate here because the task is binary sentiment classification and the notebook evaluates the overall prediction quality across sampled examples.

---

## Example Result

A strong result observed in the notebook was approximately:

- **Mean micro-F1:** `0.9462`
- **Standard deviation:** `0.0014`

This indicates:
- high classification performance
- low variance across repeated runs
- stable few-shot prompt behavior

---

## About the 429 Error

During OpenAI-based runs, you may see errors like:

```text
Error code: 429 - rate_limit_exceeded
```

This is **not caused by the sentiment analysis logic itself**.

It happens because the OpenAI API enforces **rate limits**, especially **tokens per minute (TPM)**. In this notebook, the few-shot and repeated evaluation loops can send many tokens quickly, especially when:

- using `gpt-4o`
- sending multiple long movie reviews
- including several few-shot examples in the prompt
- running repeated evaluations in a loop

### Important clarification
The `429` error means:
- the API request volume temporarily exceeded the allowed limit for the account or organization
- **the project code is conceptually correct**
- the issue is related to **API throughput limits**, not to the sentiment classification pipeline itself


---

## Conclusion

This project successfully shows that prompt engineering alone can achieve strong sentiment classification performance on IMDb reviews.

---

## Author

**Saad EL MABROUK**

Prepared for an LLM prompting and sentiment analysis experiment using IMDb reviews, OpenAI, and Ollama.