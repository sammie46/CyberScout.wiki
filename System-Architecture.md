# System Architecture

## 1. Overview

CyberScout is designed as a modular application consisting of a frontend dashboard, backend API, data processing component, Machine Learning detection component, AI Agent integration, notification service, and database.

The initial Proof of Concept (PoC) will use simulated network traffic data provided through CSV files.

The architecture separates data processing, anomaly detection, AI-assisted investigation, and user interaction into distinct components.

## 2. High-Level Architecture

The proposed architecture consists of the following components:

1. Frontend Dashboard
2. Backend API
3. Data Processing Component
4. Machine Learning Detection Component
5. AI Agent Integration
6. Notification Service
7. Database
8. CSV Dataset

## 3. Architecture Components

### 3.1 Frontend Dashboard

**Proposed technologies:**
- React
- TypeScript
- Recharts

**Responsibilities:**
- Display traffic metrics and visualizations.
- Display active alerts and incidents.
- Provide incident details.
- Allow operators to update incident statuses.
- Provide an interface for interacting with the AI Agent.
- Display data processing information.

### 3.2 Backend API

**Proposed technology:**
- Python
- FastAPI

**Responsibilities:**
- Provide API endpoints for frontend communication.
- Coordinate data processing and anomaly detection.
- Retrieve and store system information.
- Provide controlled access to data for the AI Agent.
- Trigger alert and notification workflows.

The backend acts as the central communication layer between the frontend and the internal system components.

### 3.3 Data Processing Component

**Proposed technology:**
- Python
- Pandas

**Responsibilities:**
- Load CSV traffic datasets.
- Validate incoming records.
- Handle missing or invalid values.
- Aggregate traffic records into time windows.
- Calculate traffic metrics.
- Prepare structured data for anomaly detection.

### 3.4 Machine Learning Detection Component

**Proposed technologies:**
- Python
- scikit-learn
- Isolation Forest

**Responsibilities:**
- Analyze aggregated traffic metrics.
- Identify unusual traffic patterns.
- Calculate an Anomaly Score.
- Provide information about metrics contributing to detected anomalies.
- Support evaluation using labeled normal and simulated attack datasets.

Isolation Forest is a proposed initial algorithm for anomaly detection. Its suitability will be evaluated using the available test data.

### 3.5 AI Agent Integration

**Proposed technologies:**
- Python
- LLM API, such as Groq API or OpenAI API

**Responsibilities:**
- Accept natural-language questions from operators.
- Interpret incident investigation requests.
- Retrieve relevant information through controlled backend functions.
- Summarize incidents and historical information.
- Generate recommendations based on available system data.

The AI Agent will not have unrestricted direct database access. The backend will control which information can be retrieved and provided to the AI model.

The AI Agent will provide recommendations only and will not execute network configuration changes in the MVP.

### 3.6 Notification Service

**Proposed technologies:**
- Python
- Slack API or Microsoft Teams integration

**Responsibilities:**
- Receive notification events from the backend.
- Format incident notifications.
- Send notifications to the configured external channel.
- Include severity, event description, Anomaly Score, and a link to investigate the incident.
- Support basic duplicate suppression.

At least one external notification channel will be implemented in the MVP.

### 3.7 Database

**Proposed technology:**
- SQLite for the initial PoC
- PostgreSQL as a possible future option

**Responsibilities:**
- Store traffic analysis results.
- Store detected anomalies and incidents.
- Store incident statuses and history.
- Store False Positive feedback.
- Store notification and processing records.
- Maintain relevant action history.

### 3.8 CSV Dataset

**Input format:**
- CSV files containing simulated traffic records.

**Responsibilities:**
- Provide input data for the PoC.
- Represent normal and simulated abnormal traffic.
- Support testing and evaluation of the anomaly detection component.

## 4. Component Communication

The components communicate through the following workflow:

1. The operator uploads a CSV file through the frontend.
2. The frontend sends the file to the Backend API.
3. The backend forwards the data to the Data Processing Component.
4. The processed and aggregated metrics are passed to the ML Detection Component.
5. The detection results are returned to the backend.
6. The backend stores analysis results and detected incidents in the database.
7. The Notification Service sends an alert through Slack or Microsoft Teams when a potential threat is detected.
8. The frontend retrieves and displays traffic metrics and incidents.
9. When an operator asks a question, the backend retrieves relevant information and provides it to the AI Agent.
10. The AI Agent returns a data-grounded summary or recommendation to the frontend.

## 5. Proposed Technology Stack

| Component | Proposed Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Data Processing | Pandas |
| Machine Learning | scikit-learn |
| Initial ML Algorithm | Isolation Forest |
| AI Integration | Groq API or OpenAI API |
| Frontend | React, TypeScript |
| Data Visualization | Recharts |
| Database | SQLite |
| External Notifications | Slack API or Microsoft Teams |
| Version Control | Git, GitHub |
| API Testing | Postman |

## 6. Security and Design Considerations

- The AI Agent accesses system information only through controlled backend functions.
- The MVP does not perform automatic IP blocking or network configuration changes.
- Input data should be validated before processing.
- API endpoints should validate incoming requests.
- Relevant incidents and operator actions should be traceable.
- System components should remain modular to support future extensions.

## 7. Future Architecture Extensions

The architecture may later be extended to support:

- Live network traffic collection.
- PostgreSQL database.
- Multiple monitored servers.
- Advanced anomaly detection models.
- User authentication and role-based access control.
- Automated incident response.
- Additional notification channels.
- Advanced event correlation and root cause analysis.

## 8. Architecture Status

**Status:** Proposed architecture for the initial Proof of Concept.

The technology choices and component boundaries will be reviewed and confirmed before implementation.