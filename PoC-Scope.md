# Proof of Concept (PoC) Scope

## 1. Purpose

The purpose of the CyberScout Proof of Concept (PoC) is to demonstrate the core system workflow: processing network traffic data, detecting potential anomalies, presenting results, assisting incident investigation through an AI Agent, and notifying an operator.

The PoC will use simulated traffic data rather than a live production network.

## 2. PoC Objectives

The PoC aims to demonstrate that CyberScout can:

- Load and validate traffic data from CSV files.
- Process traffic records in defined time windows.
- Calculate relevant traffic metrics.
- Identify unusual traffic patterns using an anomaly detection approach.
- Generate anomaly scores and explanations.
- Store and display detected events.
- Support basic incident investigation through an AI Agent.
- Send notifications through at least one external channel, such as Slack or Microsoft Teams.

## 3. PoC Functional Scope

### 3.1 Data Input

The prototype will use static CSV datasets containing simulated network or HTTP traffic records.

Possible fields include:

- Timestamp
- Source IP address
- Endpoint
- HTTP status code
- Request information
- Latency, if available

The exact dataset structure will be defined during implementation.

### 3.2 Data Processing

The system will:

1. Load CSV data.
2. Validate the input records.
3. Handle missing or invalid values.
4. Aggregate records into time windows, for example one-minute intervals.
5. Calculate traffic metrics such as:
   - Total requests
   - Requests per second (RPS)
   - Unique source IP addresses
   - Success Rate
   - Error Rate
   - Endpoint distribution

### 3.3 Anomaly Detection

The prototype will implement a basic anomaly detection mechanism.

The initial approach may use Isolation Forest from scikit-learn.

The detection component will:

- Analyze aggregated traffic metrics.
- Identify deviations from expected traffic behavior.
- Calculate an Anomaly Score.
- Provide an explanation based on contributing metrics.

The implementation will be evaluated using normal and simulated attack traffic.

### 3.4 Dashboard

The PoC dashboard will provide:

- An overview of detected anomalies.
- Basic traffic visualizations.
- Anomaly Score and relevant metrics.
- A list of detected incidents.
- Basic incident details and status.

### 3.5 AI Agent

The prototype will include a basic AI Agent interface.

The AI Agent will:

- Answer questions about detected incidents.
- Retrieve relevant processed traffic information through the backend.
- Summarize suspicious activity.
- Provide recommendations for further investigation.

The AI Agent will not have unrestricted access to the database and will not execute network changes.

### 3.6 Alerts and Notifications

The PoC will include an integration with at least one external notification channel: Slack or Microsoft Teams.

When a potential anomaly is detected, the system will send a notification containing:

- Event description
- Severity level
- Anomaly Score
- Short AI-generated summary, when available
- Link to the relevant dashboard view

Basic duplicate suppression will be considered for repeated notifications about the same ongoing anomaly.

## 4. PoC Data Flow

The planned processing workflow is:

1. CSV traffic data is loaded.
2. Input data is validated and preprocessed.
3. Records are aggregated into time windows.
4. Traffic metrics are calculated.
5. The anomaly detection component analyzes the metrics.
6. Detected anomalies and explanations are stored.
7. The dashboard displays the results.
8. The AI Agent can retrieve relevant information through the backend.
9. The notification component informs the operator about potential threats.

## 5. PoC Limitations

The initial prototype will not include:

- Live production network monitoring.
- Automatic IP blocking.
- Automatic rate limiting or firewall configuration.
- Full authentication and user management.
- Multi-server monitoring.
- Advanced attack classification.
- Fully autonomous incident response.

These capabilities may be considered in future development phases.

## 6. Expected PoC Demonstration

The prototype should demonstrate the following scenario:

1. Load a dataset containing normal traffic.
2. Process the traffic and establish a baseline.
3. Load or analyze a dataset containing simulated abnormal traffic.
4. Detect an unusual traffic pattern.
5. Display the anomaly and its contributing metrics in the dashboard.
6. Send an external notification.
7. Allow the operator to ask the AI Agent about the detected event.
8. Display an AI-generated summary and recommendations.

## 7. Expected Outcome

At the end of the PoC, CyberScout should demonstrate a basic but functional end-to-end workflow for traffic analysis, anomaly detection, incident visualization, AI-assisted investigation, and external notifications.