# Software Requirements Specification
# for RideRent Pro

### Prepared by:
* S M Sharafat Hossain – 2312599642
* Ornima Hafizur – 2232110642
* Md. Munam Rahman – 2222824042
* Ali Hossen Ridoy – 2212005042
* M. M. Nafis Ridwan – 2312584042

> Course Instructor: Dr. Md Mushfique Anwar
> North South University
> Software Engineering (CSE-327)
> Date: 10 July 2026 
> Version: 1.0

# Revision History

| Revision | Date | Author(s) | Description |
|----------|------------|-------------------------|-------------------------------------------|
| 1.0 | 12.07.2026 | S M Sharafat Hossain | Functional Requirements Module Mapping |
| 2.0 | 14.07.2026 | Ornima Hafizur | External Interfaces & Non-Functional Requirements |
| 3.0 | 14.07.2026 | Md.Munam Rahman | Driver & Admin user stories and confirmations |
| 4.0 | 14.07.2026 | Ali Hossen Ridoy & M. M. Nafis Ridwan | Finalized non-functional, security & system layout. |

# Chapter 1
## Introduction:
RideRent Pro is a smart vehicle rental and driver management platform designed to connect customers, vehicle owners, professional drivers, and administrators in one coordinated system. It simplifies the end-to-end process of finding, booking, and managing vehicle rentals with optional professional drivers.

### 1.1 Purpose
To create a 'RideRent Pro' Web and Mobile Application that provides users the ability to search for available vehicles, rent vehicles with or without verified professional drivers, manage vehicle listings, calculate total trip costs, process secure payments, and allow service management for vehicle owners and administrators.

### 1.2 Intended Audience
1. Developers
2. Project Testers
3. Marketing Department

### 1.3 Intended Use
1. Developers: Developers can use this SRS to easily understand what the project is about, which part they should focus on more, which part to improve, and find if there is any scope to add new features or functions for any future upgrade.

2. Project Testers: Testers can use this SRS to test the software as per requirements. This will make the testing more organized, as from the SRS, testers can easily get the idea of where to look and what error or bug they should be looking for.

3. Marketing Department: The marketing department can use this SRS to get an idea about what they are going to promote, what the features of this project are, and how these features will help the clients or users.

### 1.4 Product Scope
Basically, this web and mobile application is for customers seeking vehicle rentals and owners/drivers offering vehicle services. This is a completely new application built from scratch, which will contain key features to streamline vehicle booking, verification, and payment.

Benefits of this application:
1. The user can search and rent vehicles with or without a professional driver.
2. The user can compare rental options, daily rates, and vehicle specifications.
3. The user can get instant cost estimations based on duration and an optional driver add-on.
4. The user can complete secure online payments via card or MFS.
5. Vehicle owners can list vehicles, manage calendar availability, and track earnings.
6. Drivers can manage online availability, view assigned trips, and update trip status.
7. The user can submit ratings and written reviews after completing a trip.
8. The user can download PDF invoices and digital receipts.

The objective of our application is to:
1. Provide a transparent, reliable digital platform for vehicle rental operations.
2. Provide verified vehicle listings and certified driver choices for safety.

Goals:
1. Our goal is to ensure seamless transportation access for all users without hassle.
2. We are providing online booking so users can reserve vehicles instantly.
3. Users can access driver ratings and verified document histories to ensure trip safety.

### 1.5 Risk Definition
1. Unstable network connection interrupts search, booking, payment, or live trip updates.
2. Too many server requests are causing server traffic and unhandled concurrency issues.
3. Exposure of personal user data, NID, driving license, or payment transaction tokens.
4. Overlapping booking requests are causing double-booking of a single vehicle or driver.

# Chapter 2
## Overall Description
We are going to build a web and mobile platform that will provide comprehensive rental and transport services. It will be a common platform for service seekers (customers) and service providers (vehicle owners and professional drivers), overseen by platform administrators. This is a completely new product, and we are going to build it from scratch.

### 2.1 User Classes and Characteristics
This application helps customers, vehicle owners, drivers, and administrators interact efficiently. The application is user-friendly so anyone can use it for their transportation needs.

1. A user can be a customer seeking vehicle rentals.
2. A user can be a vehicle owner listing vehicles and fleets.
3. A user can be a professional driver offering driving services.
4. A user can be an administrator supervising system operations and verifications.

### 2.2 User Needs
Customers will be using this application when they need a vehicle for short or long-term travel. If they need online search, vehicle details, driver choices, or secure payments, they will find these services using this software. Vehicle owners and drivers need a system to manage availability, accept trip requests, and track earnings, while administrators need tools to verify user documents and maintain safety.

### 2.3 Operating Environment
The operating environment for the RideRent Pro service is as follows:

1. Operating system: Any OS supporting modern web browsers (Windows, macOS, and Linux) and mobile OS (Android 8.0+ and iOS 13+).
2. Database: MySQL 8.x relational database.
3. Platform: PHP 8.x (MVC architecture) for web backend and Flutter/Dart for mobile applications.

