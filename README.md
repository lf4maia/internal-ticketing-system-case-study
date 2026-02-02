# Case Study — Internal Ticketing System  
## Organizing Operational Requests and Incident Tracking

## Overview
- **Project type:** Internal ticketing system
- **Environment:** Production (real-world usage)
- **Role:** Sole developer
- **Focus:** Operations, process organization, traceability

This case study documents the development of an internal ticketing system created to organize operational requests, track incidents, and improve visibility and accountability in daily IT operations.

## Context
Operational requests were previously handled through informal channels such as messages, verbal communication, or scattered notes.
This approach led to:
- Loss of request history
- Lack of prioritization
- No clear ownership
- Difficulty tracking resolution time

A structured and centralized system was needed to bring clarity and consistency to daily operations.

## Problem Statement
Before the system:
- Requests were unstructured and easily lost
- There was no standardized workflow
- No visibility into request status
- No historical data for analysis
- Operational load depended heavily on individual memory

This resulted in inefficiency and reduced reliability.

## Solution
A lightweight internal ticketing system was designed and implemented to centralize requests, enforce basic workflows, and provide operational traceability.
The system was built based on real operational demands and integrated into daily usage.

## Core Features
### Ticket Creation & Classification
- Ticket creation by authenticated users
- Categorization by issue type (network, cameras, infrastructure, etc.)
- Clear description and timestamping

### Status Tracking
- Ticket lifecycle management (open, in progress, resolved)
- Clear visibility of current status
- Reduced ambiguity during incident handling

### Accountability & Traceability
- Automatic identification of ticket creator
- Tracking of who handled and resolved each request
- Historical record for audits and reviews

### Operational Visibility
- Centralized dashboard for active tickets
- Easier prioritization of tasks
- Improved workload organization

## Technical Overview
- **Backend:** Python (Flask)
- **Database:** MariaDB / SQLite
- **Frontend:** HTML, CSS, JavaScript
- **Authentication:** Internal user login
- **Deployment:** Internal production environment

## Impact
After adoption in production:
- Operational requests became organized and traceable
- Incident handling became more structured
- Response time improved
- Information loss was reduced
- Team communication became clearer and more objective

The system introduced operational discipline without adding unnecessary complexity.

## Key Learnings
This project reinforced practical understanding of:
- Operational workflows
- Process-oriented system design
- Internal tooling for IT operations
- Ownership of production systems
- Translating operational needs into simple software solutions

## Ethical and Disclosure Notice
This repository documents an internal operational system.
No sensitive data, credentials, internal identifiers, or proprietary information are disclosed.  
Any screenshots or examples are sanitized to protect the organization.

## Author
**Luiz Maia**  
Infrastructure & Operations Engineer  
Focus on internal systems, operations, and reliability
