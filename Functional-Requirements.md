# Functional Requirements

## 1. Introduction

This document describes the functional requirements of CyberScout, an intelligent network traffic monitoring and anomaly detection system.

The requirements define the main capabilities of the application and are organized according to the planned development phases:

- Proof of Concept (PoC)
- Minimum Viable Product (MVP)
- Future Development

## 2. Network Traffic Data Processing

### 2.1. PoC Requirements

- The system shall load network traffic data from CSV files.
- The system shall validate the input data before processing.
- The system shall identify missing or invalid values.
- The system shall process traffic records and organize them into time windows.
- The system shall calculate basic traffic metrics.

### 2.2. MVP Requirements

- The system shall process uploaded traffic datasets.
- The system shall calculate and store traffic statistics.
- The system shall monitor data processing status.
- The system shall maintain historical traffic information for analysis.

## 3. Machine Learning and Anomaly Detection

### 3.1. PoC Requirements

- The system shall analyze traffic metrics to identify unusual patterns.
- The system shall detect significant traffic spikes.
- The system shall demonstrate basic anomaly detection using a machine learning algorithm.
- The system shall display detected anomalies and their relevant metrics.

### 3.2. MVP Requirements

- The system shall detect potential DDoS attacks and other abnormal traffic patterns.
- The system shall monitor total requests, requests per second (RPS), unique IP addresses, HTTP status codes, and endpoint distribution.
- The system shall monitor success rate and error rate.
- The system shall calculate an anomaly score indicating the degree of deviation from expected traffic behavior.
- The system shall provide information about the metrics contributing to an anomaly.
- The system shall use a dynamic baseline to account for changes in normal traffic patterns.
- The system shall support analysis across configurable time windows.
- The system shall store user feedback about false positive detections for future model evaluation.

### 3.3. Model Evaluation

When labeled validation data is available, the system shall support evaluation using:

- Precision
- Recall
- F1-Score
- False Positive Rate
- Detection Latency

A confidence indicator shall only be displayed if a suitable validation and calibration methodology is implemented.

## 4. Dashboard and Traffic Visualization

### 4.1. PoC Requirements

- The system shall display basic traffic statistics.
- The system shall visualize detected anomalies.
- The system shall provide a simple overview of the analysis results.

### 4.2. MVP Requirements

- The dashboard shall display active alerts ordered by severity or priority.
- The system shall visualize traffic, requests, and errors over time.
- The dashboard shall provide time filters such as 24 hours, 7 days, and 30 days.
- The system shall display an activity heatmap by day and hour.
- The dashboard shall display relevant network traffic metrics.
- The user shall be able to access detailed information about detected incidents.

## 5. Alert and Notification Management

### 5.1. PoC Requirements

- The prototype shall demonstrate alert generation when an anomaly is detected.
- The prototype may use a basic notification mechanism to demonstrate the alert workflow.

### 5.2. MVP Requirements

- The system shall automatically generate alerts for detected potential threats and abnormal events.
- The system shall support the severity levels Critical, High, Medium, and Low.
- Alerts shall include the event type, severity, anomaly score or validated confidence indicator, and an AI-generated summary when available.
- The system shall support external notifications through Slack or Microsoft Teams.
- Integration with at least one external notification channel, such as Slack or Microsoft Teams.
- Notifications shall include an option to open the relevant incident in the dashboard.
- The system shall provide basic duplicate suppression for repeated notifications related to the same ongoing anomaly.

## 6. Incident Management

### 6.1. MVP Requirements

- The system shall create incident records based on detected anomalies.
- The user shall be able to view incident details.
- The system shall support the following incident statuses:
  - New
  - Investigating
  - Resolved
  - False Positive
- The system shall maintain incident history.
- Incident details shall include relevant traffic metrics, suspicious IP addresses, affected endpoints, and detection information.
- The system shall display the top five suspicious or most active IP addresses when the available data supports this analysis.
- The system shall provide an AI-generated incident summary and recommendations when available.

## 7. AI-powered Assistant

### 7.1. PoC Requirements

- The prototype shall demonstrate an initial AI-assisted explanation of detected anomalies.
- The AI component shall retrieve information through the application backend.

### 7.2. MVP Requirements

- The system shall provide a natural language chat interface.
- The AI assistant shall help users investigate detected incidents.
- The assistant shall retrieve relevant traffic metrics, logs, IP addresses, endpoints, and incident information through controlled backend access.
- The assistant shall provide explanations and recommendations based on available system data.
- The assistant shall support historical incident lookups.
- The assistant shall provide proactive insights when relevant information is available.
- The assistant shall remain focused on CyberScout functionality, network traffic, anomalies, and security incidents.
- The assistant shall not present unsupported assumptions as confirmed facts.
- Recommended actions, such as inspecting an IP address or applying rate limiting, shall be suggestions only. Automatic network changes are outside the MVP scope.

## 8. False Positive Feedback

### MVP Requirements

- The user shall be able to mark a detected anomaly as a false positive.
- The system shall store this feedback as labeled information.
- The collected feedback shall be available for future model evaluation and controlled model improvement.
- The model shall not be automatically retrained immediately after every feedback submission.

## 9. System Administration and Processing Monitoring

### MVP Requirements

- The system shall provide a basic administrator profile interface.
- Full authentication and role-based access control are outside the MVP scope.
- The system shall display data processing information, including the number of loaded and processed records, the last successful import, and processing errors.
- The system shall maintain records of relevant system actions.

## 10. Non-Functional Requirements

The system should satisfy the following non-functional requirements:

- **Performance:** Traffic data processing and dashboard operations should complete within reasonable time limits.
- **Reliability:** The system should handle invalid input data and processing errors without unexpected failure.
- **Security:** Access to system data and external integrations should be handled securely.
- **Modularity:** System components should be organized so they can be developed and maintained independently.
- **Traceability:** Relevant incidents, alerts, and system actions should be recorded.
- **Scalability:** The architecture should allow future expansion to larger datasets and additional monitoring capabilities.

## 11. Future Development

The following capabilities are not mandatory for the MVP and may be considered after the mentorship program:

- Jira integration.
- Internal notification center.
- Advanced incident investigation and reporting.
- PDF and CSV report export.
- Advanced machine learning models.
- Root Cause Analysis (RCA).
- Event correlation.
- Automated incident response.
- Multi-server monitoring.
- Network topology visualization.
- User management and role-based access control.
- Advanced session security and audit capabilities.

## 12. Scope Limitations

The initial development will focus on CSV-based traffic data and simulated scenarios rather than production network monitoring.

The MVP will provide detection, visualization, notifications, and investigation support. It will not automatically block IP addresses or modify network configurations.

Network metrics such as packet loss will only be included if an appropriate data source is available.