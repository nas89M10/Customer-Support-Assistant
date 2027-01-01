#  Customer Support Assistant (Intelligent Semantic Search and LLM Assistant) 

## Contents
- `project.ipynb`: preprocessing, EDA, Word2Vec, Top2Vec search, Unsloth fine-tuning, evaluation
- `app.py`, `nlp_utils.py`: Gradio application
- `word2vec.model*`, `top2vec.model`, `lora_adapter/`: trained weights
- `instruction_dataset.jsonl`, `evaluation_*.csv`: training data and results

## Setup (GPU required)
1. Open `project.ipynb` in Google Colab, select a T4 GPU, then Run all.
2. To run only the app: `pip install -r requirements.txt` then `python app.py`.

## Data
Bitext Customer Support LLM Chatbot Training Dataset (Hugging Face). Check its licence on the dataset page.
Model: Qwen2.5-1.5B-Instruct with QLoRA.
