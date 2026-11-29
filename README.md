# PromptShield

PromptShield is an NLP-based system designed to detect prompt
injection and jailbreak attempts in LLM applications.

## Project Information

- Course: ARTI 452 - Natural Language Processing
- Section: 7FA1
- Group: 4
- Project Option: Student-Proposed NLP Project

## Methods

- TF-IDF with Logistic Regression
- Fine-tuned DeBERTa-v3-small

## Dataset

NeurAlchemy Prompt Injection and Jailbreak Detection Dataset
(core configuration).

https://huggingface.co/datasets/neuralchemy/Prompt-injection-dataset

## Results

| Model | Accuracy | Macro F1 |
|-------|----------|----------|
| TF-IDF + Logistic Regression | 95.0% | 0.948 |
| DeBERTa-v3-small | 96.6% | 0.965 |

## How to Run

1. Open PromptShield_finalv.ipynb in Google Colab.
2. Select a GPU runtime.
3. Run the setup section.
4. Run all notebook cells in order.
5. Use the Try it section to classify new prompts.

For a local environment, install the required packages:

    pip install -r requirements.txt

The recorded experiment used Python 3.13.16 and a Colab T4 GPU.

## Output

- 0: Benign prompt
- 1: Malicious prompt
- Probability of malicious classification

## Limitations

The system focuses on English, single-turn, direct prompts.
The evaluation includes a limited number of benign prompts
containing injection-related trigger words.

## Team

- Manar Mahdi Abbas Almusalam
- Jawaher Naif Saleh Almussalami
- Fatimah Essa Ali Albasha
