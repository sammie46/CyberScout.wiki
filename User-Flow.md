# User Flow

## 1. Introduction

This document describes the main user interactions with CyberScout and the expected workflow when monitoring network traffic and investigating potential security incidents.

The user flow illustrates how a user interacts with the application, from accessing the dashboard and loading traffic data to reviewing detected anomalies and investigating incidents.

The initial workflow is based on CSV data input. The same general workflow will be extended as the application evolves towards the MVP.

## 2. Main User Flow

The main CyberScout workflow consists of the following steps:

1. User opens the CyberScout application.
2. The system displays the main dashboard.
3. User uploads a CSV file containing network traffic or log data.
4. The system validates the uploaded data.
5. If the data is invalid, the system displays an error message and requests valid input.
6. If the data is valid, the system processes and aggregates the traffic records.
7. The system calculates traffic metrics.
8. The machine learning module analyzes the processed data.
9. The system determines whether an anomaly has been detected.
10. If no anomaly is detected, the results are displayed on the dashboard.
11. If a potential anomaly is detected, the system creates an alert.
12. The user receives a notification through the configured notification channel.
13. The user opens the relevant alert or incident in the dashboard.
14. The user reviews the incident details and related traffic metrics.
15. The user can ask the AI assistant to investigate the incident.
16. The AI assistant retrieves relevant information through the backend and provides an explanation and recommendations.
17. The user reviews the information and updates the incident status.
18. The incident information is stored for historical reference.

## 3. Detailed User Interaction

### 3.1. Accessing the Dashboard

The user opens CyberScout and accesses the main dashboard.

The dashboard provides an overview of traffic activity, active alerts, and relevant system information.

### 3.2. Uploading Traffic Data

The user uploads a CSV file containing network traffic or HTTP log records.

The system validates the file structure and checks whether the required data fields are available.

If validation fails, the system informs the user about the problem.

### 3.3. Traffic Analysis

After successful validation, the system processes the uploaded records and calculates traffic metrics.

The processed information is passed to the machine learning detection module for analysis.

### 3.4. Anomaly Detection

The detection module analyzes traffic behavior and identifies potential anomalies.

The system displays the detection results and relevant metrics.

If an anomaly is detected, the system generates an alert.

### 3.5. Alert and Notification

The user can review alerts through the dashboard.

In the MVP, the system will also send notifications through at least one external channel, such as Slack or Microsoft Teams.

The notification provides a summary of the detected event and a link to the relevant incident in CyberScout.

### 3.6. Incident Investigation

The user opens an incident to review its details.

Available information may include:

- Detection timestamp.
- Anomaly score.
- Relevant traffic metrics.
- Suspicious source IP addresses.
- Affected endpoints.
- Detection explanation.

### 3.7. AI-assisted Investigation

The user interacts with the AI assistant using natural language questions.

The assistant retrieves relevant information through the backend and provides explanations and recommendations based on the available system data.

The user remains responsible for reviewing the recommendations and deciding what actions to take.

### 3.8. Incident Status Management

After reviewing the incident, the user can update its status.

Available statuses:

- New
- Investigating
- Resolved
- False Positive

The system stores the updated incident information for future reference.

## 4. Alternative User Flows

### 4.1. Invalid Data

If the uploaded CSV file is invalid or does not contain the required fields:

1. The system detects the validation problem.
2. The system displays an informative error message.
3. The user corrects the input file.
4. The user uploads the corrected file again.

### 4.2. No Anomaly Detected

If the analysis does not identify an anomaly:

1. The system completes the analysis.
2. The results are displayed on the dashboard.
3. No security incident is created for that analysis.
4. The user can review the traffic statistics.

### 4.3. False Positive

If the user determines that a detected anomaly is not a real threat:

1. The user opens the relevant incident.
2. The user marks it as False Positive.
3. The system updates the incident status.
4. The feedback is stored for future model evaluation.

## 5. PoC and MVP User Flow

### PoC

The initial prototype will demonstrate the basic workflow:

- Upload CSV data.
- Validate and process records.
- Calculate traffic metrics.
- Detect potential anomalies.
- Display detection results.
- Demonstrate basic alert generation.

### MVP

The MVP will extend the workflow with:

- A functional monitoring dashboard.
- External alert notifications.
- Incident creation and status management.
- Historical incident records.
- AI-assisted incident investigation.
- Integrated user interaction between the main system components.

## 6. Expected Outcome

The user flow provides a clear overview of how users will interact with CyberScout.

It also serves as the basis for the user flow diagram and helps define the interactions that must be implemented during PoC and MVP development.