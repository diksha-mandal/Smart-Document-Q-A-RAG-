Smart Document Q&A (RAG)
Software Requirements Specification (SRS)
________________________________________
1. 📌 Introduction
1.1 Purpose
The purpose of this system is to allow users to:
•	Upload documents (PDFs) 
•	Ask questions in natural language 
•	Receive accurate answers strictly derived from uploaded documents using a Retrieval-Augmented Generation (RAG) pipeline 
________________________________________
1.2 Scope
The system:
•	Processes documents into embeddings 
•	Stores them in a vector database 
•	Retrieves relevant content using similarity search 
•	Uses LLM (GPT-4o) to generate grounded answers 
________________________________________
1.3 Definitions
•	RAG: Retrieval-Augmented Generation 
•	Embedding: Vector representation of text 
•	Chunk: Small segment of document text (~500 tokens) 
•	Top-K: Number of relevant chunks retrieved 
________________________________________
2. 🎯 Functional Requirements
2.1 Document Upload
•	User can upload PDF files 
•	System extracts and processes text 
________________________________________
2.2 Document Processing
•	Extract text from PDF 
•	Split into chunks 
•	Generate embeddings 
•	Store in vector DB 
________________________________________
2.3 Question Answering
•	User submits a question 
•	System retrieves relevant chunks 
•	LLM generates contextual answer 
________________________________________
2.4 Chat Interface
•	User can ask multiple questions per document 
•	Responses can be streamed 
________________________________________
2.5 Multi-Document Support
•	System supports multiple uploaded documents 
•	Queries can be scoped to a document 
________________________________________
3. ⚙️ Non-Functional Requirements
•	Performance: Query response < 2–3 seconds 
•	Scalability: Handle thousands of chunks 
•	Security: File validation, optional JWT auth 
•	Reliability: Retry on LLM/API failures
4. 🏗️ System Architecture (LLD)
Components:
•	Controller Layer (REST APIs) 
•	Service Layer (Business logic) 
•	RAG Layer 
•	Database Layer (PostgreSQL + pgvector) 
•	External APIs (OpenAI)

