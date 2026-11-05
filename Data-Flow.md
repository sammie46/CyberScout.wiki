# Data Flow

## 1. Overview

This page describes how data moves through the CyberScout system, from CSV traffic data ingestion to anomaly detection, incident storage, dashboard visualization, AI-assisted investigation, and external notifications.

The initial PoC uses simulated traffic data instead of live production network traffic.

## 2. Data Input

The process starts with a CSV file containing simulated network or HTTP traffic records.

Possible fields include:

- Timestamp
- Source IP address
- Endpoint
- HTTP status code
- Request information
- Latency, if available

The dataset may contain normal traffic and simulated abnormal traffic.

## 3. Data Validation and Preprocessing

The CSV data is loaded by the backend and passed to the Data Processing Component.

The component performs:

- Input format validation.
- Column and data type checks.
- Missing value handling.
- Invalid record detection.
- Data cleaning and preprocessing.

Invalid records are handled according to the defined validation rules.

## 4. Traffic Aggregation and Feature Extraction

After preprocessing, traffic records are grouped into defined time windows, for example one-minute intervals.

The system calculates relevant features:

- Total requests
- Requests per second (RPS)
- Number of unique source IP addresses
- HTTP status code distribution
- Success Rate
- Error Rate
- Endpoint distribution
- Average latency, when available

These aggregated metrics form the input for the anomaly detection component.

## 5. Dynamic Baseline and Anomaly Detection

The processed metrics are analyzed by the Machine Learning Detection Component.

The system compares traffic behavior with an expected baseline.

The initial approach may use Isolation Forest from scikit-learn to identify unusual patterns.

The detection component produces:

- Anomaly indicator
- Anomaly Score
- Relevant contributing metrics
- Detection timestamp

A dynamic baseline may account for recurring hourly or daily traffic patterns when sufficient historical data is available.

A traffic increase alone does not automatically mean a DDoS attack.

## 6. Result Storage

The backend receives the analysis results and stores relevant information in the database.

Stored information may include:

- Traffic metrics
- Anomaly detection results
- Incident details
- Severity level
- Incident status
- False Positive feedback
- Processing history

## 7. Dashboard Visualization

The frontend retrieves processed information through the backend API.

The dashboard displays:

- Traffic trends
- Request volume
- Error metrics
- Active alerts
- Detected incidents
- Anomaly Scores
- Relevant incident details

## 8. Notification Flow

When a potential anomaly is detected, the backend triggers the Notification Service.

The service sends an alert through the configured external channel, such as Slack or Microsoft Teams.

The notification includes:

- Event description
- Severity level
- Anomaly Score
- AI-generated summary, when available
- Link to investigate the event in the dashboard

Basic duplicate suppression is used for repeated notifications about the same ongoing anomaly.

## 9. AI Agent Data Flow

When an operator asks a question through the AI chat:

1. The frontend sends the question to the backend.
2. The backend identifies the relevant information required.
3. The backend retrieves permitted data from the database.
4. Relevant context is provided to the LLM API.
5. The AI Agent generates a response based on the supplied information.
6. The backend returns the response to the frontend.
7. The dashboard displays the result to the operator.

The AI Agent does not have unrestricted direct database access.

## 10. False Positive Feedback Flow

When an operator marks an incident as False Positive:

1. The frontend sends the status update to the backend.
2. The backend updates the incident record.
3. The feedback is stored in the database.
4. The labeled information can be used for future model evaluation and controlled improvement.

The model is not automatically retrained after every individual feedback action.

## 11. End-to-End Data Flow Summary

The main processing sequence is:

CSV Dataset → Data Validation → Preprocessing → Time-Window Aggregation → Feature Extraction → Dynamic Baseline and ML Detection → Result Storage → Dashboard Visualization and Notifications.

The AI Agent retrieves relevant stored information through controlled backend access when an operator requests an investigation.

## 12. Data Flow Status

**Status:** Proposed data flow for the initial Proof of Concept.

The exact dataset format, feature selection, and processing implementation will be confirmed during development.