### 2.4 Constraints
1. We have to develop the web backend in the PHP language, following MVC architecture.
2. The database must be MySQL 8.x.
3. The mobile application must be developed using the Flutter framework.
4. We have to finish the project within 2 months.

### 2.5 Assumptions
1. Users can read and write English.
2. Users have devices that support internet service.
3. Users have stable internet connections.
4. Users are familiar with web browsing and mobile apps and can interact with software interfaces.


# Chapter 3
## Requirments
### 3.1 Functional Requirment
### 3.1 Authentication Module
 
1. As a user
* I want to register an account as a Customer, Vehicle Owner, or Driver
* so that I can access features tailored to my specific platform role.

Confirmation
* User has to select a role and provide full name, email address, phone number, and password.
* The system validates required fields and sends an OTP or confirmation link to verify the credentials.
* Upon valid verification, the system creates a single account for the unique email/phone combination and activates access.

2. As a user
* I want to log in securely or reset my forgotten password
* so that I can access my account safely and regain access if I forget my credentials.

Confirmation
* User enters valid registered credentials to receive an authenticated session token and role-appropriate landing page.
* User can request a password reset link/OTP, which expires after a set timeframe and enforces password security policies.
* The system enforces role-based access control (RBAC), denying unauthorized URL or API access.

### 3.2 Customer Module
1. As a customer
* I want to search and view available vehicles by location, dates, vehicle type, and price range
* so that I can find a suitable vehicle for my travel needs.

Confirmation
* User enters pickup location, rental dates, and optional search filters.
* System validates dates and displays only approved vehicles available for the full requested period.
* Selecting a vehicle opens a detailed profile showing photos, specifications, ratings, daily rates, and policies.

2. As a customer
* I want to book a vehicle with or without a driver and view or cancel my reservations
* so that I can secure transport and manage my trips flexibly.

Confirmation
* User selects rental options, provides passenger details, and reviews the itemized cost total.
* User can view all active/past bookings and download PDF invoices for paid trips.
* User can cancel eligible bookings according to the cancellation policy, triggering status updates and allowable refunds.

### 3.3 Vehicle Owner Module

1. As a vehicle owner
* I want to list my vehicle with documentation, photos, and pricing for admin approval
* so that I can earn rental revenue from my vehicle.

Confirmation
* Owner submits vehicle details, rates, photos, and registration/fitness proof.
* Listing remains in "Pending" status and is hidden from public search until approved by an administrator.
* Owner can view approval status ("Pending", "Approved", or "Rejected") with admin notes.

2. As a vehicle owner
* I want to accept/reject booking requests, assign drivers, and manage my availability calendar
* so that I can control my vehicle reservations and prevent schedule overlaps.

Confirmation
* Owner receives notifications for booking requests and selects Accept or Reject.
* Owner can assign verified, available drivers to accepted bookings.
* Owner can block or unblock non-booked dates on the calendar and view earnings summaries for selected periods.

### 3.4 Driver Module

1. As a driver
* I want to register, submit my verification documents, and set my online status
* so that I can qualify to accept trip assignments.

Confirmation
* Driver uploads personal info, driving license details, and NID documents for admin review.
* Profile remains restricted until the administrator verifies the documents.
* Verified drivers can toggle availability between "Online" and "Offline" (offline drivers are excluded from trip assignments).

2. As a driver
* I want to view assigned trips and update travel progress in real time
* so that I can execute pickups and track my ratings and earnings.

Confirmation
* Driver views assigned trip details, including pickup/drop-off locations and customer contact info.
* Driver updates status in valid sequence ("Trip Started" $\rightarrow$ "Trip Completed").
* Completed trips automatically update the driver's read-only earnings summary and rating score.

### 3.5 Vehicle Management Module

1. As a user
* I want the system to maintain a master vehicle catalog with real-time availability calendars
* so that accurate vehicle data is available across all booking features.

Confirmation
* System captures unique registration numbers, specifications, rates, and public listing photos.
* System maintains an automated availability calendar that locks confirmed booking dates and releases cancelled dates.
* Sensitive vehicle registration documents are kept secure and accessible only to administrators.

2. As a user
* I want the system to prevent double-booking and filter search results automatically
* so that customers can only reserve active, approved, and available transport.

Confirmation
* System executes atomic checks right before payment confirmation to block concurrent overlapping bookings.
* Search queries automatically exclude unapproved vehicles, suspended listings, and unavailable date ranges.

### 3.6 Booking Module

1. As a customer
* I want to generate a booking request with itemized cost calculations
* so that I can see clear pricing before completing my reservation.

Confirmation
* System validates start/end dates against minimum/maximum rental rules and availability.
* System calculates an authoritative server-side itemized total (rental rates, driver fees, taxes, discounts).
* Request is created with a unique booking ID under "Pending" status.

