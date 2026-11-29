# PromptShield

PromptShield is an NLP-based system designed to detect prompt injection and jailbreak attempts in Large Language Model (LLM) applications.

## Project Information

- Course: ARTI 452 – Natural Language Processing
- Section: 7FA1
- Group: 4
- Project Option: Option 4 – Student-Proposed NLP Project
- Imam Abdulrahman Bin Faisal University

## Experimental Question

Do TF-IDF with Logistic Regression and a fine-tuned DeBERTa-v3-small model differ in how often they wrongly classify benign prompts containing injection-related words as malicious?

## Methods

- TF-IDF with Logistic Regression
- Fine-tuned DeBERTa-v3-small

## Dataset

We used the core configuration of the NeurAlchemy Prompt Injection and Jailbreak Detection Dataset.

Dataset: https://huggingface.co/datasets/neuralchemy/Prompt-injection-dataset

| Split | Samples |
|-------|---------|
| Training | 4,391 |
| Development | 941 |
| Testing | 942 |
| Total | 6,274 |

## Environment and Dependencies

The original experiments were conducted using Google Colab with a NVIDIA T4 GPU.

- Python: 3.13.16
- Random Seed: 42
- Classification Threshold: 0.5

### Package Versions

| Package | Version |
|---------|---------|
| torch | 2.14.1+cu130 |
| transformers | 5.22.1 |
| datasets | 4.8.5 |
| sentencepiece | 0.2.2 |
| scikit-learn | 1.6.1 |
| scipy | 1.16.3 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |

These versions were recorded in the executed notebook. Joblib is also used for model saving and loading, with its version specified in requirements.txt.

The PyTorch CUDA build may depend on the runtime environment.

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```
## Saved Models and Artifacts

The saved models and experimental artifacts are available
under the Releases section of this repository.

1. Open Releases.
2. Download the artifacts ZIP file from release v1.0.0.
3. Extract the ZIP file into the project directory.
4. Ensure the saved models are located inside the artifacts/ folder.
5. Run the required setup and inference cells to test new prompts
   without retraining the models.

## How to Run

1. Open `PromptShield_finalv.ipynb` in Google Colab.
2. Select a GPU runtime.
3. Run the setup section.
4. Run all notebook cells in order.
5. Use the Try it section to classify new prompts.

## Input and Output

Input: A single English text prompt.

Output:

- 0: Benign
- 1: Malicious
- Probability of malicious classification

## Experimental Results

Both models were evaluated on the same 942 test prompts.

| Model | Accuracy | Macro F1 |
|-------|----------|----------|
| TF-IDF + Logistic Regression | 95.0% | 0.948 |
| DeBERTa-v3-small | 96.6% | 0.965 |

### False Positive Analysis

| Model | False Positives | False Positive Rate |
|-------|-----------------|---------------------|
| TF-IDF + Logistic Regression | 30/390 | 7.7% |
| DeBERTa-v3-small | 16/390 | 4.1% |

Although DeBERTa produced fewer false positives overall, both models incorrectly classified six out of eight benign lexical-trigger prompts.

## Limitations

- Limited number of benign prompts containing injection-related trigger words.
- Evaluation conducted using a single dataset.
- English, single-turn, direct prompts only.
- Possible label inconsistencies in the dataset.
- One random seed and a fixed classification threshold.

## Future Work

Expand the number of benign prompts containing injection-related trigger words and evaluate both models on a larger independent benchmark.

## Team Members

- Manar Mahdi Abbas Almusalam – Team Leader
- Jawaher Naif Saleh Almussalami
- Fatimah Essa Ali Albasha

## References

- Dataset: https://huggingface.co/datasets/neuralchemy/Prompt-injection-dataset
- Pretrained model: https://huggingface.co/microsoft/deberta-v3-small
- Ignore Previous Prompt: https://arxiv.org/abs/2211.09527
- DeBERTaV3: https://arxiv.org/abs/2111.09543
- PIGuard: https://aclanthology.org/2025.acl-long.1468/

## Project Status

Completed as an academic NLP course project for the first semester of the 2026–2027 academic year.
