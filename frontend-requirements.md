# Frontend Requirements

## Pages / Views
1. **Login**
   - Assume that a user at any level of the hierarchy already has credentials generated for them, so you can skip the signup proocess. Login should happen based on role and as mentioned before, a person can be both an employee working under a manager and a manager to one or more people.

2. **Employee Dashboard**
   - Create leave request form with:
     - Leave type (Vacation, Medical, Emergency)
     - Date range
     - Reason
     - Document upload area (required for Medical and Emergency)
   - Signature step (checkbox or typed full name)
   - List of own requests with status
   - Ability to edit and resubmit if returned for fixes

3. **Manager Dashboard**
   - List of requests pending manager review
   - Request detail view including documents and signatures
   - Buttons to Approve / Reject / Return for Fixes (with comment)

4. **HR Dashboard**
   - List of requests pending HR review
   - Request detail view including documents and signatures
   - Buttons to Approve / Reject / Return for Fixes (with comment)

## UI Behaviors
- Show request status clearly (Pending Manager, Pending HR, Approved, Rejected, Returned).
- Display document history versions.
- Show validation warnings if required documents are missing.
- Show signature status and verification result.

## Data Handling
- Use REST API calls to the Nest.js backend.
- Keep data model consistent with backend entities and status rules.

## Goals
- Real authentication.
- Real file storage, use Cloudinary.
