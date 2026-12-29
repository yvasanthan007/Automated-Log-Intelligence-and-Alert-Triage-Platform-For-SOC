# System Architecture

## Overview

The Automated Log Intelligence and Alert Triage Platform follows a modular architecture consisting of log ingestion, preprocessing, intelligent analysis, alert prioritization, and analyst investigation.

## Architecture Components

### 1. Log Ingestion Layer
- Accepts authentication and system logs.
- Supports log file uploads.
- Collects logs for further processing.

### 2. Log Processing Layer
- Parses raw log entries.
- Extracts timestamps, IP addresses, usernames, event types, and other relevant fields.
- Normalizes logs into a common format.

### 3. Intelligent Analysis Layer
- Groups repetitive log events through clustering.
- Detects unusual activities using anomaly detection.
- Identifies suspicious patterns such as repeated login failures.

### 4. Event Correlation Layer
- Connects related security events.
- Identifies possible attack sequences.
- Groups related alerts into incidents.

### 5. Risk Scoring and Explainability Layer
- Calculates an alert risk score.
- Estimates confidence in the detection.
- Displays supporting evidence and reasons for prioritization.

### 6. Alert Triage Layer
- Ranks incidents based on their risk.
- Displays high-priority alerts first.
- Provides investigation recommendations to SOC analysts.

### 7. Web Dashboard
- Displays security alerts and incidents.
- Provides log analysis summaries.
- Allows analysts to review evidence and provide feedback.

## Technology Stack

| Component | Proposed Technology |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Python, FastAPI |
| Log Parsing | Drain3, Python |
| Clustering | DBSCAN |
| Anomaly Detection | Isolation Forest |
| Event Correlation | NetworkX |
| Database | PostgreSQL |
| Deployment | Docker |

## Design Principle

The platform will assist SOC analysts through explainable and evidence-based alert prioritization. Automated system isolation or other disruptive response actions are outside the initial project scope.