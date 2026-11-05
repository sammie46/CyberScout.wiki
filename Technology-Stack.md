# Technology Stack

## 1. Introduction

This document describes the proposed technologies, programming languages, libraries, frameworks, and development tools for CyberScout.

The technology stack is selected to support the development of the initial Proof of Concept (PoC) and allow the project to evolve into a functional Minimum Viable Product (MVP).

The proposed technologies may be adjusted.

## 2. Programming Languages

| Technology | Purpose |
|---|---|
| Python | Backend development, data processing, and machine learning |
| TypeScript | Frontend application development |
| SQL | Database queries and data management |

## 3. Backend Technologies

| Technology | Purpose |
|---|---|
| FastAPI | Backend API framework |
| Python | Application logic and integration between modules |
| Pandas | Data loading, validation, preprocessing, and aggregation |
| Pydantic | Data validation and API request/response schemas |

FastAPI will provide the API layer through which the frontend communicates with the backend services.

## 4. Machine Learning and Data Analysis

| Technology | Purpose |
|---|---|
| scikit-learn | Machine learning algorithms and model evaluation |
| Isolation Forest | Initial unsupervised anomaly detection approach |
| Pandas | Traffic data analysis and feature preparation |
| NumPy | Numerical operations and data manipulation |

The initial anomaly detection approach will focus on identifying unusual traffic patterns based on aggregated traffic metrics.

Isolation Forest will be evaluated as a candidate algorithm for the initial implementation.

## 5. Frontend Technologies

| Technology | Purpose |
|---|---|
| React | Building the user interface |
| TypeScript | Type-safe frontend development |
| Recharts | Traffic metrics and anomaly visualization |
| HTML and CSS | Application structure and styling |

The frontend will provide the monitoring dashboard, alert views, incident details, and AI assistant interface.

## 6. Database

| Technology | Purpose |
|---|---|
| SQLite | Lightweight database for the initial prototype |
| PostgreSQL | Possible database for the expanded MVP or later development |

The database will store traffic metrics, anomaly detection results, alerts, incidents, and historical information.

The final database choice will depend on the application architecture and implementation requirements.

## 7. AI Integration

| Technology | Purpose |
|---|---|
| Groq API or OpenAI API | Access to a Large Language Model (LLM) |
| Python | Integration of the AI service through the backend |

The AI assistant will use an LLM to interpret user questions and generate explanations and recommendations based on information retrieved from CyberScout.

The LLM is separate from the machine learning anomaly detection model. Anomaly detection will be implemented using a dedicated machine learning approach, such as Isolation Forest.

The AI assistant will access application information through controlled backend operations rather than direct database access.

## 8. Notifications and External Integrations

| Technology | Purpose |
|---|---|
| Slack API | Sending external security alerts |
| Microsoft Teams integration | Sending external security alerts |

## 9. Data Sources and Testing

| Resource | Purpose |
|---|---|
| CSV datasets | Input data for traffic analysis |
| Simulated traffic data | Testing normal and abnormal traffic scenarios |
| Labeled datasets | Evaluation of anomaly detection performance, when available |

The initial prototype will use static CSV files rather than live production network traffic.

## 10. Development and Testing Tools

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code repository and project documentation |
| Visual Studio Code | Development environment |
| Postman | Backend API testing |
| Jupyter Notebook | Data exploration and initial machine learning experiments |

## 11. Proposed Technology Stack by Development Phase

### 11.1. Proof of Concept (PoC)

The initial prototype may use:

- Python
- Pandas
- NumPy
- scikit-learn
- Isolation Forest
- CSV datasets
- A simple visualization or demonstration interface
- Jupyter Notebook or Visual Studio Code

The PoC may use a simplified Python-based interface if this allows faster validation of the main technical concepts.

### 11.2. Minimum Viable Product (MVP)

The functional application is expected to use:

- React and TypeScript for the frontend.
- Python and FastAPI for the backend.
- Pandas and NumPy for data processing.
- scikit-learn for machine learning.
- SQLite or PostgreSQL for data storage.
- An LLM API for the AI assistant.
- Slack or Microsoft Teams for external notifications.
- Git and GitHub for version control and project management.

## 12. Technology Selection Considerations

The final technology stack will be confirmed based on:

- Project requirements.
- Implementation complexity.
- Development time.
- Compatibility between components.
- Ease of testing and maintenance.
- Future extensibility.

The selected stack should allow the PoC to serve as a foundation for the MVP without requiring unnecessary reimplementation.