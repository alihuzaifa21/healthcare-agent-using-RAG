# Healthcare Guide RAG Agent (n8n + Pinecone + Gemini)

A RAG (retrieval-augmented generation) agent built in n8n. It answers a user's healthcare questions using a healthcare guideline document that I loaded into a vector database.

Portfolio: https://alihuzaifa21.github.io

## Problem it solves

People often cannot find clear, reliable health guidance quickly, and a general chatbot may answer from memory instead of from a trusted source. This agent answers from a specific guideline document that I provide, so its answers stay grounded in that document.

## How it works

The workflow has two pipelines.

**1. Ingestion pipeline (adds data to the vector store)**
1. A form submission uploads a document (PDF).
2. The Extract From File node pulls the text out of the PDF.
3. An Edit Fields node prepares the data.
4. The Default Data Loader splits the text, and Google Gemini embeddings turn it into vectors.
5. The vectors are saved in a Pinecone vector store.

**2. Retrieval pipeline (answers the user)**
1. The user sends a message through the n8n chat trigger.
2. The AI Agent (Google Gemini chat model) searches the Pinecone database through a tool named `Healthcare_guide_db`, using Gemini embeddings.
3. The agent replies using the retrieved guideline content.

## Tech stack

- n8n (workflow automation)
- Pinecone (vector database)
- Google Gemini (embeddings and chat model)
- n8n AI Agent node with a vector store tool

## How to run it

1. Install or open n8n.
2. Import the workflow file: [your-file-name].json (Workflows, then Import from File).
3. Add your own credentials: a Pinecone API key and a Google Gemini API key.
4. Create a Pinecone index. Dimension: [match your Gemini embedding model's dimension].
5. Run the ingestion pipeline: open the form and upload your healthcare guideline PDF.
6. Open the chat and ask a question about the document.


## Important note

This project is for learning and demonstration only. It does not give medical advice, diagnosis, or treatment, and it is not a substitute for a doctor. Only use public documents that you have permission to share. No real patient data is used.

## Next improvements

- Add conversation memory to the AI Agent
- Add strict rules to the system prompt: answer only from the document, say "I do not have this information" when it is not covered, never suggest medicine doses, and direct emergencies (chest pain, difficulty breathing) to emergency services
- Show the source section of the document with each answer
- Test with more documents and more question types

## Author

Ali Huzaifa
GitHub: https://github.com/alihuzaifa21
