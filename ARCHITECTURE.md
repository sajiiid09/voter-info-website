# System Architecture

## Project Summary

This project is a web-based voter/NID information search and request portal. The system allows authorized users to log in, search records from an approved dataset, view limited record previews, unlock full record details through payment, and request additional services such as NID copy or biometric information review.

The system will be developed using:

- Next.js for the web interface
- FastAPI for backend APIs and business logic
- PostgreSQL for structured data storage
- Payment gateway integration for unlock and service request payments

For demo and development purposes, only mock/sample data should be used. Real voter, NID, address, or biometric information must only be handled under valid legal authorization, proper access control, consent where applicable, audit logging, and data protection rules.

---

## High-Level System Structure

The system has three main layers:

## 1. Frontend Layer - Next.js

The frontend is responsible for the user interface and user journey. It presents the login screen, search dashboard, record preview pages, payment states, service request options, and user dashboard.

Main frontend responsibilities:

- User login interface
- Search form and filter interface
- Search result table
- Locked record preview page
- Unlocked full record page
- Payment status screens
- NID copy request flow
- Biometric information request flow
- User dashboard and request tracking
- Clear privacy and authorization messaging

The frontend should not directly access the database. It should only communicate with the FastAPI backend through controlled API endpoints.

---

## 2. Backend Layer - FastAPI

The backend controls authentication, record search, payment verification, record unlocking, service request creation, user dashboard data, and request status management.

Main backend responsibilities:

- Validate authenticated users
- Handle search requests
- Return limited preview data before payment
- Verify payment status
- Unlock full information after confirmed payment
- Create NID copy requests
- Create biometric information requests
- Track user-specific request history
- Maintain audit logs
- Enforce authorization rules
- Prevent unauthorized access to sensitive records

The backend should act as the main control layer of the system. All sensitive actions must pass through backend validation.

---

## 3. Database Layer - PostgreSQL

PostgreSQL stores structured information needed for the portal.

Main database areas:

- Users
- User sessions or authentication references
- Searchable voter/NID sample records
- Payment records
- Unlock history
- Service requests
- Request statuses
- Audit logs

The database should separate limited preview fields from sensitive full-detail fields at the application logic level. Even if all data exists in the same database, the backend must decide what information the user is allowed to see at each stage.

---

# Core User Journey

## 1. Login

The user visits the portal and logs in using approved credentials.

After successful login, the user is redirected to the search dashboard.

---

## 2. Search Dashboard

The user searches for a record using available fields such as:

- Name
- NID number
- Voter ID
- Date of birth
- Father's name
- District
- Upazila
- Address-related filters

The search result appears as a table. Each row shows limited preview information only.

Example visible preview fields:

- NID
- Voter ID
- Name
- Father's Name
- Date of Birth
- Address

No sensitive or full-detail information is shown at this stage.

---

## 3. Locked Record Preview

When the user clicks a search result, they are taken to a full-screen record preview page.

This page shows the basic preview information clearly. The remaining information is visually present but blurred using a glassmorphism-style locked section.

The locked section contains a clear call-to-action:

`Pay to View More`

Until payment is completed, the full record remains inaccessible.

---

## 4. Payment to Unlock Full Record

The user clicks `Pay to View More` and is redirected to the payment process.

After successful payment verification, the backend marks that specific record as unlocked for that user.

The user is then allowed to view the full record page.

---

## 5. Unlocked Full Record View

After payment, the full information page becomes visible.

This screen shows:

- Basic identity information
- Full record details
- Related metadata
- Available service request options

The page also includes two service call-to-action buttons:

- Request NID Copy
- Request Biometric Information

These are separate paid services and do not become automatically available after unlocking the full record.

---

## 6. Paid Service Request

When the user clicks either service button, the system starts a new payment process.

After successful payment, the backend creates a service request connected to:

- The user
- The selected record
- The selected service type
- The payment reference
- The current request status

The user is redirected to the dashboard after submission.

---

## 7. User Dashboard

The user dashboard displays the user's activity and request history.

Dashboard items may include:

- Unlocked records
- NID copy requests
- Biometric information requests
- Payment status
- Request status
- Review timeline
- Completion or rejection status

Typical request statuses:

- Request Received
- Accepted
- Under Review
- Completed
- Rejected

For submitted requests, the dashboard should show a message such as:

