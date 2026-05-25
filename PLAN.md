# Development Plan

## Project Goal

The goal is to build a functional demo of a voter/NID information search and request portal. The demo should clearly show the user journey from login to search, preview, payment-based unlocking, service request submission, and dashboard status tracking.

The system will use Next.js, FastAPI, and PostgreSQL. The first version should focus on product flow, clean screens, simulated payments, and mock data. The priority is to make the demo understandable, presentable, and safe for client review.

---

# Phase 1: Product Flow Finalization

## Objective

Finalize the exact product journey before development begins.

The demo must clearly explain what the user can do, what information is visible before payment, what becomes visible after payment, and how service requests are submitted.

## Key Areas

- Confirm all screens generated in Stitch
- Finalize user journey
- Confirm visible preview fields
- Confirm blurred locked-section behavior
- Confirm payment points
- Confirm dashboard status messages
- Confirm request types

## Expected Screens

The demo should include the following screens:

1. Login page
2. Search dashboard
3. Search result table
4. Locked full preview page
5. Payment screen or payment state
6. Unlocked full record page
7. Service request payment screen
8. User dashboard
9. Request status view

## Output

At the end of this phase, the project should have a clear screen map and user journey.

The flow should be simple:

Login -> Search -> Preview -> Pay -> Full View -> Request Service -> Pay -> Dashboard Status

---

# Phase 2: Frontend Foundation

## Objective

Build the frontend structure using Next.js and convert the Stitch screen concepts into working pages.

The frontend should focus on clean navigation, consistent visual design, and a realistic demo experience.

## Main Work Areas

- Set up the Next.js frontend
- Create the main layout
- Add sidebar or navigation structure if needed
- Build reusable page sections
- Build search dashboard interface
- Build result table
- Build locked preview page
- Build unlocked full view page
- Build user dashboard page
- Add consistent button, card, table, and status styles

## Design Direction

The interface should feel:

- Secure
- Official
- Clean
- Data-focused
- Easy to understand
- Suitable for a government-style information portal

The design should match the green-blue visual direction from the generated screens.

## Important UI States

The frontend should include states for:

- Empty search
- Search results found
- No records found
- Locked record
- Payment pending
- Payment successful
- Full record unlocked
- Request submitted
- Request under review

## Output

At the end of this phase, the frontend should be clickable from page to page, even if the data is still static or mocked.

---

# Phase 3: Backend Foundation

## Objective

Build the FastAPI backend to support user login, search, preview records, unlock logic, payments, service requests, and dashboard data.

This phase is focused on the core backend structure, not advanced optimization.

## Main Backend Areas

- Authentication structure
- User profile endpoint
- Search endpoint
- Record preview endpoint
- Full record endpoint
- Payment creation endpoint
- Payment verification endpoint
- Unlock status endpoint
- Service request endpoint
- Dashboard endpoint

## Backend Logic

The backend should control what the user is allowed to see.

Before payment:

- Only preview fields should be returned
- Sensitive fields should remain unavailable

After payment:

- The backend should verify payment success
- The selected record should be marked as unlocked for the user
- Full record data can then be returned

For service requests:

- The user selects a request type
- A new payment is initiated
- After payment success, the request is submitted
- The dashboard shows the request status

## Output

At the end of this phase, the backend should be able to support the full demo flow using mock data and simple payment simulation.

---

# Phase 4: Database Structure

## Objective

Create the PostgreSQL database structure needed for the demo.

The database should support users, records, payments, unlocks, service requests, and audit logs.

## Main Tables

### Users

Stores approved users who can access the portal.

### Records

Stores mock voter/NID-related records.

### Payments

Stores payment attempts and payment statuses.

### Record Unlocks

Stores which user has unlocked which record.

### Service Requests

Stores NID copy and biometric information requests.

### Audit Logs

Stores important system actions for traceability.

## Data Handling Concept

For the demo, records should be realistic but fake. No real NID, voter, biometric, or personal citizen data should be used.

The database should support two levels of record access:

1. Preview-level access
2. Full-detail access after payment

The backend should enforce this separation.

## Output

At the end of this phase, the database should contain enough mock records to demonstrate the search, preview, unlock, and request process.

---

# Phase 5: Payment Flow Integration

## Objective

Build the payment journey for both record unlock and service requests.

For the demo, payment can be simulated. The main goal is to show the business flow clearly.

## Payment Types

The system should support three payment-related actions:

1. Pay to unlock full record
2. Pay to request NID copy
3. Pay to request biometric information

Each payment should create a separate payment record.

## Payment Result Behavior

After successful payment:

- Full record unlock payment should unlock the selected record
- NID copy payment should create an NID copy request
- Biometric payment should create a biometric information request

After failed payment:

- The user should return to the previous step
- The record or request should remain locked
- A clear failure message should be shown

## Output

At the end of this phase, the demo should clearly show successful and failed payment paths.

---

# Phase 6: Dashboard and Request Tracking

## Objective

Build the user dashboard where users can see their unlocked records and submitted requests.

## Dashboard Sections

The dashboard may include:

- User summary
- Recently unlocked records
- NID copy requests
- Biometric information requests
- Payment history
- Request status cards or table

## Request Status Display

Each request should show:

- Request type
- Related record reference
- Payment status
- Request status
- Submission time
- Expected response timeline

Example status message:

`Your request has been received and accepted. You will be informed within 24 to 48 hours.`

## Output

At the end of this phase, users should be able to track all demo actions from the dashboard.

---

# Phase 7: Admin Review Concept

## Objective

Add a simple internal review concept for submitted requests.

For the first demo, this does not need to be a full admin system. It can be a controlled status update mechanism or a simple internal page.

## Admin/Operations Responsibilities

The internal review side may eventually handle:

- Viewing submitted requests
- Checking payment references
- Updating status
- Adding review notes
- Marking requests completed
- Marking requests rejected
- Reviewing audit logs

## Output

At the end of this phase, the project should be able to explain how submitted requests move from user submission to review completion.

---

# Phase 8: Demo Polish and Client Readiness

## Objective

Prepare the project for presentation.

The demo should feel smooth, safe, and complete enough for the client to understand the platform.

## Final Review Areas

- Screen consistency
- Button wording
- Page transitions
- Payment state clarity
- Dashboard status clarity
- Mock data quality
- Privacy-safe wording
- Loading and empty states
- Error messages
- Mobile responsiveness
- Basic security messaging

## Demo Walkthrough

The final demo should be presentable in this sequence:

1. Login as approved user
2. Search for a sample record
3. View preview result
4. Open locked preview page
5. Pay to unlock full details
6. View full record
7. Request NID copy
8. Complete request payment
9. View request status in dashboard
10. Repeat for biometric request if needed

## Output

At the end of this phase, the project should be ready for a controlled client demo.
