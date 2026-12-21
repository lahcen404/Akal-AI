<p align="center">
  <img src="logo.png" alt="AKALAI logo" width="520">
</p>

# AKALAI

### Where Plants Meet Intelligence.

AKALAI is a planned smart agriculture platform for crop-health monitoring, plant-disease detection, and AI-assisted agricultural guidance.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-UI-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![YOLO](https://img.shields.io/badge/YOLO-Detection-111F68)](https://ultralytics.com/)
[![LangChain](https://img.shields.io/badge/LangChain-RAG-1C3C3C)](https://www.langchain.com/)
[![LangGraph](https://img.shields.io/badge/LangGraph-Agents-1C3C3C)](https://www.langchain.com/langgraph)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

> **Project status:** The repository currently contains a project scaffold. The features and architecture described below are planned; the application is not yet fully implemented or operational.

## Table of Contents

- [About the Project](#about-the-project)
- [Main Features](#main-features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Database Design](#database-design)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [Project Roadmap](#project-roadmap)
- [Project Information](#project-information)
- [Future Improvements](#future-improvements)
- [License](#license)

## About the Project

AKALAI is an intelligent agriculture platform designed to help farmers monitor crop health, detect plant diseases, and receive AI-powered agricultural guidance. Its planned tools bring farm records, image-based detection, and agricultural knowledge assistance together in one platform.

## Main Features

The following capabilities describe the intended product scope; they are not implemented yet.

### 1. Plant Disease Detection

- Upload plant images for analysis.
- Detect plant diseases using a YOLO-based model.
- Display the predicted disease class and confidence score.
- Show annotated images and detection results.
- Save detection history for later review.

### 2. AI Agricultural Assistant

- Retrieve agricultural information from a knowledge base using retrieval-augmented generation (RAG).
- Use a multi-agent architecture coordinated by **AgriAgent**, the main orchestrator.
- Include specialized **Plant Health**, **Agricultural Knowledge**, **Prevention Advisor**, and **Report** agents.
- Retain conversation history and provide contextual responses.

### 3. Farm Management

- Create, view, update, and delete crop records.
- Create, view, update, and delete observations.
- View plant-detection history.
- Manage assistant conversations.
- Generate and download PDF reports.

### 4. Administration

- Manage platform users.
- Manage platform-level settings and resources.
- Apply role-based access control for **Farmer** and **Admin** roles.

## Architecture

The planned client is a React application that communicates with a modular FastAPI backend. PostgreSQL will hold application records. A YOLO model will support image-based disease detection, while a LangChain RAG pipeline will retrieve relevant agricultural knowledge using Hugging Face embeddings and ChromaDB. LangGraph will orchestrate the assistant agents. MLflow and Airflow are planned for model lifecycle and workflow operations, and Docker is intended for containerization.

```mermaid
flowchart LR
    Farmer[Farmer / Admin] --> Frontend[React frontend]
    Frontend -->|HTTP API| Backend[FastAPI backend]
    Backend <--> PostgreSQL[(PostgreSQL<br/>application data)]

    Backend -->|Plant image| YOLO[YOLO detection]
    YOLO -->|Class, confidence, annotations| Backend

    Backend -->|Question and context| Graph[LangGraph workflow]
    Graph --> AgriAgent[AgriAgent orchestrator]
    AgriAgent --> Health[Plant Health Agent]
    AgriAgent --> Knowledge[Agricultural Knowledge Agent]
    AgriAgent --> Prevention[Prevention Advisor Agent]
    AgriAgent --> Report[Report Agent]
    AgriAgent --> RAG[LangChain RAG pipeline]
    RAG --> Embeddings[Hugging Face embeddings]
    RAG <--> Chroma[(ChromaDB<br/>vector embeddings)]
    Documents[Agricultural documents] --> RAG
    Graph -->|Contextual response| Backend

    MLflow[MLflow] -. model tracking .-> YOLO
    Airflow[Airflow] -. workflow orchestration .-> MLflow
    Docker[Docker] -. containerization .-> Frontend
    Docker -. containerization .-> Backend
```

## Technology Stack

These are the technologies planned for the platform; integrations may change during development.

| Category | Technologies |
| --- | --- |
| Frontend | React, JavaScript, CSS |
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL, SQLAlchemy, Alembic |
| Computer Vision | PyTorch, YOLO, Ultralytics, OpenCV |
| RAG | LangChain, Hugging Face, ChromaDB |
| Multi-Agent | LangGraph |
| MLOps | MLflow, Airflow |
| Monitoring | Prometheus, Grafana, Evidently AI |
| Testing | Pytest, HTTPX, Playwright |
| Deployment | Docker, GitHub Actions |

## Project Structure

```text
AKALAI/
├── frontend/          # React application
├── backend/           # FastAPI application and API modules
├── ml/                # Notebooks, datasets, models, and scripts
├── knowledge_base/    # Source and processed agricultural documents
├── mlops/             # MLOps and monitoring scaffolding
├── infrastructure/    # Container and infrastructure configuration
├── docs/              # Project documentation and diagrams
└── .github/           # GitHub workflows
```

## Database Design

The planned relational data model centers on seven entities:

| Entity | Purpose |
| --- | --- |
| **User** | Farmer and administrator accounts and roles |
| **Crop** | Crops managed by a user, including their farm records |
| **Detection** | Image-analysis requests and their predicted results |
| **Observation** | Farmer-entered crop and field observations |
| **Conversation** | An assistant conversation associated with a user |
| **Message** | Individual user and assistant messages in a conversation |
| **Report** | Generated summaries of relevant farm information |

PostgreSQL is planned for application data. ChromaDB will store vector embeddings used by the RAG knowledge-retrieval pipeline.

## Installation and Setup

The repository is currently a scaffold: dependency manifests and service configuration files are empty, and application entry points are placeholders. The commands below show the intended setup workflow and may not run successfully until implementation and configuration are added.

### 1. Clone the repository

Replace `<repository-url>` with the URL of the AKALAI repository:

```bash
git clone <repository-url>
cd AKALAI
```

### 2. Create and activate a Python virtual environment

```bash
python -m venv .venv
```

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1
```

### 3. Install backend dependencies

Once `backend/requirements.txt` has been populated:

```bash
python -m pip install -r backend/requirements.txt
```

### 4. Configure environment variables

The root `.env.example` is currently an empty placeholder. Copy it for local configuration and add the required values from the example in [Environment Variables](#environment-variables) after backend settings are implemented:

```bash
cp .env.example .env
```

Do not commit `.env` or real credentials.

### 5. Start the backend

After the backend dependencies and application entry point are implemented, the intended development command is:

```bash
uvicorn app.main:app --reload --app-dir backend
```

### 6. Install and start the frontend

The frontend does not yet have a `package.json`. Once its package manifest and scripts are added, the intended workflow is:

```bash
cd frontend
npm install
npm run dev
```

### 7. Start Docker services

The Docker Compose file is currently empty. Once its service definitions are ready, start the configured services with:

```bash
docker compose -f infrastructure/docker-compose.yml up --build
```

## Environment Variables

The following is an illustrative template only. These names and placeholder values are not yet wired into application configuration. Replace placeholders locally and never commit real secrets.

```dotenv
DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:5432/<database>
SECRET_KEY=<replace-with-a-long-random-secret>
MODEL_PATH=ml/models/best_model.pt
CHROMA_PERSIST_DIRECTORY=knowledge_base/chroma_db
LLM_API_KEY=<your-provider-api-key>
LLM_MODEL_NAME=<provider-model-name>
```

## Project Roadmap

All phases below are planned development work:

1. Project setup and infrastructure.
2. Database and authentication.
3. Farm management.
4. YOLO model development and integration.
5. RAG knowledge base.
6. Multi-agent assistant.
7. Frontend development.
8. MLOps, testing, and deployment.

## Project Information

- **Project:** AKALAI – Smart Agriculture AI Platform
- **Program:** YouCode Fil Rouge project
- **Academic year:** 2026–2027
- **Project deadline:** 26 March 2027
- **Author:** Lahcen AIT MASKOUR

## Future Improvements

Potential future enhancements include multilingual agricultural guidance, support for additional crops and regional disease references, integration with field sensors and weather data, and expanded model monitoring. These are possibilities for future work, not current platform capabilities.

## License

**License not yet selected.** No license is currently specified for this project.
