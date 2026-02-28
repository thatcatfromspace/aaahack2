# Backend Requirements

## Tech Stack
- Nest.js
- PostgreSQL

## Suggested Entities
- **User**: id, name, role
- **LeaveRequest**: id, employeeId, type, startDate, endDate, reason, status
- **Document**: id, requestId, version, type, filename, uploadedAt
- **Signature**: id, requestId, documentVersion, signerId, signedAt, signatureText, isValid
- **ApprovalEvent**: id, requestId, stage (MANAGER/HR/AUTO), decision (APPROVE/REJECT/RETURN), comment, actorId, createdAt

## Core Endpoints
- `POST /requests` (employee creates request)
- `PATCH /requests/:id` (employee edits request if returned)
- `POST /requests/:id/documents` (upload or replace docs; increments version)
- `POST /requests/:id/sign` (employee signs after docs are ready)
- `GET /requests` (scoped by role)
- `GET /requests/:id` (details including documents, signatures, approval history)
- `PATCH /requests/:id/manager` (manager decision)
- `PATCH /requests/:id/hr` (HR decision)

## Business Rules
- Medical/Emergency leave requires at least one document.
- Employee must sign after latest document version.
- Manager can only act on `PENDING_MANAGER`.
- HR can only act on `PENDING_HR`.
- When HR approves, system runs automated signature validation:
  - If signature is missing or invalid, status becomes `REJECTED` with auto decision logged.
  - If valid, status becomes `APPROVED`.

## Status Transitions
- NEW -> PENDING_MANAGER (after employee signs)
- PENDING_MANAGER -> PENDING_HR (manager approve)
- PENDING_MANAGER -> RETURNED (manager return)
- PENDING_MANAGER -> REJECTED (manager reject)
- RETURNED -> PENDING_MANAGER (after edit, re-upload, re-sign)
- PENDING_HR -> APPROVED (HR approve + auto validation passes)
- PENDING_HR -> RETURNED (HR return)
- PENDING_HR -> REJECTED (HR reject or auto validation fails)

## Notes
- Document versions should be immutable.
- Signatures should reference a specific document version.
- Approval history should never be overwritten.
