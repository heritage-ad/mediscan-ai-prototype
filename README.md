# MediScan AI – Human-in-the-Loop Clinical Decision Support System

## Overview
MediScan AI is a human-AI collaborative clinical decision support prototype designed to assist radiologists in reviewing CT scans using explainable AI, confidence scoring, and a required human-in-the-loop (HITL) verification workflow.

This project focuses on safe AI deployment in healthcare, emphasizing:
- Explainability
- Error handling
- Bias awareness
- Human oversight
- Clinical workflow integration

## Live Prototype
Figma Prototype: [https://www.figma.com/make/v6mRD7QJm86h9NBZWRcpMw/MediScan-AI](https://www.figma.com/make/v6mRD7QJm86h9NBZWRcpMw/MediScan-AI?p=f&fullscreen=1)  

## Key Features
- CT scan dashboard with anomaly detection
- Explainable AI rationale panel (confidence score, findings, method summary)
- Human approval / rejection workflow
- Misinterpretation reporting system
- Error handling for corrupted or invalid scans
- Final human-verified diagnostic report

## Screenshots
### Dashboard
![Dashboard](screenshots/dashboard.png)
### Explainable AI Rationale
![Rationale](screenshots/rationale.png)
### Error Handling
![Error](screenshots/error.png)
![Error](screenshots/error-report.png)  
### Human Review Screen
![Review](screenshots/scan-analysis.png) 
### Final Report
![Report](screenshots/medical-report.png) 

## System Design Principles
- Human-in-the-loop decision making (AI assists, never replaces clinician)
- Explainability-first UI
- Auditability and accountability
- Bias awareness and mitigation
- Safety-first workflow

## Usability Testing
- Tested with 3 users (medical assistant, pre-med student, nursing student)
- Iterated UI based on feedback:
  - Improved spacing and hierarchy
  - Improved contrast
  - Improved clarity of error states

## Tech Stack
- Figma (AI-assisted UI prototyping)
- UX system design
- Human-AI interaction frameworks

## What I Learned
- Designing AI for high-risk domains requires UX, ethics, and systems thinking
- Explainability and HITL dramatically change interface design
- Small UI decisions have big safety implications in healthcare systems

