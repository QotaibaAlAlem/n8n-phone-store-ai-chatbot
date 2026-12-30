# Phone Store RAG Chatbot

A RAG chatbot built with n8n and Google Gemini. It answers customer questions about phones, prices, specs and store policies using the store's own data.

> Practice project: the store is fictional and the prices are sample data. Specs are not verified.

## How it works
1. Upload `phone_store.txt` through an n8n form.
2. The text is split into chunks and embedded with Gemini embeddings.
3. The chunks are stored in an in-memory vector store.
4. An AI agent searches the store and answers from what it retrieves.

## Run it
1. Get an API key from Google AI Studio.
2. In n8n, import `phone_store_n8n.json`.
3. Add your key as a credential in the `Embeddings` and `Gemini` nodes.
4. Execute `Upload File` and upload `phone_store.txt`.
5. Open the chat and ask a question.

If a model is unavailable, pick another one in the node's model list.

## Limitations
- The vector store is in memory, so upload the file again after a restart.
- It retrieves up to 50 chunks (almost the whole file), which only suits a small dataset.
- The model can still make mistakes.
