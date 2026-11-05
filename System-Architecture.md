# System Architecture

## 1. Introduction

The CyberScout architecture defines the main system components, their responsibilities, and the communication between them.

The system follows a modular architecture in which data processing, machine learning detection, backend services, user interface, AI-assisted investigation, and notification services are separated into logical components.

The architecture will initially be implemented as a Proof of Concept and progressively extended into a functional Minimum Viable Product (MVP).

## 2. High-Level Architecture

CyberScout consists of the following main components:

1. Frontend – user interface and dashboard.
2. Backend API – central communication layer and application logic.
3. Data Processing Module – input validation, preprocessing, and traffic metric calculation.
4. Machine Learning Module – anomaly detection and scoring.
5. Database – storage of traffic metrics, alerts, incidents, and historical information.
6. AI Assistant – AI-powered incident investigation and explanations.
7. Notification Service – delivery of alerts through external channels.

## 3. Architecture Components

### 3.1. Frontend

**Proposed technologies:** React and TypeScript.

The frontend provides the user interface through which users interact with CyberScout.

Main responsibilities:

- Display the monitoring dashboard.
- Visualize traffic metrics and detected anomalies.
- Display alerts and incident information.
- Provide incident investigation views.
- Provide the AI assistant chat interface.
- Allow users to review and update incident statuses.

### 3.2. Backend API

**Proposed technology:** Python with FastAPI.

The backend acts as the central communication layer between the frontend and the internal system components.

Main responsibilities:

- Expose API endpoints to the frontend.
- Handle CSV file uploads.
- Coordinate data processing and anomaly detection.
- Retrieve and store application data.
- Manage alerts and incidents.
- Provide controlled access to system information for the AI assistant.
- Coordinate external notification requests.

The backend is responsible for enforcing application logic and controlling access to stored data.

### 3.3. Data Processing Module

**Proposed technology:** Python with Pandas.

This module is responsible for preparing traffic data for analysis.

Main responsibilities:

- Load and validate traffic records.
- Handle missing or invalid values.
- Convert and normalize timestamps.
- Aggregate records into time windows.
- Calculate traffic metrics and machine learning features.

### 3.4. Machine Learning Module

**Proposed technologies:** Python and scikit-learn.

The machine learning module analyzes processed traffic metrics and identifies unusual patterns.

The initial approach may use Isolation Forest for anomaly detection.

Main responsibilities:

- Analyze aggregated traffic features.
- Identify deviations from expected traffic behavior.
- Generate anomaly scores.
- Provide detection results to the backend.

Isolation Forest provides anomaly detection results, not a calibrated probability that an event is a DDoS attack. Any confidence indicator will require a separate validation and calibration approach.

### 3.5. Database

**Proposed technology:** SQLite for the initial prototype, with PostgreSQL as a possible option for later development.

The database stores information required by the application.

Expected data includes:

- Traffic metrics.
- Analysis results.
- Detected anomalies.
- Alerts and incidents.
- Incident status changes.
- Historical records.
- False positive feedback.
- Relevant system activity.

### 3.6. AI Assistant

**Proposed technology:** An LLM API, such as Groq or OpenAI, integrated through the backend.

The AI assistant supports users during incident investigation.

Main responsibilities:

- Interpret natural language questions.
- Retrieve relevant information through backend-controlled functions.
- Summarize detected anomalies and incidents.
- Explain relevant traffic metrics.
- Provide recommendations based on available system data.

The AI assistant will not have direct database access. All information retrieval will be performed through controlled backend operations.

### 3.7. Notification Service

**Proposed integrations:** Slack API or Microsoft Teams.

The notification service delivers alerts when potentially suspicious activity is detected.

Main responsibilities:

- Receive alert information from the backend.
- Format notification messages.
- Send notifications through the configured external channel.
- Include a link to the relevant incident in the dashboard.


## 4. Component Communication

The main communication flow is:

1. The user uploads a CSV file through the frontend.
2. The frontend sends the file to the backend API.
3. The backend forwards the data to the processing module.
4. The processing module validates and aggregates the records.
5. The processed features are passed to the machine learning module.
6. The machine learning module returns anomaly detection results.
7. The backend stores the relevant results in the database.
8. The frontend retrieves and displays traffic metrics and alerts.
9. When an alert is generated, the backend sends the relevant information to the notification service.
10. When the user requests an investigation, the AI assistant retrieves relevant information through controlled backend operations.
11. The AI service generates an explanation or recommendation based on the retrieved information.
12. The backend returns the response to the frontend.

## 5. PoC Architecture

The initial PoC will use a simplified version of the proposed architecture.

Expected components:

- CSV file input.
- Python-based data processing.
- Basic machine learning anomaly detection.
- Simple results visualization.
- Basic alert generation.
- Optional initial AI integration.

The PoC may use a simplified interface or a Python-based demonstration environment if this allows faster validation of the technical approach.

The selected implementation should provide a foundation that can be extended into the MVP.

## 6. MVP Architecture

The MVP will integrate the main components into a functional application.

Expected components:

- React and TypeScript frontend.
- FastAPI backend.
- Data processing module.
- Machine learning detection module.
- Persistent database.
- AI assistant integrated through the backend.
- External notification integration with Slack or Microsoft Teams.
- Dashboard and incident management functionality.

## 7. Architecture Principles

The CyberScout architecture will follow these principles:

- **Modularity:** Each major component should have a clearly defined responsibility.
- **Separation of concerns:** User interface, business logic, data processing, and machine learning should remain logically separated.
- **Controlled data access:** The AI assistant should retrieve information through backend-controlled operations.
- **Extensibility:** The architecture should allow additional features and integrations.
- **Traceability:** Important system operations and incident changes should be recorded.
- **Maintainability:** Components should be structured to support independent development and testing.

## 8. Future Architectural Extensions

After the MVP, the architecture may be extended to support:

- Live network traffic collection.
- Multiple monitored servers.
- Advanced machine learning models.
- Event correlation and root cause analysis.
- Automated incident response.
- User authentication and role-based access control.
- Additional notification and external service integrations.