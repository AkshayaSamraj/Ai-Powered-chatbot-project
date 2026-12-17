# Akshaya Jewels – AI-Powered Jewellery Chatbot

An AI-powered jewellery shopping assistant that helps customers identify products in the Akshaya Jewels catalogue and get product details such as prices, features, and warranty information.

## Technologies and Libraries Used

| Technology / Library | Purpose |
|---|---|
| **Python** | Main programming language used to implement the chatbot logic. |
| **OpenAI Python SDK** (`openai`) | Connects the application to OpenAI models through the Responses API. |
| **OpenAI Responses API** | Generates natural-language answers and identifies products mentioned by customers. |
| **OpenAI Moderation API** | Checks customer messages using `omni-moderation-latest` before processing them. |
| **Gradio** (`gradio`) | Builds the interactive web-based chat interface with `gr.ChatInterface`. |
| **JSON** (`json`, Python standard library) | Parses the model's product-identification response and formats product information. |
| **getpass** (Python standard library) | Prompts for the OpenAI API key without displaying it in the notebook. |

### OpenAI model
- `gpt-4.1-mini` – used to identify catalogue products and generate customer-facing responses.
- `omni-moderation-latest` – used for input moderation.

## Installation

Run this in a notebook cell:

```bash
pip install --upgrade openai gradio
```

## Setup

1. Clone or download this repository.
2. Install the required libraries.
3. Run `akshaya_jewels_ai_chatbot.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
4. Enter your own OpenAI API key when prompted by the notebook.

**Security:** Never commit API keys, passwords, or other secrets. If a key has ever been exposed in a notebook or HTML export, revoke it and create a replacement.

## Project Features

- Jewellery product catalogue stored in a Python dictionary.
- AI-based identification of products mentioned in customer messages.
- Product information retrieval from the catalogue.
- Input moderation before generating a response.
- Natural-language answers with product prices, features, and warranty details.
- Gradio chat interface for interacting with the assistant.

## Notebook

Open [akshaya_jewels_ai_chatbot.ipynb](akshaya_jewels_ai_chatbot.ipynb) to view and run the project.

## Additional GenAI Projects

### 1. Simple Ecommerce Assistant
A multi-agent customer-support assistant that retrieves sample company policies with ChromaDB and drafts refund-case responses.
- [Project README](Simple-Ecommerce-Assistant/README.md)
- [Jupyter Notebook](Simple-Ecommerce-Assistant/simple_ecommerce_assistant.ipynb)

### 2. Simple Ecommerce Assistant with RAG
A retrieval-augmented support workflow using Sentence Transformers, ChromaDB, OpenAI GPT-4.1, and AutoGen agents.
- [Project README](Simple-Ecommerce-with-RAG/README.md)
- [Jupyter Notebook](Simple-Ecommerce-with-RAG/simple_ecommerce_with_rag.ipynb)

Both projects use sample policy data and demonstrate recommendations only; they do not process real refunds.