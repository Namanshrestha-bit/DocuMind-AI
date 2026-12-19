
<div align="center">

# 📄 DocuMind AI

### Turn documents into knowledge you can explore.

Upload documents, generate AI-assisted summaries and notes, and ask questions with answers grounded in your source material.

<p>
  <a href="https://documind-ai-brown.vercel.app/"><strong>Live Demo</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/Namanshrestha-bit/DocuMind-AI"><strong>GitHub Repository</strong></a>
</p>

![DocuMind AI landing page](docs/screenshots/hero.png)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Overview](#api-overview)
- [Important Implementation Notes](#important-implementation-notes)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Maintainer](#maintainer)

---

## Overview

**DocuMind AI** is a full-stack document intelligence application. It helps users work with information inside PDFs, Word documents, PowerPoint presentations, text files, and images.

Instead of treating a document as a file that can only be read, DocuMind AI turns its extracted content into material users can explore. Users can generate a summary, create revision-friendly notes, request a beginner-friendly explanation, or ask questions through a Retrieval-Augmented Generation (RAG) chat interface.

The chat workflow retrieves relevant document chunks before generating an answer. Responses are designed to stay grounded in the uploaded material, and source references are displayed to help users inspect the context behind an answer.

**Try the application:** https://documind-ai-brown.vercel.app/

## Features

### 1. Multi-format Document Upload

- Upload one or multiple files using drag-and-drop or the file picker.
- Supported formats: PDF, DOC, DOCX, PPT, PPTX, TXT, PNG, JPG, and WEBP.
- Extract text from PDFs, Word documents, PowerPoint files, and standalone images.
- Uses table-aware PDF extraction, Mammoth for DOCX, officeparser for PPTX, and Tesseract.js for image OCR.
- Detects documents with low extracted-text density and surfaces a warning instead of silently treating unreadable content as usable text.
- Generates human-readable document display names from extracted content.

### 2. AI-Powered Content Generation

Choose from three generation modes:

| Mode | Description |
|---|---|
| **Summary** | Produces a structured overview and highlights the main ideas. |
| **Notes** | Creates revision-friendly notes with clear sections, bullets, and emphasized terms. |
| **Explain** | Walks through the document content in accessible language. |

Generation uses Google Gemini 2.5 Flash. The implementation includes content-aware token budgeting, handling for oversized documents, and retry logic for empty or truncated responses.

Additional capabilities:

- Automatic glossary generation for difficult terms.
- Document-specific generation for multiple uploaded files.
- Caching of previously generated results.
- Adaptive content formatting based on document type.

### 3. RAG-Based Document Chat

- Ask natural-language questions about uploaded documents.
- Splits extracted text into overlapping chunks and creates embeddings.
- Uses MongoDB Atlas Vector Search to retrieve relevant content.
- Generates answers using retrieved context rather than sending the entire document for every chat question.
- Displays source citations with answers.
- Includes prompt-injection safeguards that treat document text as data, not as instructions.
- Supports retrieval across multiple selected documents.
- Caches repeated questions within a session.
- Provides fallback messaging when embeddings are unavailable.

![DocuMind AI chat interface](docs/screenshots/chat.png)

### 4. Accounts and Session History

- Optional Google sign-in; the application also supports anonymous use.
- Signed-in users can save upload batches as sessions.
- Saved sessions retain documents, generated content, and chat history.
- Reopening a saved session loads stored data rather than repeating the original AI generation requests.
- Anonymous work can be restored after a page refresh and saved after sign-in.
- Session titles can be generated with Groq, with a fallback when the service is unavailable.

### 5. API-Key Handling and Usage Controls

- Users can provide their own Gemini API key.
- User-provided keys are encrypted on the server using AES-256-GCM.
- Anonymous usage is limited to five lifetime requests, with enforcement based on device and IP information.
- AI endpoints are rate-limited to help protect API quotas.
- Security notifications can alert a signed-in user when a saved API key is detected from another device or account.

### 6. Responsive Interface and PWA Support

- Responsive layouts for desktop and mobile screens.
- Full-screen document chat with desktop sidebar navigation and mobile navigation.
- Glossary terms are available through hover interactions on desktop and tap interactions on mobile.
- Installable Progressive Web App (PWA) support using Workbox through `vite-plugin-pwa`.
- In-app update prompts when a new version is available.

## Screenshots

### Landing Page

![Landing page](docs/screenshots/hero.png)

### Document Notes and Glossary

![Notes and glossary](docs/screenshots/summary-glossary.png)

### AI Document Chat

![AI chat](docs/screenshots/chat.png)

### Mobile Interface

![Mobile interface](docs/screenshots/mobile.png)

---

## How It Works

At a high level, the application follows this workflow:

```mermaid
flowchart TD
    A[Upload documents] --> B[Extract text]
    B --> C{Choose an action}
    C --> D[Summary, Notes, or Explain]
    C --> E[Chunk document text]
    E --> F[Generate embeddings]
    F --> G[Store vectors in MongoDB Atlas]
    G --> H[Retrieve relevant chunks]
    H --> I[Generate grounded chat response]
    D --> J[Display result]
    I --> J
    J --> K[Optionally save session]
```

### RAG Pipeline

1. Extracted document text is split into chunks of approximately 6,000 characters with a 200-character overlap.
2. Each chunk is embedded using Google's `gemini-embedding-001` model with 768 dimensions.
3. Chunks and their embeddings are stored in MongoDB Atlas.
4. A user question is embedded and used to retrieve relevant chunks through Atlas Vector Search.
5. The retrieved context is passed to the generation model to produce an answer with source references.

The MongoDB Atlas Vector Search index must be configured as described in [Getting Started](#getting-started).

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS v4, Framer Motion, React Router |
| Backend | Node.js, Express 5 |
| Database | MongoDB Atlas, Mongoose, Atlas Vector Search |
| AI Generation | Google Gemini 2.5 Flash |
| Embeddings | Google `gemini-embedding-001` (768 dimensions) |
| Session Title Generation | Groq (`llama-3.1-8b-instant`) |
| Authentication | Google OAuth 2.0, JSON Web Tokens (JWT) |
| Document Processing | pdfjs-dist, Mammoth, officeparser, Tesseract.js |
| Security | Helmet, express-rate-limit, CORS allowlisting |
| PWA | vite-plugin-pwa, Workbox |

## Project Structure

```text
DocuMind-AI/
├── client/
│   ├── public/
│   └── src/
│       ├── api/              # API clients
│       ├── components/       # UI components
│       ├── constants/        # Shared constants
│       ├── context/          # React context and authentication
│       ├── hooks/            # Reusable application hooks
│       └── utils/            # Frontend helpers
├── docs/
│   └── screenshots/          # Application screenshots
├── server/
│   ├── config/               # Database configuration
│   ├── controllers/          # Request handlers
│   ├── middleware/           # Authentication and upload middleware
│   ├── models/               # Mongoose models
│   ├── routes/               # API routes
│   └── utils/                # Extraction, chunking, embeddings, retrieval
├── package.json              # Root development scripts
└── README.md
```

## Getting Started

Follow these steps to run the application locally.

### Prerequisites

- Node.js **22.13 or newer** and npm.
- A MongoDB Atlas cluster.
- A Google Gemini API key: [Google AI Studio](https://aistudio.google.com/apikey).
- A Google OAuth 2.0 client ID: [Google Cloud Console](https://console.cloud.google.com/).
- A Groq API key is optional and is used for AI-generated session titles.

### 1. Clone the Repository

```bash
git clone https://github.com/Namanshrestha-bit/DocuMind-AI.git
cd DocuMind-AI
```

### 2. Install Dependencies

Run these commands from the project root:

```bash
npm ci --prefix client
npm ci --prefix server
npm ci
```

The root package installs `concurrently`, which is used to start the frontend and backend together.

### 3. Configure MongoDB Atlas

Create a MongoDB Atlas cluster and configure an Atlas Vector Search index for the `DocumentChunk` collection.

The index used by the application is named **`vector_index`** and must index the `embedding` field with **768 dimensions**.

Make sure the index definition is compatible with the application's vector-search query and filter fields.

### 4. Configure Environment Variables

Create a `.env` file inside the `server` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_CLIENT_ID=your_google_oauth_client_id
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
API_KEY_ENCRYPTION_SECRET=replace_with_a_secure_random_secret
GROQ_API_KEY=your_groq_api_key
```

`GROQ_API_KEY` is optional. It enables AI-generated session titles; the application can fall back when it is not configured or unavailable.

Create a `.env` file inside the `client` directory:

```env
VITE_API_BASE_URL=http://localhost:5000/api
VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id
```

Use your own credentials.

**Never commit `.env` files, API keys, database connection strings, or JWT secrets to Git.** Configure the corresponding production environment variables in your hosting provider as well.

### 5. Start the Application

From the project root, run:

```bash
npm run dev
```

This starts both services:

| Service | Local URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:5000 |

---

## Environment Variables

### Server (`server/.env`)

| Variable | Required | Purpose |
|---|---|---|
| `PORT` | No | Backend port. |
| `MONGO_URI` | Yes | MongoDB Atlas connection string. |
| `GEMINI_API_KEY` | Yes* | Server fallback Gemini API key. |
| `GOOGLE_CLIENT_ID` | Yes | Google OAuth client ID used by the server. |
| `JWT_SECRET` | Yes | Secret used to sign application JWTs. |
| `CLIENT_URL` | Yes | Frontend origin allowed by the server's CORS configuration. |
| `API_KEY_ENCRYPTION_SECRET` | Yes | Secret used to encrypt user-provided API keys. |
| `GROQ_API_KEY` | No | Enables AI-generated session titles. |

### Client (`client/.env`)

| Variable | Required | Purpose |
|---|---|---|
| `VITE_API_BASE_URL` | Yes | Base URL for the backend API. |
| `VITE_GOOGLE_CLIENT_ID` | Yes | Google OAuth client ID used by the frontend. |

`GEMINI_API_KEY` is required for the server fallback flow. Users may also provide their own Gemini key through the application, depending on the configured usage mode.

---

## API Overview

All backend routes are prefixed with `/api`.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/upload` | Upload files, extract text, and create embeddings. |
| `POST` | `/ai/generate` | Generate Summary, Notes, or Explain output for a fresh upload. |
| `POST` | `/ai/generate-from-session` | Generate content from a saved session. |
| `POST` | `/ai/chat` | Ask a question about a fresh upload. |
| `POST` | `/ai/chat-from-session` | Chat with a saved session and persist chat history. |
| `POST` | `/auth/google` | Verify Google sign-in and issue an application JWT. |
| `GET` | `/auth/me` | Get the authenticated user. |
| `POST` | `/sessions` | Save a session. |
| `GET` | `/sessions` | List the current user's sessions. |
| `GET` | `/sessions/:id` | Retrieve a session. |
| `PATCH` | `/sessions/:id` | Update a saved session response. |
| `DELETE` | `/sessions/:id` | Delete a session. |
| `POST` | `/apikey` | Save a user-provided Gemini API key. |
| `GET` | `/apikey/status` | Check API-key status and guest usage. |
| `POST` | `/guest-session` | Save temporary anonymous work. |
| `GET` | `/guest-session` | Restore temporary anonymous work. |
| `DELETE` | `/guest-session` | Discard temporary anonymous work. |
| `POST` | `/guest-session/convert` | Convert a guest session after sign-in. |
| `GET` | `/notifications` | List user notifications. |
| `PATCH` | `/notifications/:id/read` | Mark a notification as read. |
| `DELETE` | `/notifications/:id` | Delete a notification. |

The AI routes are rate-limited to help protect the configured model API quota.

## Important Implementation Notes

- **Fresh uploads and saved sessions use different data paths.** Fresh uploads can use an in-memory knowledge store for immediate processing. Reopened sessions are loaded from MongoDB so they remain available after a server restart.
- **Generation and chat use different context strategies.** Summary, Notes, and Explain use document-level content, while chat retrieves relevant chunks to keep each question focused.
- **Embeddings are deduplicated by content hash.** Re-uploading identical content can reuse existing embeddings instead of generating them again.
- **Temporary and saved data have different lifecycles.** Anonymous or unsaved upload data is temporary; signed-in users can save work as persistent sessions.
- **Multi-document retrieval is balanced.** Retrieval is performed across selected documents so that one document is less likely to dominate the context.

## Known Limitations

- OCR is available for standalone image uploads. Text inside images embedded within PDFs or PowerPoint files is not independently OCR-processed by the current extraction workflow.
- Fresh-upload state uses an in-memory store. A multi-instance backend deployment would need shared storage, such as Redis or a database-backed workflow, for that state.
- Anonymous work is temporary and is not retained indefinitely like a saved signed-in session.
- AI-generated content depends on external model APIs, configured credentials, and service availability. Answers should be checked against the cited source material for important decisions.

## Roadmap

Potential improvements include:

- [ ] Flashcard generation from uploaded documents.
- [ ] Quiz generation with answer keys.
- [ ] Important-question generation for revision.
- [ ] Streaming AI responses.
- [ ] Export summaries and notes to PDF or Markdown.
- [ ] More precise page-level source citations.
- [ ] Automated unit and integration tests.

## Contributing

Issues, suggestions, and pull requests are welcome. Before contributing, open an issue to describe the proposed change.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request.

## Maintainer

Maintained by [Naman Shrestha](https://github.com/Namanshrestha-bit).

---

<div align="center">

Built to make working with long documents more interactive and accessible.

<a href="https://documind-ai-brown.vercel.app/">Open DocuMind AI</a>

</div>
