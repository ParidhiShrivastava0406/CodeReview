# CodeReview — AI-Powered Code Review Assistant

CodeReview is an AI-powered code review application that analyzes GitHub repositories and provides contextual code-review feedback using **Retrieval-Augmented Generation (RAG)**.

The application indexes source-code files from a repository, converts the code into vector embeddings, stores them in **Pinecone**, and retrieves the most relevant code context before generating AI-assisted responses.

## Features

*  **GitHub Repository Analysis** — Connect and analyze source code from GitHub repositories.
*  **RAG-Based Code Understanding** — Retrieves relevant repository context before generating AI responses.
*  **Vector Search with Pinecone** — Stores and retrieves code embeddings using semantic similarity.
*  **AI-Powered Code Review** — Uses retrieved code context to provide more relevant review feedback.
*  **Repository-Level Context** — Retrieval is filtered by repository so results remain relevant to the selected codebase.
*  **Authentication** — User authentication and protected application workflows.
*  **Dashboard** — Interface for managing repositories and reviewing AI-generated feedback.

## How RAG Works

The project uses a Retrieval-Augmented Generation pipeline to provide the AI model with relevant code from the repository.

```text
GitHub Repository
       ↓
Fetch Repository Files
       ↓
Extract Source Code
       ↓
Generate Embeddings
       ↓
Pinecone Vector Database
       ↓
User Code-Review Query
       ↓
Generate Query Embedding
       ↓
Semantic Vector Search
       ↓
Retrieve Relevant Code
       ↓
AI Model + Retrieved Context
       ↓
Code Review Response
```

### 1. Repository Indexing

When a repository is indexed, the application processes its files and creates text representations containing the file path and source code.

The code is then converted into vector embeddings using Google's `text-embedding-004` embedding model.

### 2. Vector Storage

The generated embeddings are stored in a Pinecone index along with metadata such as:

* Repository ID
* File path
* Source-code content

This allows the application to retrieve relevant code using semantic similarity rather than relying only on keyword matching.

### 3. Context Retrieval

When a user submits a code-review query, the query is converted into an embedding and searched against the repository's vectors.

The application retrieves the most relevant code chunks using Pinecone's vector search.

### 4. AI Review

The retrieved repository context is supplied to the AI workflow so that the generated review is grounded in the selected codebase.

## Tech Stack

### Frontend & Application

* Next.js
* React
* TypeScript
* Tailwind CSS
* shadcn/ui

### AI / RAG

* Google AI
* Google `text-embedding-004`
* Retrieval-Augmented Generation (RAG)
* AI SDK

### Vector Database

* Pinecone

### Database

* PostgreSQL
* Prisma ORM

### Backend / Services

* Next.js API routes
* Inngest
* GitHub API

### Authentication

* Better Auth

## Project Structure

```text
CodeReview/
├── app/                 # Next.js application routes and UI
├── components/          # Reusable UI components
├── hooks/               # React hooks
├── inngest/             # Background/event-driven workflows
├── lib/                 # Database, authentication and Pinecone utilities
├── module/
│   ├── ai/              # AI and RAG functionality
│   ├── github/          # GitHub repository integration
│   ├── review/          # Code-review functionality
│   └── auth/            # Authentication modules
├── prisma/              # Prisma database configuration/schema
└── public/               # Static assets
```

## RAG Implementation

The core RAG workflow is implemented through three main steps:

### Generate Embeddings

Source code and user queries are converted into vector representations using Google's embedding model.

### Index Code

Repository files are converted into embeddings and stored in Pinecone with repository and file metadata.

### Retrieve Context

For a user query, the application generates a query embedding and performs a similarity search in Pinecone. The retrieved code context is then used by the AI workflow to generate a contextual response.

## Getting Started

### Prerequisites

Make sure you have:

* Node.js
* PostgreSQL
* A Google AI API key
* A Pinecone account and API key
* GitHub API credentials
* Required authentication/payment service credentials used by the application

### Installation

Clone the repository:

```bash
git clone https://github.com/ParidhiShrivastava0406/CodeReview.git
cd CodeReview
```

Install dependencies:

```bash
npm install
```

### Environment Variables

Create a `.env` file and configure the required credentials used by the application.

Example:

```env
DATABASE_URL=

GOOGLE_GENERATIVE_AI_API_KEY=

PINECONE_DB_API_KEY=

GITHUB_TOKEN=

```

Additional environment variables may be required depending on the authentication and application configuration.

### Run the Development Server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

## What I Learned

This project helped me understand and implement:

* Retrieval-Augmented Generation (RAG)
* Text embeddings
* Vector databases
* Semantic similarity search
* Repository/code indexing
* Context retrieval
* LLM-powered application workflows
* GitHub API integration
* PostgreSQL and Prisma
* Next.js application architecture

## Future Improvements

* Improve code chunking instead of indexing large file segments directly.
* Add language-aware parsing for different programming languages.
* Improve retrieval using hybrid keyword + vector search.
* Add automated code-quality and security checks.
* Evaluate retrieval quality using a dedicated benchmark dataset.
* Add support for pull-request based code reviews.

## Project

GitHub:
https://github.com/ParidhiShrivastava0406/CodeReview
