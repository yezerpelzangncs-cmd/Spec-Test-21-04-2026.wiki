Software Requirements Specification (SRS)
Online Requisition Portal (Office Supply Management System)
Version: 1.0
Author: Yezer Pelzang
Date: 22 April 2026
Status: Final Draft
1. Introduction
1.1 Purpose

This document defines the functional and non-functional requirements for the Online Requisition Portal. The system replaces the manual email-based supply request process with a centralized, digital solution.

1.2 Scope

The system enables:

Employees to request office supplies via a mobile-friendly interface
Admins to manage inventory and approve requests
Real-time tracking of stock and request status

2. System Overview

The system consists of:

- Frontend: Mobile-first web application
- Backend: API services with PostgreSQL database
- Authentication: Microsoft Azure AD (SSO)
- Users: Employees and Admins

3. User Roles
3.1 Employee
- Login via Microsoft SSO
- Browse catalog
- Submit requests
- Track request status

3.2 Admin
- All Employee permissions
- Manage inventory
- Approve/fulfill requests
- View audit logs

4. Functional Requirements
- FR-01: SSO Authentication: Users must authenticate using Microsoft Azure AD.

- FR-02: Emoji Catalog: Display items in a grid with emoji labels.

- FR-03: Quantity Control: Users can select quantities (1–10 per item).

- FR-04: Request Tracking: Users can view request history and status.

- FR-05: Inventory Management (Admin): Admins can add/update stock levels.

- FR-06: Approval Workflow: Admins approve requests → stock auto-updates.

- FR-07: Audit Trail: System logs all transactions.

- FR-08: Session Security: Auto logout after 10 minutes inactivity.

5. Login & Authentication Process (Detailed Flow)
 5.1 Login Entry Point
- User accesses the portal URL
- System redirects to Microsoft SSO login page

5.2 Authentication Flow
- User clicks “Login with Microsoft”
- Redirect to Azure AD login page
- User enters credentials (email + password or biometric)
- Azure AD validates credentials
- On success:
- Access Token + ID Token generated
- User redirected back to portal
 
5.3 Token Handling
- Tokens stored securely (HTTP-only cookies / secure storage)
- Token includes:
- User ID
- Role (Employee/Admin)
- Expiry time

 5.4 Role-Based Access Control (RBAC)
- System checks role from token:
- Employee → Catalog view
- Admin → Admin dashboard
- Unauthorized access → 403 Forbidden

 5.5 Session Management
- Idle timeout: 10 minutes
- On timeout:
- Session invalidated (client + server)
- User redirected to login page

 5.6 Logout Flow
- User clicks logout OR timeout triggers logout
- System:
- Clears tokens
- Ends session
- Redirects to SSO login

 5.7 Security Measures
- TLS 1.2+ encryption
- Token expiration enforced
- No password stored in system
- CSRF protection enabled

6. Acceptance Criteria
 AC-01: Successful Login
- Given: User has valid Microsoft credentials
- When: User logs in
- Then: Redirect to catalog within < 2 seconds

 AC-02: Invalid Login
- Given: Incorrect credentials
- When: Login attempt fails
- Then: Error message shown via Azure AD

AC-03: Session Timeout
- Given: User inactive for 10 minutes
- When: Timer expires
- Then: User redirected to login

 AC-04: RBAC Enforcement
- Given: Employee role
- When: Access admin URL
- Then: 403 error

## § 07 • Non-Functional Requirements

| Category | Requirement |
|---|---|
| **Performance** | Login latency: < 2s on 5G, < 5s on 3G. Catalog Load: p95 render < 800ms for 50+ items |
| **Security** | Authentication: Microsoft SSO (Azure AD) only. Encryption: AES-256 for data at rest (PostgreSQL) and TLS 1.2+ for data in transit |
| **Reliability** | Idempotency: Submit button disables in < 50ms to prevent duplicate DB entries. Uptime: 99.9% availability during office hours (8 AM – 6 PM) |
| **Accessibility** | WCAG 2.1 Level AA compliance. Touch targets (buttons) minimum size 44x44 pixels for mobile users |
| **Scalability** | Support up to 200 concurrent requests during peak morning hours without response degradation > 1s |
| **Compatibility** | Mobile: Android 10+, iOS 15+. Desktop: Chrome 90+, Edge 90+, Safari 14+ |
| **Session Mgmt.** | Hard session termination after 10 minutes of inactivity (client and server-side) |

8. Data Model
- Resource Item
- id (UUID)
- name
- category
- current stock ≥ 0
- unit label
- timestamps
 
 Resource Request
- id (UUID)
- user Id
- item Id
- quantity (1–10)
- status (PENDING, APPROVED, FULFILLED)
- timestamps

9. System Workflow
- Employee Flow
1. Login
2. Browse catalog
3. Select item + quantity
4. Submit request
5. View status

Admin Flow
1. Login
2. View requests
3. Approve request
4. Stock auto-updated
5. Audit logged

10 Risk & Mitigation 
- Risk: 
1. Double Submit 
2. Stock race condition 
3. Session hijacking 

- Mitigation 
1. Button disable + idempotency 
2. DB locking (SLECT FOR UPADE)
3. Auto logout + secure tokens 

11. Out of Scope
- Vendor integration
- Budget tracking
- External delivery tracking
- Offline mode

12. Conclusion
This system delivers a secure, scalable, and efficient solution for office supply management. By integrating Microsoft SSO and automating inventory workflows, it significantly reduces administrative overhead and eliminates manual inefficiencies.