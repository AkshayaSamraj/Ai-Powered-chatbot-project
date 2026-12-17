# Simple Ecommerce Assistant with RAG

## Overview
A sample ecommerce customer-support workflow. A customer reports a damaged laptop and requests a refund; ChromaDB retrieves relevant policy text, then two AutoGen agents analyze the case and draft a response.

## Technologies
- Python
- OpenAI GPT-4.1
- AutoGen AgentChat
- ChromaDB
- Sentence Transformers (`all-MiniLM-L6-v2`)
- Retrieval-Augmented Generation (RAG)

## Workflow
1. Load sample company policies.
2. Generate embeddings and store policy documents in ChromaDB.
3. Retrieve the three most relevant passages for the complaint.
4. The Policy Research Agent analyzes the retrieved rules.
5. The Support Decision Agent recommends an outcome and drafts a customer reply.

## Run locally
1. Install Python 3.10 or newer.
2. Run `pip install -r requirements.txt` from this folder.
3. Start Jupyter with `jupyter notebook`.
4. Open [simple_ecommerce_with_rag.ipynb](simple_ecommerce_with_rag.ipynb) and run cells from top to bottom.
5. Enter your own OpenAI API key when prompted.

## Limitations
- This is a learning/demo project using sample policies and a sample complaint.
- It does not connect to real orders, customer records, payments, or a production ecommerce platform.
- It recommends and drafts; it does not approve or process refunds.
- OpenAI API usage may incur charges.
- Never commit API keys, passwords, `.env` files, or service-account credentials.
