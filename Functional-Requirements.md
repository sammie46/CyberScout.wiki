# Functional Requirements

This page describes the main functional requirements of CyberScout for the initial MVP.

## 1. Machine Learning Detection

The system shall analyze network traffic data and identify potential anomalies.

### 1.1 Traffic Monitoring Metrics

The system shall monitor:

- Total number of requests
- Number of unique source IP addresses
- HTTP status codes
- Requests per second (RPS)
- Endpoint distribution
- Success Rate
- Error Rate
- Latency, when available in the dataset
- Inbound and outbound traffic, when suitable data is available

### 1.2 Anomaly Detection

The system shall:

- Detect unusual traffic spikes.
- Analyze traffic in defined time windows (e.g. one-minute intervals).
- Compare current traffic with a dynamic baseline.
- Calculate an Anomaly Score representing the degree of deviation from expected behavior.
- Provide an explanation of the metrics contributing to a detected anomaly.

A Confidence Score shall only be displayed if a suitable validation and calibration methodology is implemented.

### 1.3 Feedback and Model Evaluation

The system shall allow users to mark detected events as False Positive.

This feedback shall be stored for future model evaluation and controlled model improvement.

Model performance shall be evaluated using appropriate metrics when labeled test data is available:

- Precision
- Recall
- F1-Score
- False Positive Rate
- Detection Latency

## 2. AI Agent

The system shall provide an AI-powered conversational interface.

The AI Agent shall:

- Accept natural-language questions.
- Retrieve relevant information from processed and stored CyberScout data through controlled backend access.
- Assist with incident investigation.
- Analyze suspicious IP addresses, endpoints, traffic metrics, and time intervals.
- Retrieve historical incident information.
- Provide proactive insights based on available data.
- Recommend possible actions, such as inspecting suspicious IPs or applying rate limiting.

The AI Agent shall not execute automatic network configuration changes in the MVP.

Its responses shall be limited to the CyberScout domain and grounded in available system data.

## 3. Alerts and Notifications

The system shall generate alerts when potential threats or significant anomalies are detected.

Notifications shall include:

- Event or problem type
- Severity level
- Anomaly Score or validated Confidence Indicator
- AI-generated summary
- Link to investigate the event in the dashboard

The system shall support the following severity levels:

- Critical
- High
- Medium
- Low

The MVP shall include integration with at least one external notification channel, such as Slack or Microsoft Teams.

Basic duplicate suppression shall prevent repeated notifications for the same ongoing anomaly.

## 4. Dashboard and Incident Management

The system shall provide a dashboard for monitoring traffic and managing incidents.

### 4.1 Dashboard Overview

The dashboard shall display:

- Active alerts sorted by severity or priority
- Traffic trends
- Request volume
- Error metrics
- Activity Heatmap by day and hour
- Filters for 24 hours, 7 days, and 30 days

### 4.2 Incident Details

Each incident shall include:

- Incident severity and status
- Top suspicious or active IP addresses (up to five)
- Request counts and frequency
- Affected endpoints
- Probable attack type, when supported by available data
- Relevant metric changes
- AI-generated summary and recommendations

### 4.3 Incident Lifecycle

The system shall support the following incident statuses:

- New
- Investigating
- Resolved
- False Positive

The system shall maintain incident history.

### 4.4 AI Chat

The dashboard shall include a collapsible AI chat interface for incident-related questions.

### 4.5 User Profile

The MVP shall include a static Admin profile without full authentication functionality.

## 5. Data Processing and Storage

The MVP shall use CSV files or simulated traffic logs instead of direct production network integration.

The system shall:

- Validate incoming data.
- Process and aggregate traffic records.
- Store alerts, analyses, and incidents.
- Track processing information, including loaded and processed rows.
- Record the last successful import and processing errors.
- Maintain an action history or audit log.

## 6. Non-Functional Requirements

The system should consider the following non-functional requirements:

- **Performance:** Process traffic data and display results efficiently.
- **Reliability:** Handle invalid data and processing errors appropriately.
- **Security:** Protect stored information and control access to system data.
- **Modularity:** Separate detection, processing, API, AI, and dashboard components.
- **Traceability:** Maintain records of incidents, feedback, and relevant actions.
- **Scalability:** Allow future expansion to larger datasets and multiple servers.

## 7. MVP Limitations

The initial MVP will not include:

- Automatic blocking of suspicious IP addresses.
- Automatic network configuration changes.
- Direct production network monitoring.
- Full user authentication and role-based access control.

These capabilities may be considered in future development phases.