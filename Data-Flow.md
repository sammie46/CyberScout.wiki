# Data Flow

## 1. Introduction

This document describes how data moves through the CyberScout system, from the initial input to processing, anomaly detection, storage, and presentation to the user.

The data flow is designed to support the main system components and ensure that traffic information is processed in a structured and consistent way.

The initial implementation will use CSV files containing network traffic or HTTP log records. The same general processing pipeline will be extended as the application evolves into the MVP.

## 2. High-Level Data Flow

The main CyberScout data flow consists of the following stages:

1. Data Input
2. Data Validation
3. Data Preprocessing
4. Time-Window Aggregation
5. Feature Extraction
6. Machine Learning Analysis
7. Result Storage
8. Dashboard Visualization
9. Alert and Notification Generation
10. AI-assisted Incident Investigation

## 3. Data Input

The initial prototype will receive traffic data through CSV files uploaded by the user.

The input data may contain fields such as:

- Timestamp
- Source IP address
- Destination IP address
- Endpoint or requested URL
- HTTP status code
- Request information

The availability of individual fields will depend on the selected dataset.

## 4. Data Validation

Before processing, the system validates the input data.

Validation includes:

- Checking the file format.
- Checking whether required columns are available.
- Identifying missing values.
- Identifying invalid timestamps and values.
- Checking whether records can be processed.

If validation fails, the system reports the problem and prevents invalid data from continuing through the processing pipeline.

## 5. Data Preprocessing

After successful validation, the system prepares the data for analysis.

Preprocessing may include:

- Converting timestamps into a consistent format.
- Handling missing or invalid values.
- Normalizing relevant fields.
- Removing or handling duplicate records when appropriate.
- Preparing records for time-based aggregation.

## 6. Time-Window Aggregation

Traffic records are grouped into time windows, such as one-minute intervals.

This allows the system to analyze traffic behavior over time instead of evaluating each record independently.

The aggregation process calculates relevant metrics for each time window.

## 7. Feature Extraction

The system extracts traffic features used by the anomaly detection module.

Initial features may include:

- Total number of requests.
- Requests per second (RPS).
- Number of unique source IP addresses.
- HTTP status code distribution.
- Success rate.
- Error rate.
- Request distribution by endpoint.

These features provide a structured representation of traffic behavior for further analysis.

## 8. Machine Learning Analysis

The extracted features are passed to the machine learning module.

The module analyzes traffic patterns and identifies deviations from expected behavior.

The initial implementation may use Isolation Forest to identify unusual combinations of traffic metrics.

The detection results may include:

- Anomaly indicator.
- Anomaly score.
- Relevant traffic metrics.
- Information about the observed deviation.

A dynamic baseline may be used to compare current traffic behavior with historical patterns when sufficient data is available.

## 9. Result Storage

After analysis, the backend stores the relevant results in the database.

Stored information may include:

- Traffic metrics.
- Analysis timestamps.
- Anomaly detection results.
- Generated alerts.
- Incident information.
- Incident status changes.
- False positive feedback.

This information supports dashboard visualization, historical analysis, and incident investigation.

## 10. Dashboard Visualization

The frontend retrieves processed information through the backend API.

The dashboard displays:

- Traffic metrics.
- Traffic trends over time.
- Detected anomalies.
- Active alerts.
- Incident information.
- Historical records.

The user can access relevant information and investigate detected events.

## 11. Alert and Notification Flow

When the system identifies a potential anomaly, the backend generates an alert based on the detection result.

The alert information is passed to the notification service.

For the MVP, notifications will be delivered through at least one external channel, such as Slack or Microsoft Teams.

A notification may include:

- Event type.
- Severity.
- Detection timestamp.
- Anomaly score or validated confidence indicator.
- AI-generated summary, when available.
- Link to the relevant incident in the dashboard.

Basic duplicate suppression will help prevent repeated notifications for the same ongoing anomaly.

## 12. AI Assistant Data Flow

When a user asks the AI assistant to investigate an incident:

1. The user submits a natural language question through the frontend.
2. The request is sent to the backend.
3. The backend identifies the relevant information required for the investigation.
4. The backend retrieves authorized traffic metrics, logs, and incident information.
5. The relevant information is provided to the LLM service.
6. The LLM generates an explanation or recommendation based on the retrieved data.
7. The backend returns the response to the frontend.

The AI assistant does not have direct database access. All information retrieval is controlled by the backend.

## 13. PoC Data Flow

The initial PoC will implement a simplified data processing pipeline:

CSV Input → Data Validation → Preprocessing → Time-Window Aggregation → Feature Extraction → Anomaly Detection → Results Visualization

The PoC may also demonstrate basic alert generation and an initial AI-assisted explanation, depending on the implementation scope.

## 14. MVP Data Flow

The MVP will extend the initial pipeline with:

- Persistent storage of traffic metrics and detection results.
- Dashboard integration.
- Alert and external notification delivery.
- Incident creation and management.
- Historical data retrieval.
- AI-assisted incident investigation.
- False positive feedback storage.

## 15. Future Extensions

After the MVP, the data flow may be extended to support:

- Live network traffic collection.
- Multiple data sources and monitored servers.
- Advanced event correlation.
- More complex feature extraction.
- Automated reporting.
- Additional external integrations.