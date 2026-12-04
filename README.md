# AI-Driven Intelligent Query Resolution Platform
### Infosys Internship Project • Comprehensive Enterprise Implementation Across Milestones 1–4

**Lead Engineer:** Harshvardhan Raj | **Total Project Budget:** Exactly $0.00 (No paid APIs or credit card required)

---

## 🌐 Live Cloud Deployment Details

| Component | Hosting Platform | Deployment URL |
| :--- | :--- | :--- |
| **Frontend Application** | Vercel | [development-of-ai-based-knowledge-r-neon.vercel.app](https://development-of-ai-based-knowledge-r-neon.vercel.app) |
| **Backend REST API** | Render | [development-of-ai-based-knowledge-5kcv.onrender.com](https://development-of-ai-based-knowledge-5kcv.onrender.com) |
| **Interactive Swagger API Documentation** | Render | [development-of-ai-based-knowledge-5kcv.onrender.com/docs](https://development-of-ai-based-knowledge-5kcv.onrender.com/docs) |

---

## 🌟 Executive Overview

Organizations, educational institutions, and enterprise teams maintain extensive amounts of information in different formats, such as documents, internal policies, employee handbooks, and frequently asked questions. However, locating accurate and verified information from these sources can still be a slow, disconnected, and challenging process.

This project introduces a **production-ready, domain-independent conversational query resolution platform** that supports both voice and text-based interactions.

The platform processes documentation in multiple formats, including PDF, DOCX, TXT, and CSV. It automatically builds a vector-based Retrieval-Augmented Generation (RAG) pipeline and coordinates a **five-agent LangGraph state machine** to understand and resolve user queries.

Other important capabilities include calibrated Sigmoid-based confidence evaluation, a real-time **Response Transparency Panel**, and continuous identification and monitoring of missing knowledge through analytics.

---

## 📐 System Architecture and Overall Design

The architecture represents the interaction between the frontend, backend, document ingestion pipeline, multi-agent processing system, vector database, reranking engine, and analytics storage.

```text
                                  +------------------------------------+
                                  |   React.js Single-Page Frontend    |
                                  | (Tech Blue, Dark Slate, Web Speech)|
                                  +-----------------+------------------+
                                                    | Web Speech API (Voice In/Out)
                                                    | REST API & JSON Payloads
                                                    v
                                  +------------------------------------+
                                  |   FastAPI Asynchronous Gateway     |
                                  |     (/api/upload, /api/query)      |
                                  +-----------------+------------------+
                                                    |
                       +----------------------------+----------------------------+
                       |                                                         |
                       v                                                         v
         +----------------------------+                            +----------------------------+
         |  Knowledge Base Ingestion  |                            | LangGraph Multi-Agent Flow |
         |   (pypdf, docx, CSV FAQ)   |                            | (Cyclic State Machine)     |
         +-------------+--------------+                            +-------------+--------------+
                       |                                                         |
         +-------------v--------------+                            +-------------v--------------+
         | Local FastEmbed (CPU 384d) |                            | 1. Memory Agent (8B)       |
         |    (bge-small-en-v1.5)     |                            | 2. Understanding Agent (8B)|
         +-------------+--------------+                            | 3. Clarification (70B)     |
                       |                                           | 4. Retrieval & Reranker    |
         +-------------v--------------+                            | 5. Response Synthesis(70B) |
         |   Qdrant Vector Database   |                            +-------------+--------------+
         | (Cloud Free Tier / Disk)   |                                          |
         +-------------+--------------+                                          v
                       |                                           +----------------------------+
                       +------------------------------------------>| Local FlashRank Cross-Enc. |
                                                                   |  (MiniLM-L-6, Sigmoid Cfg) |
                                                                   +-------------+--------------+
                                                                                 |
                                                                                 v
                                                                   +----------------------------+
                                                                   | Relational Analytics (SQL) |
                                                                   | (Neon Postgres / SQLite)   |
                                                                   +----------------------------+
```

---

## 🎨 Executive UI/UX Design Framework

The application follows a professional, clean, and minimal technology-oriented design approach developed using Tailwind CSS.

The interface incorporates the following visual standards:

- **Background Canvas:** A professional dark slate background using the hexadecimal color `#0B0F19`.
- **Card Surfaces:** Clearly organized interface elements using `#111827`, supported by subtle 1px border dividers in `#1F2937`.
- **Primary Accent Color:** Tech Blue (`#3B82F6`) is used for important interactions, selected elements, active states, and document citations.
- **Minimal and Accessible Interface:** The design avoids unnecessary neon lighting effects, excessive gradient combinations, and overcrowded visual elements to maintain a clean and professional appearance.

---

## 💰 Complete Project Cost Analysis – Exactly $0.00

The complete implementation is based on freely available technologies and free-tier services without requiring paid APIs or credit card registration.

| Component | Technology Used | Cost | Free-Tier Availability and Functionality |
| :--- | :--- | :--- | :--- |
| **Vector Database** | Qdrant Cloud Free Tier / Local Disk | **$0.00** | Provides a 1GB managed vector cluster without requiring a credit card |
| **Embeddings** | FastEmbed (`BAAI/bge-small-en-v1.5`) | **$0.00** | Creates 384-dimensional dense vector representations locally using CPU |
| **Cross-Encoder Reranker** | FlashRank (`ms-marco-MiniLM-L-6-v2`) | **$0.00** | Performs second-stage precision-based cross-encoder reranking on CPU |
| **Multi-Agent Orchestration** | LangGraph + Groq Cloud Free Tier | **$0.00** | Uses `llama-3.1-8b-instant` and `llama-3.3-70b-versatile` |
| **LLM Backup Service** | Google AI Studio | **$0.00** | Uses the free-tier `gemini-2.5-flash` model |
| **Voice Input and Text-to-Speech** | Browser Web Speech API | **$0.00** | Uses built-in `SpeechRecognition` and `speechSynthesis` functionality |
| **Relational Database and Analytics** | Supabase / Neon / SQLite | **$0.00** | Supports PostgreSQL document metadata storage and `query_analytics` |
| **Cloud Deployment** | Vercel (Frontend) + Render (Backend) | **$0.00** | Supports automated deployment through GitHub CI/CD integration |

---

## 🤖 Five-Agent LangGraph Orchestration Framework

The query-processing engine is designed around five specialized agents that operate together through a cyclic directed state machine. Each agent is responsible for a particular stage of query understanding, information retrieval, clarification, and response generation.

### 1. Conversation Memory Agent

**Model:** `llama-3.1-8b-instant`  
**Temperature:** 0.0

This agent uses previous conversation messages to understand references and pronouns in follow-up questions.

For example, when a user asks questions such as *"How much does it cost?"* or *"What about that?"*, the agent identifies the relevant context from the conversation history and converts the question into a complete, independent search query.

### 2. Query Understanding Agent

**Model:** `llama-3.1-8b-instant`  
**Temperature:** 0.0

This agent examines the user's question and identifies its purpose. Based on the detected intent, it classifies the query into one of four categories:

- `factual`
- `procedural`
- `comparative`
- `ambiguous`

This classification helps determine the appropriate processing path for the incoming question.

### 3. Clarification Agent

**Model:** `llama-3.3-70b-versatile`  
**Temperature:** 0.3

When a query is identified as unclear through `is_ambiguous == True`, the system directly transfers control to the Clarification Agent.

Rather than performing potentially incorrect or speculative vector searches, this agent requests additional information from the user by providing suitable clarification options.

### 4. Retrieval and Reranking Agent

This agent locates relevant information from the indexed knowledge base.

Its processing activities include:

- Retrieving the Top-15 relevant candidate chunks from Qdrant.
- Applying FlashRank cross-encoder reranking using `ms-marco-MiniLM-L-6-v2`.
- Calculating calibrated confidence values using the Sigmoid mathematical function.

The confidence calculation follows this formula:

$$C = \frac{1}{1 + e^{-z}}$$

The system uses a minimum confidence requirement of $0.40$. Retrieved chunks with confidence values below this threshold are removed from the final selection.

If all retrieved chunks receive confidence scores below $0.40$, the system identifies the question as a **Knowledge Gap** and automatically records the information in `query_analytics`.

### 5. Response Generation Agent

**Model:** `llama-3.3-70b-versatile`  
**Temperature:** 0.1

The final agent prepares responses using only the verified information retrieved from the knowledge base.

It generates answers based on the selected document chunks and includes inline source references to improve reliability and traceability.

The citation format used is:

`[DocumentName, p.X, Chunk#Y]`

This format enables users to identify the document, page, and specific chunk from which the response was generated.

---

## 🎙️ Secure and Reliable Web Speech API Integration

The application supports voice-based interaction through the browser's native Web Speech API. This functionality provides both speech recognition and text-to-speech output without depending on paid external services.

### Voice Input (`window.SpeechRecognition` / `window.webkitSpeechRecognition`)

The voice recognition module includes several reliability improvements:

- **Microphone Permission Verification:** Before starting speech recognition, the application calls `navigator.mediaDevices.getUserMedia({ audio: true })` to confirm that microphone access is available.
- **Continuous Audio Recognition:** The settings `continuous: true` and interim text streaming are enabled to allow recognition to continue through natural pauses without prematurely interrupting the user's input.
- **Independent Session Management:** A new speech recognition instance is dynamically created for every session. This helps prevent errors such as `InvalidStateError` and unexpected silent interruptions.
- **Integrated Error Guidance:** When microphone permissions are restricted by the browser, the interface displays useful alerts to help users resolve the issue.

### Voice Output (`window.speechSynthesis`)

The speech generation functionality includes the following features:

- **Text Cleaning Before Speech Generation:** A regex-based sanitization process removes Markdown formatting symbols such as `**`, `*`, and `_`, along with code fences, bullet symbols, and bracketed citations like `[hr_policy.txt, p.1, Chunk#1]`. This helps generate more natural and understandable spoken responses.
- **Audio Waveform Visualization:** Animated waveform bars provide a visual indication of audio playback.
- **Playback Controls:** Users can manage voice output through simple one-click play, pause, and stop controls.

---

## 📊 Major User Interface and Management Capabilities

### 1. Expandable LangGraph Pipeline Ribbon

The multi-agent processing pipeline is displayed through a collapsible dropdown interface.

- The ribbon uses the label **`LangGraph Pipeline: [ 5 Agents ▾ ]`**.
- It remains collapsed by default to provide more vertical space for the main application interface.
- Users can expand or collapse the pipeline whenever they need to inspect the agent-processing stages.

### 2. Automatically Generated Document-Based Query Suggestions

The application replaces fixed placeholder suggestion cards with questions generated dynamically from documents currently available in the knowledge base.

Its functionality includes:

- Creating query suggestions based on uploaded documents.
- Immediately removing related suggestions when their corresponding documents are deleted from the knowledge base.
- Showing a simple informational placeholder when no documents are available, encouraging users to upload files or add sample datasets.

### 3. Knowledge Gap Analytics and Report Management

The analytics module provides a live overview of query performance and unanswered questions.

The dashboard monitors:

- Total number of queries submitted.
- Number of unanswered questions.
- Number of low-confidence queries with confidence values below $0.40$.

It also provides two report-management operations:

- **Individual Report Removal:** Users can delete a particular knowledge gap entry using its trash-can icon.
- **Bulk Report Removal:** Users can remove all previously recorded reports at once by selecting **`Clear All Reports`**.

### 4. Response Transparency Panel

The Response Transparency Panel provides additional visibility into how the system processes questions and selects information for its answers.

Its main components include:

- **Query Comparison:** A side inspector displays the original question entered by the user alongside the standalone query generated after resolving conversational references.
- **Confidence Indicator:** A calibrated confidence gauge classifies responses into three levels:
  - High: $\ge 75\%$
  - Medium: $40\% - 74\%$
  - Knowledge Gap: $< 40\%$
- **Source Information Cards:** Every retrieved source chunk displays its document name, page number, chunk index, and an available copy button.

---

## 📡 REST API Documentation and Endpoint Reference

The backend provides multiple REST API endpoints for document processing, query execution, system monitoring, analytics, and conversation history management.

| Method | API Endpoint | Functionality |
| :--- | :--- | :--- |
| `GET` | `/` | Displays system status, application version, and budget verification information |
| `GET` | `/api/health` | Performs a detailed health check of DB, Qdrant, FastEmbed, FlashRank, and Groq |
| `POST` | `/api/upload` | Accepts and processes documents in PDF, DOCX, TXT, and CSV formats |
| `GET` | `/api/documents` | Returns all indexed documents along with their chunk counts |
| `DELETE` | `/api/documents/{id}` | Removes a selected document and its associated indexed vectors using failsafe Point ID deletion |
| `POST` | `/api/query` | Executes the multi-agent LangGraph query-resolution workflow |
| `GET` | `/api/analytics` | Retrieves analytics summary information and recent knowledge gap records |
| `DELETE` | `/api/analytics/{gap_id}` | Deletes an individual knowledge gap report |
| `DELETE` | `/api/analytics` | Removes all previously stored knowledge gap reports |
| `POST` | `/api/seed-samples` | Loads predefined sample datasets covering HR, Academic, FAQ, and Cloud domains |
| `GET` | `/api/chat/history/{session_id}` | Fetches previously stored conversation history for a particular session |

---

## 🚀 Quickstart Guide and Local Environment Configuration

The following instructions describe how to install the necessary dependencies and run the application in a local development environment.

### 1. Software Prerequisites

Before beginning the installation process, make sure that the following software versions are available:

- Python 3.10+ (Tested using Python 3.13).
- Node.js 18+ (Tested using Node v24).

### 2. Backend Setup and Execution

Use the following commands to configure and start the backend application:

```bash
# Move into the backend directory
cd backend

# Generate the .env configuration file using the template
copy .env.example .env

# Install all required backend packages
pip install -r requirements.txt

# Execute the automated backend testing suite
python -m pytest tests -o pythonpath=. -v

# Launch the FastAPI server on port 8000
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

### 3. Frontend Setup and Execution

Open another terminal window and run the following commands:

```bash
# Enter the frontend directory
cd frontend

# Download and install frontend dependencies
npm install

# Run the Vite React development server on port 5173
npm run dev
```

After successfully starting both the backend and frontend servers, open the application in a browser using the following address:

**`http://localhost:5173`**

---

## 🧪 Automated Testing and Verification

The backend contains a comprehensive automated testing framework developed using pytest. The test suite verifies the major components and functionality implemented across all four project milestones.

To execute the complete testing suite, use the following commands:

```bash
cd backend
python -m pytest tests -o pythonpath=. -v
```

### Important Test Coverage Areas

The automated tests cover the following validation activities:

- **`test_pydantic_schemas`:** Examines the correctness and strict JSON schema validation for all five agents.
- **`test_intent_classification`:** Checks the classification of factual, procedural, comparative, and ambiguous user queries.
- **`test_langgraph_ambiguous_flow`:** Confirms that unclear questions are correctly redirected to the Clarification Agent through conditional routing.
- **`test_sigmoid_confidence_calculation`:** Validates the mathematical implementation of the Sigmoid confidence formula, $C = \frac{1}{1 + e^{-z}}$, including its output boundaries.
- **`test_reranker_threshold_and_knowledge_gap`:** Ensures that the 0.40 confidence threshold is correctly applied during filtering and knowledge gap identification.
- **`test_parse_txt_and_chunking`:** Examines TXT document processing and RecursiveCharacterTextSplitter configuration using 800 / 120 chunking.
- **`test_parse_csv_faq`:** Checks the conversion of CSV-based FAQ datasets into question-and-answer chunks.
- **`test_parse_pdf`:** Verifies PDF document extraction and accurate page-number assignment.
- **`test_seed_and_query_flow`:** Validates the complete FastAPI query-processing workflow, including sample dataset loading.

---

## 📁 Project Repository and Directory Organization

The repository is divided into separate backend and frontend modules to maintain a structured development environment.

The backend contains the API implementation, document ingestion functionality, database configuration, agent orchestration, reranking logic, sample datasets, and automated testing files.

The frontend contains the React application, styling configuration, voice processing utilities, API communication logic, and individual interface components.

The complete directory arrangement is provided below:

```text
├── backend/
│   ├── .env.example              # Free-tier environment template
│   ├── requirements.txt          # Python dependencies
│   ├── config.py                 # Configuration & model defaults
│   ├── database.py               # SQLAlchemy schema (documents, chunks, sessions, analytics)
│   ├── ingestion.py              # Multi-format parsers (PDF, DOCX, TXT, CSV) & FastEmbed
│   ├── reranker.py               # FlashRank cross-encoder & Sigmoid confidence scoring
│   ├── agents.py                 # 5 LangGraph agent nodes & compiled StateGraph
│   ├── main.py                   # FastAPI REST endpoints & analytics handlers
│   ├── Procfile                  # Render cloud deployment process definition
│   ├── sample_data/              # Primed domain datasets (HR, Academic, FAQ CSV, PDF)
│   │   ├── hr_policy.txt
│   │   ├── student_handbook.txt
│   │   ├── faq_knowledge.csv
│   │   └── cloud_architecture.pdf
│   └── tests/                    # Pytest test suite
│       ├── test_agents.py
│       ├── test_api.py
│       ├── test_ingestion.py
│       └── test_reranker.py
├── frontend/
│   ├── package.json              # React 19, Tailwind CSS, Lucide icons
│   ├── vite.config.js            # Vite configuration
│   ├── tailwind.config.js        # Executive dark slate & tech blue tokens
│   ├── vercel.json               # Vercel deployment rewrites
│   ├── index.html                # Google Fonts & viewport metadata
│   └── src/
│       ├── main.jsx              # React DOM entry point
│       ├── App.jsx               # Main state orchestrator
│       ├── index.css             # Base styles & audio animations
│       ├── utils/
│       │   ├── speech.js         # Hardened Web Speech API engine
│       │   └── api.js            # REST API client
│       └── components/
│           ├── Navbar.jsx        # Top brand, status pills, action buttons
│           ├── Sidebar.jsx       # Document uploader, domain tabs, doc list
│           ├── ChatInterface.jsx # Chat feed, pipeline dropdown, voice mic, dynamic prompts
│           ├── TransparencyPanel.jsx # Source chunks, confidence gauge, citations
│           └── AnalyticsModal.jsx    # Knowledge gap dashboard & report deletion
└── README.md
```

---

## 🏆 Project Milestone Completion and Compliance Matrix

The following table presents the deliverables completed and verified during the four development milestones.

| Milestone | Major Deliverables | Completion Status |
| :--- | :--- | :--- |
| **Milestone 1** | Document ingestion supporting PDF, DOCX, TXT, and CSV; 800/120 chunking configuration; FastEmbed-based vector indexing | ✅ Completed & Verified |
| **Milestone 2** | Query Understanding Agent, Retrieval Agent, Response Generation Agent, and LangGraph workflow implementation | ✅ Completed & Verified |
| **Milestone 3** | Clarification Agent, Conversation Memory Agent, Web Speech API voice input/output, and Response Transparency Panel | ✅ Completed & Verified |
| **Milestone 4** | Knowledge Gap Analytics, report deletion functionality, low-confidence query logging (<0.40), automated unit testing, and cloud deployment | ✅ Completed & Verified |

---

**Note:** The technical values, model names, API routes, file names, formulas, commands, deployment URLs, and implementation details have been retained as supplied. The wording and explanations have been rewritten without intentionally changing their technical meaning.
