# User Flow

## 1. Overview

This page describes the expected interaction between a CyberScout operator and the system.

The main user flow covers traffic data processing, anomaly detection, alert generation, incident investigation, and incident resolution.

## 2. Main User Flow

### Step 1: Access the Dashboard

The operator opens the CyberScout dashboard.

The dashboard displays:
- Active alerts
- Traffic overview
- Recent incidents
- Key monitoring metrics

### Step 2: Load Traffic Data

The system receives traffic data from a CSV file.

The operator initiates the data import process.

The system validates and processes the uploaded data.

### Step 3: Analyze Traffic

The system aggregates traffic records into defined time windows and calculates relevant metrics.

The Machine Learning Detection component analyzes the aggregated data and identifies potential anomalies.

### Step 4: Detect an Anomaly

If unusual traffic behavior is detected, the system creates a potential security event.

The event includes:
- Anomaly Score
- Severity level
- Relevant traffic metrics
- Contributing factors

### Step 5: Notify the Operator

The system sends a notification through the configured external channel, such as Slack or Microsoft Teams.

The notification contains a short event description and a link to investigate the event in the dashboard.

### Step 6: Investigate the Incident

The operator opens the incident details from the dashboard.

The operator can review:
- Suspicious IP addresses
- Request frequency
- Affected endpoints
- Traffic metric changes
- Anomaly explanation

### Step 7: Use the AI Agent

The operator opens the AI chat and asks questions about the incident.

The AI Agent retrieves relevant information through the backend and provides:
- Incident summaries
- Historical context
- Analysis of suspicious activity
- Recommendations for further investigation

### Step 8: Update Incident Status

After reviewing the available information, the operator updates the incident status.

Possible statuses:
- New
- Investigating
- Resolved
- False Positive

The system stores the updated status and relevant activity history.

## 3. Alternative Flows

### 3.1 No Anomaly Detected

If no unusual behavior is detected, the system stores the analysis results and updates the dashboard without generating a security incident notification.

### 3.2 False Positive

If the operator determines that an event is not a real threat, the operator marks it as False Positive.

The feedback is stored for future model evaluation and controlled improvement.

### 3.3 Data Validation Error

If the uploaded CSV file contains invalid or incomplete data, the system reports the processing error to the operator.

## 4. User Flow Summary

The main interaction can be summarized as:

1. Operator opens the dashboard.
2. Operator loads traffic data.
3. System validates and processes the data.
4. ML component analyzes traffic.
5. System detects a potential anomaly.
6. System creates an incident and sends a notification.
7. Operator investigates the incident.
8. Operator uses the AI Agent for additional analysis.
9. Operator updates the incident status.

## 5. User Role

The initial MVP focuses on a single primary user role:

**Admin / Operator**

The user can:
- Access the dashboard.
- Import traffic data.
- Review traffic metrics.
- Investigate incidents.
- Interact with the AI Agent.
- Update incident statuses.
- Provide False Positive feedback.

Full authentication and role-based access control are outside the initial MVP scope.