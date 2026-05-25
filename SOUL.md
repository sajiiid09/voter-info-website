# Product Soul

## Product Identity

This platform is an authorized information access and request portal for voter/NID-related records. It is not designed as an open public search engine. It is a controlled system where approved users can search, preview, unlock, and request information through a structured workflow.

The product must feel serious, secure, and official. It should not feel like a casual lookup tool or a marketplace. The experience should communicate that sensitive identity data is handled with control, payment validation, request tracking, and review.

---

# Core Purpose

The core purpose of the system is to make sensitive record access structured, traceable, and request-based.

The user should be able to:

- Log in securely
- Search records from an approved dataset
- View limited preview information
- Pay to unlock full details
- Submit additional service requests
- Track request status
- Receive updates within a defined review timeline

The product should reduce confusion by making every step clear: what is visible, what is locked, what requires payment, and what is under review.

---

# Product Personality

The product should feel:

- Official
- Controlled
- Secure
- Professional
- Clear
- Minimal
- Trustworthy
- Data-focused

It should not feel:

- Flashy
- Overdesigned
- Informal
- Publicly open
- Uncontrolled
- Aggressive in selling
- Unclear about payment or request status

The design language should support confidence. Users should immediately understand that this is a sensitive information system with rules, access levels, and review processes.

---

# User Experience Principles

## 1. Show Only What Is Allowed

Before payment, the user should only see limited preview data.

The locked information should be visually present but not readable. The blurred section should make it clear that more information exists, but it should not expose sensitive details.

The system should never accidentally reveal full information in the frontend before backend approval.

---

## 2. Make Payment Purpose Clear

Every payment must have a clear reason.

The user should know exactly what they are paying for:

- Unlocking full record details
- Requesting an NID copy
- Requesting biometric information

The product should avoid vague payment language. Each payment action should be tied to one specific result.

---

## 3. Separate Unlocking From Requesting

Unlocking a full record and requesting extra services are separate actions.

After a user pays to unlock full information, they can view the record. But NID copy and biometric information requests should require separate actions and separate payments.

This separation must be clear in the interface.

---

## 4. Keep Status Transparent

After a request is submitted, the user should not be left uncertain.

The dashboard should clearly show:

- Request received
- Payment confirmed
- Request accepted
- Under review
- Expected response time
- Completed or rejected status

The message should be simple:

`Your request has been received and accepted. You will be informed within 24 to 48 hours.`

---

## 5. Build Trust Through Simplicity

The system should avoid unnecessary complexity in the user interface.

Users should not need to understand technical details. They only need to understand:

- Search
- Preview
- Pay
- Unlock
- Request
- Track

Every screen should support one main action.

---

# Screen Philosophy

## Login Page

The login page should feel restricted and secure.

It should communicate that access is only for approved users.

---

## Search Dashboard

The search dashboard should be practical and data-focused.

The user should quickly understand where to search, how to filter, and how to open a result.

The result table should be clean and easy to scan.

---

## Locked Preview Page

This is one of the most important screens.

It should show enough basic information to confirm that the user selected the correct record.

Visible information may include:

- NID
- Voter ID
- Name
- Father's Name
- Date of Birth
- Address

The rest of the details should appear behind a blurred glassmorphism layer.

The main CTA should be:

`Pay to View More`

The user should understand that payment unlocks only the full record view, not the additional service requests.

---

## Unlocked Full Record Page

This page should feel like the complete information view.

It should show all available record details clearly.

It should also present two service actions:

- Request NID Copy
- Request Biometric Information

These service buttons should be visible but not disruptive. The primary purpose of the page is still record viewing.

---

## Payment Page

The payment page should clearly state what the user is paying for.

It should show:

- Payment purpose
- Related record reference
- Amount
- Continue payment action
- Payment result state

For demo purposes, the payment may be simulated, but the flow should feel realistic.

---

## User Dashboard

The dashboard should act as the user's activity center.

It should answer three questions:

1. What did I unlock?
2. What did I request?
3. What is the current status?

The dashboard should make the review timeline clear.

---

# Data and Privacy Position

This product deals with identity-related information. That means the product must be designed with privacy and control from the beginning.

For demo purposes:

- Use mock data only
- Do not use real NID data
- Do not use real voter data
- Do not use real biometric data
- Do not expose sensitive information in screenshots or demos

For real deployment:

- Use only legally approved datasets
- Restrict user access
- Verify authorization
- Log sensitive actions
- Protect personal information
- Follow applicable data privacy and government rules

The system should never be positioned as a way to bypass official access controls.

---

# Business Logic Principles

## Record Preview

Search results and locked preview screens should show only basic fields.

The preview exists to help the user confirm whether the record is relevant.

---

## Record Unlock

The full record becomes available only after successful payment.

The unlock should be connected to:

- The user
- The selected record
- The payment reference

The system should remember that the user has unlocked that record.

---

## Service Request

NID copy and biometric information requests are additional services.

Each request should have:

- Its own CTA
- Its own payment
- Its own request status
- Its own dashboard entry

---

## Review Timeline

After payment and request submission, the system should show a review timeline of 24 to 48 hours.

The system should not promise instant delivery of sensitive requested information.

The correct positioning is:

`Request submitted for review.`

Not:

`Information delivered instantly.`

---

# Design Direction

The visual direction should be aligned with an official data portal.

Recommended feeling:

- Government-style
- Green-blue color direction
- Clean cards
- Clear tables
- Strong CTAs
- Controlled use of blur
- Minimal decoration
- Professional spacing
- Mobile-friendly layout

The interface should not rely on heavy animation. Any motion should support clarity, not decoration.

---

# Content Tone

The copy should be direct and formal.

Recommended wording:

- `Search Records`
- `View Preview`
- `Pay to View More`
- `Full Record Details`
- `Request NID Copy`
- `Request Biometric Information`
- `Request Received`
- `Under Review`
- `You will be informed within 24 to 48 hours`

Avoid casual wording such as:

- `Get data now`
- `Buy information`
- `Reveal secret details`
- `Instant biometric access`

The wording must support trust and compliance.

---

# Demo Philosophy

The demo should prove the product flow, not the legality or availability of real data.

The client should understand:

- How the search works
- How preview works
- How payment unlock works
- How additional requests work
- How dashboard tracking works

The demo should avoid exposing or implying access to real sensitive personal data.

---

# Final Product Principle

The product should be built around controlled access.

Every important action should answer:

- Who is requesting?
- What record are they accessing?
- What are they paying for?
- Has payment been verified?
- What is the current request status?
- Is this action logged?

If the product maintains this discipline, it can remain clear, professional, and safe while presenting the intended business flow.
