# Problem Statement: Verified Leave & Document Approval

## Overview
Build a small end-to-end web app for a company to handle leave requests that require document verification and signed approvals. The process is hierarchical.

## Scenario
Employees submit leave requests (medical leave, emergency leave, or vacation). Some request types require supporting documents. Approvals happen in stages:

1. **Manager Review**
2. **HR Review**
3. **Final Signature Verification** (automated check)

A request can be **Approved**, **Rejected**, or **Returned for Fixes** at each stage.

## Core Flow
- An employee creates a leave request and uploads one or more documents (optional or required depending on request type).
- The employee must **digitally sign** the request after upload.
- The manager reviews the request:
  - Approve, Reject, or Return for Fixes
- If returned, the employee can edit details, add a comment about the details editted and replace documents, and re-sign.
- HR reviews only after manager approval:
  - Approve, Reject, or Return for Fixes
- If HR approves, the system runs a **signature verification check**:
  - If signature is valid and documents are present when required, request becomes Approved
  - If not valid, request becomes Rejected with a reason

## Expected Features
- Document stored on a bucket storage
- Track an employees leaves and automatically update their calendar. An employee cannot take more leaves per year than what is alloted to him/her 
- At each level of hierarchy, people should be able to view history of approvals
- Managers can have managers (multi-level) and they need to submit their leave request to their manager. Only top level managers directly submit their requests to HR.
- HR must seek permission from another HR before taking a leave.

## Data Complexity
- **Documents are versioned** when an employee re-uploads.
- **Signatures are stored separately** from requests and reference a specific document set version.
- **Approvals are stored as events** (history), not a single field.


## Demo Users
- Employee
- Manager
- HR

## Deliverable
A functioning full-stack app (Nest.js + React) that demonstrates the complete workflow with the above data constraints.
