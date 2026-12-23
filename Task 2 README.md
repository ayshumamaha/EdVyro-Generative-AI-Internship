# Document Q&A Chatbot with Retrieval-Augmented Generation (RAG)

## Project Overview

This project involves developing a document-based question-answering chatbot using Retrieval-Augmented Generation.

The chatbot uses a fictional Riverbend Institute of Technology student handbook as its knowledge source. It retrieves relevant handbook sections and uses them as context to generate answers.

The system is designed to provide source references and refuse questions when the required information is not available in the document.

## Objectives

- Process the student handbook.
- Divide the document into text chunks.
- Generate embeddings for document chunks.
- Store embeddings in FAISS or a similar vector database.
- Retrieve relevant sections based on user questions.
- Generate answers grounded in retrieved content.
- Include source-section references.
- Refuse unsupported questions.
- Evaluate the chatbot using 10 questions.
- Analyse three uncovered cases.
- Identify retrieval and generation failures.
- Improve the largest identified failure area.

## Tools and Technologies

- Python
- Language model
- Embedding model
- FAISS or another vector database
- Document-processing libraries
- Retrieval-Augmented Generation pipeline

## Knowledge Source

The fictional student handbook contains information about:

- Academic regulations.
- Attendance requirements.
- Examination procedures.
- Course information.
- Student facilities.
- Institutional policies.
- Administrative procedures.

## RAG Workflow

1. Load the student handbook.
2. Extract and clean document text.
3. Divide the text into chunks.
4. Preserve relevant section metadata.
5. Generate embeddings for each chunk.
6. Store embeddings in a vector index.
7. Accept a user question.
8. Generate an embedding for the question.
9. Retrieve the most relevant handbook sections.
10. Pass retrieved content to the language model.
11. Generate a context-grounded answer.
12. Display the answer with source references.
13. Refuse questions that cannot be answered using the retrieved content.

## Evaluation

The chatbot is tested using 10 questions with expected answers prepared before testing.

The evaluation criteria are:

- Correctness.
- Relevance.
- Grounding.

Three uncovered cases are examined to identify whether failures originate from retrieval or generation.

## Improvement

The largest identified failure area is addressed through appropriate changes to chunking, metadata, retrieval settings or generation instructions.

The affected questions are tested again, and the changes are documented.

## Expected Outcome

A working document Q&A chatbot, indexed handbook content, source-grounded answers, evaluation results and documented improvements.

## Author
M. Ayshwarya
