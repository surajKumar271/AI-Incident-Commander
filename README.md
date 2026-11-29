# 🚨 AI Incident Commander
### An AI-Powered Multi-Agent System for Software Incident Investigation and Recovery Recommendations

AI Incident Commander is an AI-powered incident investigation and management platform designed to assist developers in analysing software incidents, identifying potential root causes, and generating recovery recommendations using specialised AI agents.

The system follows a structured, multi-agent workflow in which each agent performs a specific responsibility in the incident investigation process.

**Detect → Investigate → Identify Root Cause → Recommend Recovery → Verify**

The project combines a React-based frontend, a Node.js and Express backend, a Python-based AI service, LangGraph for agent orchestration, and PostgreSQL for data persistence.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Why AI Incident Commander?](#-why-ai-incident-commander)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Multi-Agent Architecture](#-multi-agent-architecture)
- [System Architecture](#-system-architecture)
- [Incident Investigation Workflow](#-incident-investigation-workflow)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Database](#-database)
- [Installation and Setup](#-installation-and-setup)
- [Environment Configuration](#-environment-configuration)
- [Testing](#-testing)
- [Future Enhancements](#-future-enhancements)
- [Learning Outcomes](#-learning-outcomes)
- [Contributors](#-contributors)

---

## 🔍 Overview

In modern software environments, applications frequently encounter incidents such as:

- Application crashes and unexpected failures.
- API errors and service unavailability.
- Database connection failures.
- High response times and performance issues.
- Unexpected application behaviour.
- Configuration and infrastructure-related problems.

Traditionally, investigating these incidents requires developers to manually examine logs, analyse errors, identify possible root causes, and determine appropriate recovery actions.

This process can be time-consuming and often requires significant technical experience.

**AI Incident Commander** aims to simplify this process through an AI-driven investigation workflow powered by multiple specialised agents.

Instead of relying on a single AI agent to perform every task, the system separates incident investigation into three specialised responsibilities:

1. Investigation Agent
2. Root Cause Agent
3. Recovery Agent

Each agent focuses on a particular stage of the investigation process and contributes to generating a structured incident analysis.

---

## 🎯 Problem Statement

Traditional incident investigation often involves several manual activities:

- Examining incident descriptions and available diagnostic information.
- Identifying relevant error symptoms.
- Analysing possible causes of failures.
- Searching for suitable troubleshooting approaches.
- Deciding which recovery actions should be considered.

These activities can increase investigation effort and make the troubleshooting process difficult to organise.

AI Incident Commander addresses this problem by introducing a specialised multi-agent architecture that assists developers throughout the incident investigation process.

---

## 💡 Why AI Incident Commander?

The project explores how Agentic AI can be applied to software operations and incident management.

Its primary motivation is to transform a conventional investigation process into a structured AI-assisted workflow.

The system aims to:

- Reduce repetitive manual investigation effort.
- Divide complex investigation tasks among specialised agents.
- Organise findings into meaningful outputs.
- Identify potential root causes.
- Suggest relevant recovery actions.
- Provide a foundation for intelligent incident management automation.

The system is designed as a decision-support platform. AI-generated findings and recovery recommendations should be reviewed by developers or administrators before taking operational action.

---

## 🎯 Project Objectives

1. Develop an AI-powered incident investigation platform.
2. Implement a multi-agent architecture using LangGraph.
3. Create specialised agents for investigation, root cause analysis and recovery recommendations.
4. Integrate a Python-based AI service with a Node.js backend.
5. Develop an interactive frontend for incident management.
6. Integrate PostgreSQL for persistent data storage.
7. Generate structured investigation results using Large Language Models.
8. Build a modular and extensible architecture for future automation capabilities.

---

## ✨ Key Features

### 1. Multi-Agent Incident Investigation
Uses specialised AI agents to divide the investigation process into manageable stages.

### 2. Investigation Agent
Examines incident information and available diagnostic details to identify symptoms and prepare investigation findings.

### 3. Root Cause Agent
Analyses the investigation findings to identify possible underlying causes of the reported incident.

### 4. Recovery Agent
Generates suggested troubleshooting steps and recovery recommendations based on the identified root cause.

### 5. LangGraph-Based Orchestration
Uses graph-based workflow orchestration to manage the execution and coordination of specialised agents.

### 6. Full-Stack Architecture
Separates the frontend, backend and AI processing layers to improve modularity and maintainability.

### 7. Persistent Data Storage
Uses PostgreSQL and Drizzle ORM for database operations and persistent application data.

---

## 🤖 Multi-Agent Architecture

The core intelligence of AI Incident Commander is based on three specialised AI agents.

### 1. Investigation Agent

**Responsibility:** Initial incident investigation.

The Investigation Agent receives incident information and examines the available details to understand the reported problem.

Its responsibilities include:

- Analysing incident descriptions.
- Examining available error information.
- Identifying relevant symptoms.
- Organising investigation observations.
- Preparing findings for the next agent.

**Output:** Structured investigation findings.

### 2. Root Cause Agent

**Responsibility:** Identifying potential underlying causes.

The Root Cause Agent processes the investigation findings and analyses possible reasons behind the incident.

Its responsibilities include:

- Examining investigation results.
- Analysing potential failure causes.
- Identifying likely root causes.
- Explaining possible reasons behind the incident.
- Preparing structured root cause findings.

**Output:** Potential root cause analysis.

### 3. Recovery Agent

**Responsibility:** Generating recovery recommendations.

The Recovery Agent uses the root cause findings to suggest possible solutions.

Its responsibilities include:

- Analysing identified root causes.
- Suggesting suitable troubleshooting steps.
- Generating possible corrective actions.
- Preparing recovery recommendations.
- Organising the final investigation output.

**Output:** Structured recovery recommendations.

### Agent Workflow

```mermaid
flowchart TD
    A[Software Incident] --> B[Investigation Agent]
    B --> C[Root Cause Agent]
    C --> D[Recovery Agent]
    D --> E[Recovery Recommendations]
    E --> F[Verification / Final Report]
```

The agents are orchestrated using LangGraph. Their exact state transitions and execution conditions are determined by the implemented graph workflow.

---

## 🏗️ System Architecture

AI Incident Commander follows a modular architecture consisting of three major application layers.

### 1. Frontend Layer

**Technologies:** React.js, Vite

The frontend provides the user interface through which users interact with the incident investigation system.

Responsibilities:

- Rendering the dashboard.
- Accepting incident information.
- Communicating with backend APIs.
- Displaying investigation results.
- Presenting root cause findings and recovery recommendations.

### 2. Backend Layer

**Technologies:** Node.js, Express.js, JavaScript

The backend acts as the central application layer between the frontend, AI service and database.

The backend follows a modular structure:

- Routes: Define API endpoints.
- Controllers: Handle incoming requests and responses.
- Services: Manage application-level business logic.
- AI Service Integration: Communicates with the Python-based AI service.
- Database Layer: Handles database operations through Drizzle ORM.

### 3. AI Service Layer

**Technologies:** Python, FastAPI, LangGraph

The AI service handles the agentic workflow and language model integration.

Responsibilities:

- Receiving AI processing requests.
- Managing LangGraph execution.
- Coordinating specialised AI agents.
- Integrating with language models.
- Returning structured investigation results.

### 4. Database Layer

**Technologies:** PostgreSQL, Drizzle ORM, Docker

PostgreSQL is used as the relational database, while Drizzle ORM provides the application-level database interaction.

Docker is used to run the database environment.

### Architecture Diagram

```mermaid
flowchart TD
    U[User] --> FE[React + Vite Frontend]

    FE --> BE[Node.js + Express Backend]

    BE --> R[Routes]
    R --> C[Controllers]
    C --> S[Services]

    S --> AI[Python FastAPI AI Service]

    AI --> LG[LangGraph Orchestration]

    LG --> IA[Investigation Agent]
    IA --> RCA[Root Cause Agent]
    RCA --> RA[Recovery Agent]

    RA --> OUT[Structured Results]

    OUT --> S
    S --> FE

    S <--> ORM[Drizzle ORM]
    ORM <--> DB[(PostgreSQL)]
```

---

## 🔄 Incident Investigation Workflow

The overall system follows five major stages.

| Stage | Description |
|---|---|
| Detect | Incident information is provided to the system. |
| Investigate | Investigation Agent examines the available information. |
| Identify Root Cause | Root Cause Agent analyses possible underlying problems. |
| Recommend Recovery | Recovery Agent generates suggested corrective actions. |
| Verify | Investigation and recovery outcomes can be reviewed and verified according to the supported implementation. |

### Detailed Execution Flow

1. The user provides incident information through the React frontend.
2. The frontend communicates with the Node.js and Express backend.
3. The backend processes the request through its application layers.
4. The backend communicates with the Python AI service.
5. LangGraph manages the multi-agent execution workflow.
6. The Investigation Agent analyses the incident.
7. The Root Cause Agent examines the investigation findings.
8. The Recovery Agent generates recovery recommendations.
9. The AI service returns the structured results.
10. The backend processes the response and communicates with the frontend.
11. Relevant application information is stored in PostgreSQL where persistence is implemented.

---

## 🛠️ Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Frontend | React.js | User interface development |
| Frontend Tooling | Vite | Development and build tooling |
| Backend Runtime | Node.js | Server-side JavaScript execution |
| Backend Framework | Express.js | API development |
| AI Development | Python | AI service implementation |
| AI API Framework | FastAPI | Python service endpoints |
| Agent Orchestration | LangGraph | Multi-agent workflow management |
| Language Models | OpenAI-compatible APIs | AI reasoning and response generation |
| Database | PostgreSQL | Relational data storage |
| ORM | Drizzle ORM | Database operations |
| Containerisation | Docker | Database environment |
| Version Control | Git and GitHub | Source code management |
| API Testing | Bruno | API request testing |

---

## 📂 Project Structure

The repository is organised into three major application components.

```text
AI-Incident-Commander/
│
├── ai-service/
│   ├── Python AI service
│   ├── FastAPI endpoints
│   ├── LangGraph workflow
│   ├── Agent implementations
│   └── Requirements
│
├── backend/
│   ├── Routes
│   ├── Controllers
│   ├── Services
│   ├── Database integration
│   ├── Drizzle ORM
│   └── API configuration
│
├── frontend/
│   ├── React components
│   ├── Pages
│   ├── Dashboard
│   ├── API integration
│   └── UI assets
│
├── bruno/
│   └── AI Incident Commander API/
│
├── docker-compose.yml
│
└── README.md
```

*Note: This is a high-level representation. Refer to the actual repository for the complete directory and file structure.*

---

## 🗄️ Database

AI Incident Commander uses PostgreSQL as its relational database.

**Database Technologies:**

- PostgreSQL
- Drizzle ORM
- Docker

Drizzle ORM is used to interact with PostgreSQL through application-level database operations.

The database layer is responsible for managing application data and supporting persistent storage.

The actual database schema, tables, relationships and migrations should be documented according to the Drizzle schema files included in the repository.

---

## ⚙️ Installation and Setup

### Prerequisites

Ensure the following tools are installed:

- Node.js and npm.
- Python.
- PostgreSQL or Docker.
- Git.
- A compatible LLM API key.

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL

cd AI-Incident-Commander
```

### 2. Configure Environment Variables

Create the required environment files for the frontend, backend and AI service.

Refer to the respective example environment files and application configuration.

Add the necessary database connection details and LLM API credentials.

Never commit actual API keys or passwords to GitHub.

### 3. Start the Database

Use the provided Docker Compose configuration.

```bash
docker compose up -d
```

### 4. Start the Backend

Navigate to the backend directory.

```bash
cd backend
npm install
```

Configure the environment variables and run the development script specified in `package.json`.

### 5. Start the AI Service

Navigate to the AI service directory.

```bash
cd ai-service
```

Create and activate a Python virtual environment.

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables and start the FastAPI application using the entry point and command specified in the project.

### 6. Start the Frontend

Navigate to the frontend directory.

```bash
cd frontend
npm install
```

Configure the backend API URL and start the Vite development server using the script defined in `package.json`.

**Note:** The exact ports, environment variable names, migration commands and startup scripts should be taken from the actual project configuration.

---

## 🧪 Testing

Bruno is used for API testing.

The repository contains an API testing collection under:

```text
bruno/AI Incident Commander API/
```

The collection can be used to organise and execute API requests during development.

Testing activities may include:

- API endpoint validation.
- Request and response verification.
- Backend integration testing.
- AI service communication testing.
- Database operation testing.
- Error handling.

Actual test coverage and results should be evaluated using the available Bruno collections and execution results.

---

## 🚀 Future Enhancements

AI Incident Commander provides a foundation for further development in AI-assisted incident management.

Potential future enhancements include:

### 1. Real-Time Monitoring Integration
Integrate monitoring tools such as Prometheus and Grafana to receive incident alerts automatically.

### 2. Automated Log Analysis
Introduce log ingestion and analysis capabilities to provide agents with relevant diagnostic information.

### 3. Advanced Multi-Agent System
Add specialised agents for security analysis, infrastructure investigation and performance monitoring.

### 4. Retrieval-Augmented Generation (RAG)
Integrate technical documentation, knowledge bases and previous incident resolutions to provide contextual information to AI agents.

### 5. Human-in-the-Loop Approval
Introduce approval mechanisms before performing sensitive recovery operations.

### 6. Automated Remediation
Extend the system to execute approved recovery actions with appropriate safety controls and rollback mechanisms.

### 7. GitHub Integration
Analyse code changes, commits and related development information to assist incident investigation.

### 8. Cloud Deployment
Deploy the application using cloud infrastructure for improved availability and scalability.

### 9. Enhanced Observability
Introduce agent execution monitoring, structured logging, audit trails and performance tracking.

### 10. Improved Incident Evaluation
Evaluate investigation quality, response latency and recovery recommendation usefulness using defined test datasets.

---

## 📚 Learning Outcomes

This project provided practical exposure to:

- Agentic AI and multi-agent systems.
- Python-based AI application development.
- Large Language Model integration.
- LangChain and LangGraph fundamentals.
- Graph-based AI workflow orchestration.
- React-based frontend development.
- Node.js and Express backend development.
- REST API communication.
- PostgreSQL and Drizzle ORM.
- Docker-based development environments.
- Modular software architecture.
- API testing using Bruno.
- Git and GitHub.

---

## 👨‍💻 Contributors

**Suraj Kumar**
- B.Tech – Information Technology
- Guru Nanak Dev Engineering College, Ludhiana

**Tanveer Singh Dhanjal**

### Training Supervisor

**Ms. Gitanjali Sharda**  
Assistant Professor  
Department of Information Technology  
Guru Nanak Dev Engineering College, Ludhiana

---

## 📌 Project Information

This project was developed as part of the Four Weeks Training (TR-103) in the domain of Agentic AI and Automation.

**Project:** AI Incident Commander  
**Domain:** Agentic AI and Automation  
**Institution:** Guru Nanak Dev Engineering College, Ludhiana

---

⭐ If you find this project interesting, feel free to explore the repository and its implementation.
