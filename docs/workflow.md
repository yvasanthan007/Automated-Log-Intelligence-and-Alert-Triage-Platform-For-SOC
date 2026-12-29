# Project Workflow

## Overview

The platform transforms raw security logs into prioritized, explainable security incidents.

## End-to-End Workflow

### Step 1: Log Upload
The SOC analyst uploads authentication or system log files through the web dashboard.

### Step 2: Log Parsing
The backend extracts useful information such as timestamps, usernames, IP addresses, event types, and login status.

### Step 3: Log Normalization
Different log formats are converted into a common structured format.

### Step 4: Intelligent Log Clustering
Similar and repetitive events are grouped to reduce duplicate information and alert noise.

### Step 5: Anomaly Detection
Machine learning techniques identify unusual activities that may indicate security threats.

### Step 6: Event Correlation
Related suspicious events are connected to identify possible attack patterns, such as brute-force attempts followed by a successful login.

### Step 7: Risk and Confidence Scoring
Each potential incident receives:
- Risk score: How potentially harmful the activity could be.
- Confidence score: How strongly the available evidence supports the detection.

### Step 8: Explainable Alert Triage
The platform prioritizes incidents and displays:
- Why the incident was detected.
- Supporting log evidence.
- Related events.
- Missing or uncertain evidence.
- Recommended investigation actions.

### Step 9: Analyst Review
SOC analysts investigate the prioritized incidents and provide feedback.

### Step 10: Feedback and Improvement
Analyst feedback is recorded to help evaluate and improve future detection and prioritization.

## Expected Result

A structured and prioritized incident dashboard that helps SOC analysts focus on meaningful security threats instead of manually reviewing large volumes of raw logs.

## Important Scope

The initial version provides investigation recommendations and analyst-controlled decisions. It does not automatically isolate devices or execute disruptive security actions.