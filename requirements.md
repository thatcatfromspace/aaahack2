# Requirements

## Functional Requirements
- Employees can create leave requests with type, dates, and reason.
- Medical/Emergency requests require document upload.
- Employees can upload documents and replace them, creating new versions.
- Employees must sign the request after the latest document version is uploaded.
- Manager can approve, reject, or return requests.
- HR can approve, reject, or return requests.
- Approved requests must pass signature verification (simulated) to finalize.
- All decisions are stored as approval events with timestamp and actor.
- Request details show document history and signatures.

## Non-Functional Requirements
- Simple role-based access control (Employee, Manager, HR).
- Data integrity: approvals and documents are immutable once recorded.
- Basic validation and error handling for invalid transitions.
- UI should be responsive on desktop and mobile.
- Performance suitable for small demo dataset (<= 500 requests).
- Clear auditability: ability to list all approval events for a request.

## Constraints
- No real cryptographic signatures required; simulate verification with a boolean or rule.
- No external cloud storage required for documents.
- Real auth required for all users (Employee, Manager, HR).
- A manager should striclty be able to view and approve requests of employees working under them, not anyone else.
