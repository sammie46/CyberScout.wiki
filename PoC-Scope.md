# PoC Scope

## 1. Introduction

The Proof of Concept (PoC) represents the initial development stage of CyberScout.

Its purpose is to validate the core technical approach and demonstrate that the main system components can work together to analyze network traffic and identify potentially abnormal activity.

The PoC will serve as the technical foundation for the functional CyberScout MVP, which is the main development goal for the end of the mentorship program.

## 2. PoC Objectives

The main objectives of the PoC are:

- Demonstrate network traffic data loading and processing.
- Validate the calculation of basic traffic metrics.
- Implement an initial machine learning-based anomaly detection mechanism.
- Demonstrate the identification of unusual traffic patterns.
- Display analysis results in a simple visual interface.
- Demonstrate the basic workflow from data input to anomaly detection.
- Explore the integration of an AI-powered assistant for explaining detected anomalies.
- Demonstrate how the application can generate an alert when an anomaly is detected.

## 3. PoC Scope

### 3.1. Data Input

The prototype will use CSV files containing network traffic or HTTP log records.

The input data should contain relevant fields where available, such as:

- Timestamp
- Source IP address
- Destination IP address
- Endpoint or requested URL
- HTTP status code
- Request information

The prototype will support static datasets and simulated traffic scenarios rather than live production network monitoring.

### 3.2. Data Processing

The prototype will:

- Load data from CSV files.
- Validate the input structure and required fields.
- Handle missing or invalid values where possible.
- Convert timestamps into a consistent format.
- Organize records into time windows.
- Calculate basic traffic metrics.

Initial metrics may include:

- Total number of requests.
- Requests per second (RPS).
- Number of unique source IP addresses.
- Distribution of HTTP status codes.
- Success rate and error rate.
- Request distribution by endpoint.

### 3.3. Anomaly Detection

The prototype will demonstrate a basic machine learning-based anomaly detection approach.

The initial implementation will focus on:

- Identifying significant traffic spikes.
- Detecting unusual changes in traffic metrics.
- Comparing observed traffic with an expected baseline.
- Generating an anomaly score.
- Displaying the metrics that contributed to the detection.

An algorithm such as Isolation Forest may be evaluated for the initial implementation.

The PoC will demonstrate anomaly detection, not guarantee the identification of every real-world DDoS attack.

### 3.4. Results Visualization

The prototype will provide a simple visual representation of the analysis results.

It should display:

- Basic traffic statistics.
- Traffic changes over time.
- Detected anomalies.
- Relevant metrics associated with each anomaly.

The purpose is to demonstrate that the analysis results can be presented in an understandable way.

### 3.5. Initial Alert Demonstration

The prototype will demonstrate the generation of an alert when a potential anomaly is detected.

The alert may include:

- Detected event type.
- Detection timestamp.
- Anomaly score.
- Relevant traffic metrics.

This stage will validate the basic alert workflow. The full external notification integration with Slack or Microsoft Teams is part of the MVP requirements.

### 3.6. Initial AI Assistant Demonstration

If time and the selected implementation approach allow, the PoC will demonstrate an initial AI-assisted explanation of a detected anomaly.

The AI component should receive relevant information through the application backend and provide an explanation based on the available analysis results.

The AI assistant will not independently determine whether an attack has occurred.

## 4. PoC Data and Testing Scenarios

The prototype will use datasets representing different traffic conditions.

The initial testing scenarios will include:

- Normal traffic with relatively stable activity.
- Increased traffic volume.
- Simulated traffic spikes.
- Traffic containing unusual request patterns.

Where labeled datasets are available, they may be used to evaluate the detection results.

Normal and simulated attack data should be kept separate from the evaluation data when testing model performance.

## 5. PoC Workflow

The expected prototype workflow is:

1. Load a CSV file containing traffic records.
2. Validate and preprocess the input data.
3. Aggregate traffic records into time windows.
4. Calculate relevant traffic metrics.
5. Apply the anomaly detection mechanism.
6. Generate anomaly scores and detection information.
7. Display the results in a simple interface.
8. Demonstrate alert generation for detected anomalies.
9. Optionally provide an AI-generated explanation based on the processed results.

## 6. PoC Deliverables

The expected PoC deliverables are:

- A working initial prototype.
- A sample traffic dataset.
- A basic data processing pipeline.
- An initial anomaly detection implementation.
- A simple visualization of traffic and detection results.
- A demonstration of the main prototype workflow.
- Initial technical documentation describing the implementation.

## 7. Out of Scope for the PoC

The following capabilities are not required at the PoC stage:

- Live production network traffic monitoring.
- Automatic blocking of suspicious IP addresses.
- Full incident management functionality.
- Advanced machine learning and model retraining.
- Complete AI-powered investigation capabilities.
- Full user authentication and role management.
- Multi-server monitoring.
- Advanced reporting and integrations.

These capabilities may be implemented as part of the MVP or considered for future development.

## 8. Relationship Between PoC and MVP

The PoC is not a separate throwaway project. Its purpose is to establish and validate the technical foundation that will be extended during MVP development.

The MVP will integrate and expand the validated components into a functional CyberScout application, including the dashboard, incident management, AI assistant, and integration with at least one external notification channel, such as Slack or Microsoft Teams.