`Your request has been received and accepted. You will be informed within 24 to 48 hours.`

---

# Main Pages

## Public Pages

### Login Page

Used by approved users to access the portal.

---

## Authenticated User Pages

### Search Dashboard

Main workspace where the user searches records.

### Search Results Table

Displays limited matching results.

### Locked Record Preview Page

Shows basic preview information and blurred locked data.

### Payment Page

Handles payment for full record unlock or service request.

### Unlocked Full Record Page

Shows complete details after successful payment.

### Service Request Payment Page

Used for NID copy or biometric information request payments.

### User Dashboard

Shows unlocked records, submitted requests, and request statuses.

---

## Admin/Operations Pages

For the full version, an internal review dashboard may be needed.

Admin-side responsibilities may include:

- Reviewing submitted requests
- Updating request status
- Marking requests as completed or rejected
- Adding internal notes
- Reviewing payment references
- Viewing audit logs

For the initial demo, this can be represented as a simple status simulation instead of a full admin system.

---

# Data Model Concept

## User

Represents a registered and authorized user of the system.

Possible fields:

- User ID
- Name
- Email or phone
- Role
- Status
- Created date
- Last login

---

## Record

Represents a voter/NID-related record from the approved dataset.

Possible fields:

- Record ID
- NID
- Voter ID
- Name
- Father's Name
- Mother's Name
- Date of Birth
- Address
- District
- Upazila
- Additional details
- Sensitive details
- Biometric availability indicator

For demo purposes, these records should be mock records only.

---

## Payment

Represents a payment attempt or completed payment.

Possible fields:

- Payment ID
- User ID
- Record ID
- Payment type
- Amount
- Status
- Gateway reference
- Created date

Payment types may include:

- Full record unlock
- NID copy request
- Biometric information request

---

## Record Unlock

Represents permission for a user to view a full record after payment.

Possible fields:

- Unlock ID
- User ID
- Record ID
- Payment ID
- Unlock status
- Created date

This prevents users from repeatedly paying for the same unlocked record unless business rules require otherwise.

---

## Service Request

Represents a request made by the user after unlocking a record.

Possible fields:

- Request ID
- User ID
- Record ID
- Request type
- Payment ID
- Status
- Review note
- Created date
- Updated date

Request types:

- NID copy request
- Biometric information request

---

## Audit Log

Represents important actions performed inside the system.

Possible logged actions:

- User login
- Search performed
- Record preview opened
- Payment initiated
- Payment completed
- Full record unlocked
- Service request submitted
- Request status updated

Audit logging is important because the system deals with sensitive information.

---

# Security and Privacy Principles

Because the platform deals with highly sensitive identity-related information, the architecture must follow strict security and privacy controls.

Core principles:

- Only authorized users can access the system
- Search access must be controlled
- Preview data must be limited
- Full data must remain locked before payment
- Payment must be verified by backend before unlocking anything
- Users can only access records they are permitted to view
- Every sensitive action should be logged
- Real biometric or NID data should never be used in demo environments
- Sensitive data should not be exposed in frontend code
- Backend should decide what the user can see
- Dashboard should show only the current user's activity

The system should be designed as an authorized information service, not as an open public lookup tool.

---

# Payment Flow Concept

The platform has multiple paid actions:

## 1. Pay to View More

Used to unlock full details of a selected record.

## 2. Request NID Copy

Used to submit a request for an NID copy after unlocking the full record.

## 3. Request Biometric Information

Used to submit a request for biometric-related information review after unlocking the full record.

Each payment should have a separate payment record, transaction reference, and status.

The backend should only unlock records or create requests after successful payment verification.

---

# Request Status Flow

A service request moves through a simple review lifecycle.

Recommended status flow:

1. Request Received
2. Accepted
3. Under Review
4. Completed or Rejected

For the demo, these statuses may be simulated.

For production, these statuses should be controlled by authorized internal users only.

---

# System Boundary

The system should be understood as a controlled portal with the following boundaries:

Inside the system:

- User login
- Search interface
- Preview display
- Payment status handling
- Record unlock state
- Service request submission
- User dashboard
- Request tracking

Outside the system:

- Final payment gateway settlement
- Legal approval process
- Government authorization
- Real biometric data source
- Manual review team operation
- Actual delivery of requested sensitive documents

The demo should focus on user journey and product experience, not real sensitive data access.
