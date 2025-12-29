# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Retrieval-Augmented Generation (RAG) system for querying course materials using semantic search and AI-powered responses. The system processes structured course documents, stores them in ChromaDB for vector search, and uses Claude (Anthropic's API) with tool calling to generate contextual answers.

## Development Commands

### Running the Application

```bash
# Quick start (recommended)
./run.sh

# Manual start
cd backend && uv run uvicorn app:app --reload --port 8000
```

The application runs at `http://localhost:8000` (web interface) and `http://localhost:8000/docs` (API docs).

### Environment Setup

```bash
# Install uv package manager
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install dependencies
uv sync
```

Required environment variables (`.env` file):
- `ANTHROPIC_API_KEY`: Your Anthropic API key for Claude

### Important: Package Management

**CRITICAL: Always use `uv` to manage ALL dependencies and run commands. NEVER use `pip` directly.**

This project exclusively uses `uv` as the package manager. All Python commands must be run through `uv run` to ensure the correct virtual environment and dependencies are used.

```bash
# Correct - use uv
uv add anthropic
uv sync
uv run python script.py
uv run uvicorn app:app --reload

# WRONG - do not use these
pip install anthropic
python script.py
pip freeze
```

## Architecture Overview

### Core Components

The system follows a modular RAG architecture with clear separation of concerns:

**RAGSystem** (`backend/rag_system.py`) - Main orchestrator that coordinates all components:
- Initializes and manages all core services
- Processes queries through the tool-based search workflow
- Handles document ingestion from files or folders

**VectorStore** (`backend/vector_store.py`) - ChromaDB-based vector storage with two collections:
- `course_catalog`: Stores course metadata (titles, instructors, lesson info) for semantic course name resolution
- `course_content`: Stores chunked course content with metadata for retrieval
- Supports fuzzy course name matching via vector search
- Implements flexible filtering by course and/or lesson number

**DocumentProcessor** (`backend/document_processor.py`) - Parses structured course documents:
- Extracts course metadata from first 3 lines (title, link, instructor)
- Identifies lessons using "Lesson N: Title" markers
- Creates sentence-based chunks with configurable size and overlap
- Maintains lesson context in chunks for better retrieval

**AIGenerator** (`backend/ai_generator.py`) - Manages Claude API interactions:
- Implements tool calling workflow (make request → execute tools → final response)
- Uses static system prompt optimized for course Q&A
- Handles conversation history integration
- Configured with temperature=0 and max_tokens=800 for consistency

**ToolManager & CourseSearchTool** (`backend/search_tools.py`) - Tool-based search architecture:
- `CourseSearchTool`: Exposes vector search to Claude as a tool
- `ToolManager`: Registers tools and executes them during Claude's tool use
- Tracks sources from searches for UI display

**SessionManager** (`backend/session_manager.py`) - Manages conversation context:
- Creates and tracks conversation sessions
- Maintains rolling conversation history (configurable via `MAX_HISTORY`)
- Stores user/assistant message pairs

### Data Flow

1. **Document Ingestion**: Files in `docs/` → DocumentProcessor → VectorStore (two collections)
2. **Query Processing**: User query → RAGSystem → AIGenerator (with tools) → Claude decides to use search tool → ToolManager executes search → VectorStore retrieves chunks → Claude synthesizes answer
3. **Session Management**: Each query updates session history for context in follow-up questions

### Course Document Format

Course documents in `docs/` follow this structure:
```
Course Title: [title]
Course Link: [url]
Course Instructor: [name]

Lesson 0: [Lesson Title]
Lesson Link: [url]
[Lesson content...]

Lesson 1: [Lesson Title]
Lesson Link: [url]
[Lesson content...]
```

The system automatically parses this format and creates structured Course and Lesson objects.

### Configuration

All settings are centralized in `backend/config.py`:
- `ANTHROPIC_MODEL`: claude-sonnet-4-20250514
- `EMBEDDING_MODEL`: all-MiniLM-L6-v2 (sentence-transformers)
- `CHUNK_SIZE`: 800 characters
- `CHUNK_OVERLAP`: 100 characters
- `MAX_RESULTS`: 5 search results per query
- `MAX_HISTORY`: 2 conversation exchanges retained

### Frontend

Simple HTML/CSS/JS interface in `frontend/`:
- `index.html`: Main chat interface
- `script.js`: Handles API calls to `/api/query` and `/api/courses`
- `style.css`: Styling

FastAPI serves static files from `frontend/` directory at the root path.

## Key Design Decisions

**Tool-Based Search**: Claude decides when to search using tool calling rather than always retrieving context. This reduces unnecessary searches for general questions.

**Two-Collection Strategy**: Separating course metadata from content enables fuzzy course name matching (user says "MCP course" → resolves to full title) before filtering content search.

**Sentence-Based Chunking**: Chunks respect sentence boundaries rather than arbitrary character splits, improving retrieval quality.

**Chunk Context Injection**: First chunk of each lesson includes "Lesson N content:" prefix to help retrieval identify lesson-specific content.

**Stateless Vector Store**: ChromaDB persists to `./chroma_db` directory. On startup, the app loads documents from `docs/` without re-processing existing courses.