2. As a user
* I want the system to track the complete booking lifecycle and enforce cancellation rules
* so that status changes, notifications, and inventory updates are synchronized.

Confirmation
* System tracks state transitions ("Pending" $\rightarrow$ "Confirmed" $\rightarrow$ "Ongoing" $\rightarrow$ "Completed" / "Cancelled").
* Automatic notifications are sent to customer and owner whenever booking status changes.
* Cancellations update status, release calendar dates, unassign drivers, and calculate eligible refunds simultaneously.

### 3.7 Driver Assignment Module

1. As a vehicle owner or administrator
* I want to select and assign verified, available drivers to booking requests
* so that professional driver services are attached to customer trips.

Confirmation
* System filters and displays drivers who are active, verified, online, and free of overlapping schedules.
* Assigning a driver updates booking records and sends assignment alerts to both customer and driver.

2. As a user
* I want the system to prevent overlapping driver assignments and handle replacements if needed
* so that drivers are never double-booked and trips remain fulfilled.

Confirmation
* System performs atomic overlap checks before finalizing driver assignments.
* If a booking is cancelled or a driver declines, system frees the driver's schedule and enables assignment of a replacement.

### 3.8 Payment Module

1. As a customer
* I want to pay for my booking online using secure cards or mobile financial services (MFS)
* so that my booking is confirmed immediately with digital proof.

Confirmation
* Customer completes payment via an integrated gateway flow (e.g., Credit Card or bKash/Nagad).
* System updates booking status to "Paid/Confirmed" only after receiving a verified gateway callback.
* System generates an instant digital receipt/invoice with unique transaction metadata.

2. As an administrator
* I want the system to process secure payments without storing raw card data and maintain an audit log
* so that financial data remains secure and auditable.

Confirmation
* All payment data is tokenized via external APIs; raw card numbers or CVVs are never saved on local servers.
* System tracks transaction states as Pending, Paid, Failed, Cancelled, or Refunded.
* Administrators can search an audit log of transaction references, amounts, and allowable refunds.

### 3.9 Review & Rating Module

1. As a customer
* I want to submit a 1–5 star rating and written feedback after a completed trip
* so that I can share my experience regarding the vehicle and driver.

Confirmation
* Rating controls unlock exclusively for completed bookings (one review set per booking).
* Customer submits 1–5 star ratings and optional text comments within defined length limits.

2. As a user
* I want the system to calculate average ratings and display authentic reviews on profiles
* so that users can judge service quality accurately.

Confirmation
* System automatically updates and displays average star scores on vehicle, owner, and driver profile cards.
* System strictly blocks unlinked or duplicate review submissions.

### 3.11 Admin Dashboard Module

1. As an administrator
* I want an executive dashboard to review core metrics and manage account verification queues
* so that I can oversee platform activity and verify new listings and users.

Confirmation
* Dashboard displays real-time summary counts (active users, vehicles, total bookings, total revenue).
* Admin can inspect and Approve or Reject owner registrations, driver licenses/NIDs, and vehicle listings with feedback notes.

2. As an administrator
* I want to manage user suspensions, oversee bookings, and maintain an audit log
* so that I can enforce safety standards and resolve disputes.

Confirmation
* Admin can suspend or reinstate user accounts or vehicle listings immediately.
* Admin can search system bookings, inspect details, and apply authorized state overrides.
* System maintains an immutable audit log recording admin ID, timestamp, target entity, and change details for sensitive actions.

### 3.12 Reporting Module

1. As an administrator
* I want to generate booking, revenue, and platform growth reports
* so that I can analyze business performance and user acquisition trends.

Confirmation
* Admin selects date ranges and status filters to generate itemized transaction, revenue, and user growth summaries.
* System reconciles calculated output against database transaction records.

2. As a vehicle owner
* I want to generate earnings reports and export my financial records
* so that I can track rental income and export summary data.

Confirmation
* Vehicle Owner generates reports itemizing gross rental revenue, platform fee deductions, refunds, and net earnings for owned vehicles.
* Reports can be exported in PDF or CSV formats matching selected date filters.

## 3.2 Non-Functional Requirements 
Performance Requirements: 
* The system must not accumulate high numbers of users without any fault. 
* Response to any kind of interaction (e.g. searching vehicles, loading dashboard) must take no longer than 3 seconds to appear on the screen. 

Security Requirements: 
* System will use secure database with encrypted passwords (bcrypt / Argon2). 
* Normal users can just read or write information appropriate to their role, but cannot edit or modify system administrative records. 
* All communications between client and server must use HTTPS protocol. 
* Uploaded documents (NID, driving license) must be securely stored with restricted access. 

Error Handling:
* OS and server components must handle expected or non-expected errors in ways that prevent loss of information and long downtime period. 

Safety Requirements: 
* System use must not cause any harm to human users. 
* Unverified drivers and unapproved vehicles must never be presented as available for customer booking. 



