# NLU A5: Optimization Human Preference & LLM-as-a-Judge

## Overview
This project aligns a pre-trained language model using **Direct Preference Optimization (DPO)** on a truthfulness preference dataset.  
The aligned model is then evaluated using **AlpacaEval** with an **LLM-as-a-Judge pipeline**.

The goal is to determine whether DPO improves model responses compared to the original base model.

---

## Repository Contents

- `NLU_A5_Submission_VSCode.ipynb` — full implementation notebook
- `README.md` — project explanation and reproduction notes

---

## Task 1 — Dataset Preparation

Dataset used:

`jondurbin/truthy-dpo-v0.1`

Each dataset example contains:

- **prompt** — user instruction
- **chosen** — preferred truthful answer
- **rejected** — less truthful answer

The model is trained to prefer the **chosen** answer over the **rejected** one.

---

## Task 2 — DPO Training

Base model:

`Qwen/Qwen2.5-0.5B-Instruct`

Training method:

- **Direct Preference Optimization (DPO)**
- **QLoRA 4-bit quantization**
- **LoRA parameter-efficient fine-tuning**

Multiple hyperparameter configurations were tested.

The experiments compared training and evaluation losses across runs.

The best-performing run was selected based on **final evaluation loss**.

---

## Task 3 — Hugging Face Model

The best DPO model was uploaded to Hugging Face Hub.

Hugging Face Model link:

https://huggingface.co/Ashupotato/nlu-a5-truthy-dpo-model

---

## Task 4 — AlpacaEval + LLM-as-a-Judge

Evaluation procedure:

1. Load AlpacaEval dataset from raw JSON
2. Filter the **helpful_base** subset
3. Randomly sample **15 prompts**
4. Generate responses using:
   - **Model A:** Base model
   - **Model B:** DPO fine-tuned model
5. Compare responses using **Gemini as the judge model**
6. The judge outputs one of:

- `Model A`
- `Model B`
- `Tie`

### Final metric:

Win Rate = (Model B wins + 0.5 × Ties) / Total evaluations


---

## Final Result

DPO model final tie-adjusted win rate:

**50.00%**

This evaluation uses a small sample of 15 prompts, so the result should be interpreted as a lightweight benchmark rather than a definitive measure of model performance.

---

## Notes

This project uses **parameter-efficient fine-tuning** to make DPO training feasible on limited GPU resources.