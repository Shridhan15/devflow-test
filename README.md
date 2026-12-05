# DevFlow

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_Workflow-1C3C3C)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Store-FF6F00)
![React](https://img.shields.io/badge/React-Vite_&_TailwindCSS-61DAFB?logo=react&logoColor=black)

An agentic AI software engineering workflow and multi-repository workspace manager built with **LangGraph**, **FastAPI**, **ChromaDB**, and **React**. DevFlow syncs with GitHub repositories, performs incremental polyglot code indexing, plans and executes code modifications, runs automated validation checks, and pauses for two-stage human-in-the-loop approval before opening Pull Requests.

---

## Architecture & Workflow

```mermaid
flowchart TD
    A[User Task + Repo URL] --> B[Setup Node<br/>Git Sync & Delta Calc]
    B --> C[AST / Frontend Indexer<br/>Isolated Chroma Collection ws_*]
    C --> D[Reader Node<br/>Vector Search + Keyword Fallback]
    D --> E[Planner Node<br/>Step-by-Step Architecture Plan]
    E --> F[Coder Node<br/>Structured Full-File Edits]
    F -->|Schema / Parse Failure| E
    F --> G[Tester Node<br/>Execution & Syntax Check]
    G -->|Execution Error| E
    G --> H[AI Reviewer Node<br/>Automated Code Audit]
    H -->|Rejected| E
    H -->|Approved| I{Stage 1:<br/>Human Code Review}
    I -->|Request Changes| D
    I -->|Approve| J{Stage 2:<br/>Human PR Authorization}
    J -->|Abort| K[End Session]
    J -->|Authorize| L[Push Branch & Open GitHub PR]
```

---

## Key Features

- **Multi-Workspace Management:** Track, persist, and switch between multiple GitHub repositories using a SQLite workspace registry (`workspaces_state.sqlite`) and a sidebar-driven React dashboard.
- **Per-Workspace Vector Isolation:** Every repository is indexed into its own dedicated ChromaDB collection (`ws_<workspace_id>`), eliminating cross-repo vector contamination and avoiding full-database wipes on re-index.
- **Polyglot & Incremental Indexing:**
  - **Python (`.py`):** Parsed via Python's native `ast` module to extract exact `FunctionDef`, `AsyncFunctionDef`, and `ClassDef` structures.
  - **Frontend (`.js`, `.jsx`, `.ts`, `.tsx`, `.css`):** Chunked using LangChain's syntax-aware `RecursiveCharacterTextSplitter`.
  - **Git Delta Syncing:** Runs `git diff --name-only` against the last indexed commit to surgically delete stale vectors and re-index only modified files, while pruning `node_modules`, `dist`, `.git`, and `venv`.
- **Resilient Multi-Agent Pipeline (LangGraph):**
  - **Setup & Reader:** Syncs the repository, checks out a dedicated feature branch (`devflow/<id>`), and retrieves relevant files via vector similarity + keyword fallback.
  - **Planner & Coder:** Separates architectural planning from code generation using strict Pydantic schemas, full-file rewrite safeguards, and graceful retry loops on parsing failures instead of crashing the server.
  - **Tester & AI Reviewer:** Validates modified files and runs an automated review pass before interrupting the user.
- **Two-Stage Human-in-the-Loop Approval:**
  - **Stage 1 (Code Review):** Inspect proposed file changes in the UI, approve them, or submit targeted feedback to loop the agents back for revisions.
  - **Stage 2 (PR Authorization):** Explicitly authorize or abort pushing the feature branch and opening a GitHub Pull Request.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Orchestration** | Python, FastAPI, Uvicorn, LangGraph, LangChain, Pydantic |
| **Vector DB & Embeddings** | ChromaDB, HuggingFace (`all-MiniLM-L6-v2`) |
| **State & Git** | SQLite, Git / GitPython |
| **Frontend** | React, Vite, Tailwind CSS, Lucide React |

---

## Project Structure

```text
devflow/
├── main.py                 # LangGraph state graph, setup/reader/workflow nodes
├── server.py               # FastAPI server & REST endpoints
├── agents.py               # Planner, Coder, and Reviewer prompts, Pydantic schemas, and nodes
├── ast_indexer.py          # Polyglot AST/frontend indexer with isolated ChromaDB collections
├── github_service.py       # Git workspace syncing, delta calculation, and branch/PR operations
├── workspace_db.py         # SQLite workspace registry and commit tracking
├── workspaces/             # Local cloned repositories (isolated per workspace)
├── chroma_db/              # Persistent ChromaDB vector store
├── workspaces_state.sqlite # SQLite database for workspace metadata & last synced commit
└── devflow-ui/             # Modular React + Vite frontend
    └── src/
        ├── pages/
        │   └── Dashboard.jsx
        ├── components/
        │   ├── Sidebar.jsx
        │   ├── WorkspaceView.jsx
        │   ├── TaskForm.jsx
        │   └── ReviewPanel.jsx
        └── services/
            └── api.js
```

---

## API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/workspaces` | Returns all tracked workspaces and their last synced commit hashes. |
| `POST` | `/api/start` | Initializes or syncs a workspace, runs the agent graph, and pauses at Stage 1 Code Review. |
| `POST` | `/api/feedback` | Resumes a paused LangGraph thread with human approval, revision feedback, or PR authorization. |

---

## Getting Started

### Prerequisites

- **Python** 3.10+
- **Node.js** 18+ and npm
- **Git** installed and available in PATH
- API key for your configured LLM provider (e.g., Groq) and a **GitHub Personal Access Token** (`repo` scope)

### 1. Backend Setup

```bash
# Clone the repository
git clone <your-repo-url>
cd devflow

# Create and activate a virtual environment
python -m venv venv

# Windows:
.\venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key_here
GITHUB_TOKEN=your_github_personal_access_token_here
```

Start the FastAPI server:

```bash
python server.py
```

The backend loads `all-MiniLM-L6-v2` into memory and starts listening on `http://127.0.0.1:8000`.

### 2. Frontend Setup

Open a second terminal:

```bash
cd devflow-ui
npm install
npm run dev
```

Open the local Vite URL (typically `http://localhost:5173`) in your browser.

---

## Usage

1. Click **New Workspace** in the sidebar and paste a GitHub repository URL (or select an existing workspace).
2. Enter an engineering task directive (e.g., *"Add a cosine function to calculator.py"* or *"Create a Footer component and import it in App.jsx"*).
3. Click **Dispatch Engineering Agent**. DevFlow syncs the repo, builds or incrementally updates its isolated ChromaDB collection, plans, codes, tests, and runs an AI review.
4. **Stage 1 — Code Review:** Inspect the proposed modifications in the review panel. Click **Approve Code Modifications** to proceed, or enter feedback and click **Request Changes** to iterate.
5. **Stage 2 — PR Authorization:** Click **Authorize PR Creation** to push the feature branch and open the Pull Request on GitHub, or **Abort PR** to cancel.

---

## Roadmap

- [ ] **Real-Time Log Streaming (SSE):** Stream live LangGraph node updates directly to the React UI via FastAPI `StreamingResponse`.
- [ ] **Side-by-Side Diff Viewer:** Upgrade `ReviewPanel.jsx` to compare original vs. proposed code line by line.
- [ ] **Search/Replace Patch Mode:** Replace full-file rewrites with targeted `SEARCH` / `REPLACE` edit blocks for lower latency and token usage on large files.
- [ ] **Automated Frontend Build Verification:** Extend the Tester node to run `npm run build` / linter checks on JS/React repositories.
