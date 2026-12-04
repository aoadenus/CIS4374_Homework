# Smart Parking Platform

Software Requirements Specification (SRS) and Project Management Plan

Project: Smart Parking Platform  
Organization: $oftware ¢orp.  
Course: CIS 4374 — Information Systems Project Management  
Version: 2.0
Date: December 3, 2026

## Executive Summary

For this project, I planned a Smart Parking Platform where drivers could find parking, reserve it, pay, and enter and exit the garage.

Operators would have a portal to manage their facilities, review occupancy and revenue, and handle issues with reservations and equipment.

Both applications will share the same backend and database and connect to services such as Stripe, mapping services and garage equipment.

The project is scheduled for 12 weeks, divided into six sprints, with a nine-person core team. The budget is $114,688, including contingency, across an estimated 1,540 labor hours. This document brings together the requirements, schedule, backlog, risks, quality expectations, budget, team responsibilities and closure plan.

![Conceptual wireframe of the Smart Parking Platform mobile application and operator web portal](images/system_concept_wireframe.jpg)
<sub>**Figure 1.** Conceptual wireframe of the driver mobile application and operator web portal.</sub>

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [Use Cases](#5-use-cases)
6. [Work Breakdown Structure, Agile Estimation, and Project Schedule](#6-work-breakdown-structure-agile-estimation-and-project-schedule)
7. [Agile Backlog and Sprint Planning](#7-agile-backlog-and-sprint-planning)
8. [Risk, Quality, and Communication Management](#8-risk-quality-and-communication-management)
9. [Resource Allocation and Cost Management](#9-resource-allocation-and-cost-management)
10. [Team Governance and Stakeholder Management](#10-team-governance-and-stakeholder-management)
11. [Project Closure Report](#11-project-closure-report)
- [Appendix A — Requirements Overview](#appendix-a--requirements-overview)
- [Appendix B — References](#appendix-b--references)
- [Appendix C — Supporting Project Postmortem](#appendix-c--supporting-project-postmortem)

## 1. Introduction

### 1.1 Purpose

This document defines the requirements for the $oftware ¢orp. Smart Parking Platform. It describes the system's users, functional behavior, quality expectations, business rules and use cases. I also explain how I would organize and manage its development.

### 1.2 Scope

The Smart Parking Platform is designed for both drivers and parking facility operators. Drivers use a mobile application to find participating facilities, view availability and rates, reserve parking, pay, get directions, enter the garage, manage sessions and view receipts. Operators and administrators use a web portal to configure facilities and inventory, manage pricing, review reports and control access.

Some processes run automatically, such as expiring unused reservations and notifying drivers when their parking time is almost over.

The platform will also handle cancellations, refunds, overstays and confirmed vehicle exits. Both applications will use the same backend and database.

**The first release is planned for one participating garage.**

### Explicitly Out of Scope

- Physical manufacturing, installation, or hardware maintenance of parking barrier gates, optical scanners, and IoT floor sensors
- Municipal traffic citation enforcement, parking ticket violation processing, and legal collections
- On-site valet or physical attendant staffing operations
- A separate driver website and expansion to additional facilities during the initial rollout

### 1.3 Brief Project Acquisition

I would start with a garage operator or campus parking service and find out how they currently manage reservations, payments, and entry.

Before presenting the project, I would check whether their equipment can connect to the platform and whether an existing service already meets their needs.

This would help explain why a custom solution is worth considering.

Alice Morgan (Project Manager at $oftware ¢orp.) would prepare the scope, 12-week schedule, and $114,688 funding proposal.

The sponsor and garage owner would review the deliverables and acceptance requirements before signing an agreement.

With the project scope outlined, the next section describes the system and its users.

## 2. Overall Description

**Users:** The Smart Parking Platform will have several types of users, including drivers, parking facility operators, attendants, finance personnel and system administrators.

**System Environment:** Drivers will use a mobile application, while parking operators and other authorized employees will use a web application.

**Constraints:** The platform depends on outside services and compatible garage equipment. Users need an account to access protected features; drivers need a supported mobile device and must grant location permission to use location-based features. Payments use Stripe, while real-time occupancy and QR entry depend on compatible sensors, scanners and gate hardware.

**Assumptions:** Users have internet access when using the application. Operators keep facility information, pricing, hours and inventory current. The project also assumes that payment, mapping, messaging and garage equipment services are available when needed.

### 2.1 Project Constraints and Management Approach

| Constraint | How it affects the project |
|---|---|
| Funding | Unlimited theoretical funding, however I still want to establish a reasonable budget and track changes to it. |
| Time | The development period is September 14–December 4, 2026, divided into six two-week sprints. |
| External services | Stripe, mapping, notifications and compatible garage equipment need to communicate with the platform. |
| Security and regulations | The platform must meet security, privacy, accessibility requirements and applicable city laws. |

**Project Management Approach:**

I would establish the scope, budget and schedule at the beginning of the project, then use Scrum to organize the development work and review progress every two weeks.

### 2.2 Requirements Elicitation

Before finalizing the requirements, I would talk with the people who use and manage the system and review the needs of the external services we plan to connect.

**Below are the proposed elicitation methods, participants, and the information I would look for.**

| Method | Participants | Information I would look for |
|---|---|---|
| Interviews | Operators, finance personnel, administrators | Facility operations, reporting, refunds and access control |
| Surveys | Drivers and mobile application users | Parking problems and usability |
| Observation | Operators and garage attendants | Entry, exit and equipment exceptions |
| Workshops | Stakeholders and development leads | Priorities, requirements and conflicting needs |
| Document and technical review | City departments and external providers | Regulations, equipment compatibility and API requirements |

I would ask the following questions with a garage representative acting as Product Owner and other stakeholders. Their answers would help set the team's priorities.

| Question to Confirm | Proposed Owners | Responsibility |
|---|---|---|
| What happens if a garage cannot honor a reservation? | Product Owner (Garage Representative), Isabel Clark (Payment Integration Team) | Establish how the reservation will be handled and when a refund should be issued. |
| How do we verify entry and exit on the actual equipment? | Frank Ellis (Hardware & IoT Integration Specialist), Parking Facility Operator | Confirm equipment compatibility and how vehicle entry and exit will be recorded. |
| Which cancellation, refund and overstay policies apply? | Product Owner, Finance Personnel, Isabel Clark (Payment Integration Team) | Establish the facility's policies and how charges and refunds will be processed. |
| How long should account, payment and audit records be kept? | Bob Carter (Lead Solutions Architect), Grace Bennett (Quality Assurance & Testing Team) | Establish data retention, storage and security requirements. |
| Which city rules, accessibility requirements and supported devices apply? | Grace Bennett (Quality Assurance & Testing Team), Dan Brooks (Mobile Application Team), Emma Wilson (Web Application Team), Parking Facility Operator | Review applicable regulations, accessibility requirements and device compatibility. |
| What should happen when the garage or an external provider is offline? | Bob Carter (Lead Solutions Architect), Carol Reed (Backend/API Team), Henry Davis (Mapping & Location Services Team), Isabel Clark (Payment Integration Team), Frank Ellis (Hardware & IoT Integration Specialist) | Determine how the system will handle interruptions, recover information and resume normal operations. |

I would use the answers to update our requirements and backlog. Some decisions could also affect the schedule, budget and risk register.

### 2.3 Web Application and User Access

While the mobile application is primarily designed for drivers, the web application will be used to manage parking facilities and their day-to-day operations.

The web application is divided into seven modules based on the responsibilities of the people who will use it.

| Module | Responsibility |
|---|---|
| Operator Dashboard | View occupancy, available parking capacity, revenue and operational alerts. |
| Facility Management | Manage facility information, parking types, floors and sensor maps. |
| Pricing Management | Configure parking rates, pricing rules, and cancellation or overstay policies. |
| Reservation Management | Manage reservations, check-ins, departures and reservation exceptions. |
| Financial Management | Review payments, process eligible refunds, reconcile transactions and generate financial reports. |
| Access and Equipment | Manage authorized gate overrides, monitor sensor status and review occupancy discrepancies. |
| Administration | Manage employee accounts, permissions and audit records. |

**User Access**

Not every web portal user should have access to the same functions:

- Parking operators manage their facilities, parking availability and pricing.
- Attendants verify reservations and handle authorized gate exceptions.
- Finance personnel review transactions, refunds and financial reports.
- System administrators manage user roles, permissions and system access.
- Garage owners review approved business and operational reports.

Emma Wilson (Web Application Team Lead) will oversee development of the web portal and coordinate with the other teams to ensure that the information displayed by the applications matches the data processed by the backend.

### 2.4 High-Level System Architecture

Although drivers and parking operators use different applications, both applications will communicate with the same backend and database.

This shared architecture ensures that the information displayed to drivers matches what operators see. For example, when a driver reserves parking, the operator should be able to view that reservation and the available capacity should be updated accordingly.

The diagram below shows how the platform components communicate.

```mermaid
flowchart TD
    M[Driver Mobile Application] --> B[Shared Backend and API]
    W[Operator Web Portal] --> B
    B --> DB[(Central Database)]
    B --> P[Stripe Payments]
    B --> L[Mapping and Location Services]
    B --> N[SMS and Push Notifications]
    B --> I[Compatible Sensors, Scanners and Gate Controllers]
```

<sub>**Figure 2.** High-level system architecture of the Smart Parking Platform.</sub>

Bob Carter (Lead Solutions Architect) will oversee the system architecture, while Carol Reed (Backend/API Team Lead) will lead backend development. The remaining development teams will be responsible for their respective applications and external service integrations.

### 2.5 Evaluation of Existing Software Solutions

Before developing the Smart Parking Platform, I wanted to look at some of the parking solutions that are already available. A lot of these platforms offer similar features to what we are proposing.

I wanted to understand what these platforms do well, some of their limitations and what we could consider doing differently with our platform.

| Existing Solution | Strengths | Limitations | Opportunity for Our Platform |
|---|---|---|---|
| [ParkMobile](https://parkmobile.io/parking-providers/integrations) ([B01](https://parkmobile.io/parking-providers/integrations)) | Digital payments, parking availability, payment processors and access-control integrations. | Available integrations depend on a facility's systems and selected services. | Review equipment compatibility and how accurately parking availability can be tracked. |
| [PayByPhone](https://support.paybyphone.com/hc/en-001/articles/44058151082641-Reservation-Parking-FAQs) ([B02](https://support.paybyphone.com/hc/en-001/articles/44058151082641-Reservation-Parking-FAQs)) | Reservations, upfront pricing and digital parking passes at participating facilities. | Reservation availability is limited to select locations; facility options and policies vary. | Explore session changes or extensions where the facility and its policies allow them. |
| [SpotHero](https://spothero.com/faq) ([B03](https://spothero.com/faq)) | Prepaid parking reservations and facility-specific instructions for entry. | Its FAQ describes reservation passes and arrival instructions but does not promise an individually assigned stall. | Combine reservations with verified facility inventory and occupancy data. |
| [ParkWhiz](https://help.parkwhiz.com/support/solutions/articles/60001010474-i-need-to-stay-longer-how-do-i-extend-my-parking-) ([B04](https://help.parkwhiz.com/support/solutions/articles/60001010474-i-need-to-stay-longer-how-do-i-extend-my-parking-)) | Prepaid reservations, parking passes and an extension option at some locations. | Extensions are not available at every location; additional time may need to be paid for on site. | Allow in-app extensions and additional charges when facility policies permit them. |
| [Passport](https://www.passportinc.com/product/platform/) ([B05](https://www.passportinc.com/product/platform/)) | Mobile payments, parking enforcement, permitting and parking-management tools. | Its platform also covers broader curb-management and enforcement functions outside this project's scope. | Focus the initial release on participating-garage operations and verified occupancy. |

**Opportunities for Differentiation**

From looking at these solutions, I noticed that a lot of the features we are proposing are already available. This includes finding parking, making reservations and paying digitally.

For our platform, I would like to focus on connecting the entire parking process, from when the driver searches for parking to when they leave the garage.

Some areas I would pay more attention to are:

- Keeping parking availability accurate using reservation records and sensor information.
- Handling unsuccessful payments, cancellations, refunds and overstays.
- Giving parking operators the information and tools they need to manage their facilities.
- Planning for situations where sensors, gate equipment or external services stop working.

Based on the information I found, these are areas I would pay more attention to when planning our platform. I would still need to speak with parking operators and test the proposed features before deciding whether our platform offers an advantage over existing options.

## 3. Functional Requirements

The functional requirements describe what the Smart Parking Platform should be able to do. When putting together these requirements, I considered the different types of users, how they would interact with the mobile and web applications, and the processes that would need to take place in the background.

I will use these requirements to develop the use cases, organize the work and determine what needs to be tested.

- FR1: The system shall allow drivers to create an account and save their basic vehicle information. Returning drivers shall be able to sign in and recover their account securely.

- FR2: The system shall verify each new driver account by sending a verification code through SMS.

- FR3: The system shall allow drivers to use their current location to search for nearby parking facilities.

- FR4: The system shall show drivers current parking availability, parking rates, operating hours and available parking types for each facility.

- FR5: The system shall allow drivers to reserve available parking for a selected arrival and departure time.

- FR6: The system shall temporarily hold the selected parking capacity during checkout to prevent overbooking.

- FR7: The system shall allow drivers to make digital payments through Stripe using the supported payment methods.

- FR8: The system shall generate a QR entry credential after payment and reservation availability have been confirmed.

- FR9: The system shall provide directions to the selected parking facility through a supported mapping and location service.

- FR10: The system shall allow drivers to check in at a parking facility by scanning their reservation QR code at the entrance.

- FR11: The system shall update the reservation from Reserved to Checked-In after verified entry and update the facility's occupancy information.

- FR12: The system shall allow drivers to extend an active parking session when additional time and parking capacity are available and the facility permits extensions.

- FR13: The system shall process any additional payment required when a driver extends a parking session.

- FR14: The system shall allow drivers to view their previous parking sessions, transactions and reservations.

- FR15: The system shall allow drivers to generate and download PDF receipts for previous parking transactions.

- FR16: The system shall allow parking operators to create, view, update and remove facility information when permitted. This includes parking capacity, parking types, operating hours, floors and sensor maps.

- FR17: The system shall allow parking operators to create and manage dynamic pricing rules based on conditions such as demand and current occupancy.

- FR18: The system shall allow authorized operators and finance personnel to view and export garage occupancy and revenue reports.

- FR19: The system shall allow authorized attendants to manually open a parking gate when the QR check-in process fails or when there is an issue with vehicle departure.

- FR20: The system shall record gate overrides, including the employee responsible, time, vehicle information, reason for the override and outcome.

- FR21: The system shall allow administrators to manage user roles and permissions and suspend or revoke employee access using role-based access controls.

- FR22: The system shall automatically expire reservations when drivers do not check in within the configured grace period and return the unused reserved capacity to the available inventory.

- FR23: The system shall automatically notify drivers when their active parking session is approaching its expiration time and allow them to return to the application to extend their session when permitted.

- FR24: The system shall allow drivers to cancel eligible reservations before checking in.

- FR25: The system shall allow authorized parking operators to configure cancellation policies, refund policies, arrival grace periods and overstay policies.

- FR26: The system shall process eligible refunds through Stripe and record the status of each refund.

- FR27: The system shall record and verify vehicle departures through supported garage equipment or confirmation by an authorized employee.

- FR28: The system shall close the parking session and update the facility's occupancy information after the vehicle's departure has been verified.

- FR29: The system shall identify when a driver overstays their parking session and calculate any additional charges based on the facility's published pricing policy.

- FR30: The system shall review and reconcile failed, delayed, duplicate or uncertain payment transactions.

- FR31: The system shall release abandoned checkout holds after the configured timeout and once the payment status has been resolved.

- FR32: The system shall notify drivers of cancellations, refunds, overstays and completed parking sessions.

- FR33: The system shall allow authorized personnel to review and resolve discrepancies between the garage's physical occupancy and the occupancy recorded by the system.

### 3.1 Business Rules

The business rules below define how the platform should handle reservations, payments, vehicle activity and operational exceptions. These rules help keep reservation capacity, physical occupancy and transaction records consistent across the mobile application, web portal and connected services.

- The checkout hold is initially 10 minutes and the arrival grace period is 15 minutes. Both are configurable. An uncertain payment must be reconciled before retrying the charge or releasing the hold.
- Users can sign in and recover their account securely. The authentication stories include these checks.
- Reserved capacity and physical occupancy are not the same. The system must not count the same capacity twice when a driver checks in.
- A vehicle is still occupying space when its paid time expires. The platform will not release occupied capacity until departure is verified.
- The operator will publish cancellation, refund, no-show and overstay policies before checkout. Canceling an eligible reservation invalidates its QR credential and releases reserved capacity once.
- Verified duplicate charges and reservations the garage cannot honor qualify for a refund. Other refunds, including early departure and no-shows, follow the facility policy.
- Gate overrides require authorized access and an audit record. If equipment is offline, the garage follows its approved local procedure. Unconfirmed entry or exit does not change verified occupancy.
- Sensor information older than 60 seconds is flagged as stale. New reservations should not be made against unconfirmed capacity.

## 4. Non-Functional Requirements

The functional requirements explain what the platform should do. The non-functional requirements describe how it should operate. Because the platform handles payments, personal information and garage equipment, I paid particular attention to security, reliability, performance and compatibility.

- NFR1: Authentication - The system shall require users to authenticate before accessing protected driver, operator, finance or administrative functions.

- NFR2: Authorization - The system shall use role-based access control to restrict system functions based on each user's role.

- NFR3: Connectivity - The system shall require network connectivity for functions that depend on real-time parking information, payments and communication with external services. Unavailable, outdated or uncertain information shall be clearly identified.

- NFR4: Hardware Compatibility - The system shall support compatible parking sensors, QR scanners, gate controllers and other approved hardware.

- NFR5: Data Consistency - The system shall maintain consistent reservation, payment, check-in, departure, occupancy and parking availability information across both applications.

- NFR6: Security - The system shall protect sensitive information through encryption during transmission and storage.

- NFR7: Payment Security - The system shall process digital payments through Stripe and avoid storing unnecessary payment card information.

- NFR8: Usability - The driver mobile application shall provide a clear and easy-to-navigate interface for finding, reserving, paying for and managing parking sessions.

- NFR9: Administrative Usability - The operator web portal shall organize its functions into modules that allow authorized personnel to easily manage their day-to-day responsibilities.

- NFR10: Mobile Compatibility - The mobile application shall operate on supported mobile devices that provide internet access, location services, QR-code display and push-notification support.

- NFR11: Web Compatibility - The operator web portal shall operate on the supported versions of modern web browsers.

- NFR12: Integration - The system shall support communication with external payment, mapping, notification, sensor, scanner and gate-control services.

- NFR13: Auditability - The system shall maintain records of administrative actions, including gate overrides, access-control changes, policy changes and reconciliation activities.

- NFR14: Scalability - The system shall be designed to support an increase in users, parking facilities, reservations and connected devices without requiring a complete redesign of the platform.

- NFR15: Maintainability - The system shall allow authorized personnel to update facility information, pricing rules and configurable settings without rebuilding the application. External integrations shall be maintainable without requiring a complete redesign.

- NFR16: Privacy - The system shall access driver location information only when needed for a location-based feature and when the driver has granted permission. Data retention and access shall follow the approved policies.

- NFR17: Reliability - The system shall preserve previously completed reservation, payment, check-in, departure and administrative transaction records when an external service becomes temporarily unavailable.

- NFR18: Availability - The proposed system availability target is 99.99% during the supported operating periods of participating parking facilities. Availability shall be measured against the total supported operating time.

- NFR19: Accessibility - The system shall support accessible navigation, readable content, screen reader labels and keyboard access where applicable. Applicable WCAG 2.2 Level AA criteria will be used when reviewing the interfaces.

- NFR20: Recovery - The system shall support recovery after a service interruption, identify uncertain payment and occupancy information, and allow discrepancies to be reconciled before affected operations resume.

- NFR21: Performance - The system shall meet the proposed map search and transaction integrity targets in Section 8.2.3.

**Requirements to Confirm Before Release**

Some of these requirements will need further clarification from the parking operator and our development teams before release.

These include:

- Supported mobile devices, operating systems and web browsers.
- Data retention periods for account, transaction and audit records.
- Applicable city ordinances and regulations.
- Accessibility and payment security requirements.
- How system availability and recovery will be measured.

Grace Bennett (Quality Assurance & Testing Team Lead) will work with the development teams to establish how these requirements will be tested.

Although Stripe will be responsible for processing our payments, we will still need to review the payment security requirements that apply to our platform.

## 5. Use Cases

I organized the use cases into four categories to show how drivers, operators and automated services interact with the platform.

- Category A: Driver and Mobile Application Interactions
- Category B: Parking Facility and Administrative Interactions
- Category C: Automated Platform Services
- Category D: Parking Session Lifecycle

Each use case identifies who or what starts the interaction, the conditions, the steps and the expected outcome. I used them to organize the backlog, identify dependencies and plan acceptance checks.

**Category A: Driver and Mobile Application Interactions**

### UC-01: User Account Registration and Profile Setup

- Actor: Driver
- Precondition: The mobile application is installed on the driver's device and the device has internet access.

Steps:

1. The driver launches the mobile application and selects "Register New Account".
2. The driver enters an email address, password, phone number, vehicle license plate and vehicle category.
3. The system checks the information and whether the email address is already associated with an account.
4. The system sends a verification code to the driver's phone through SMS.
5. The driver enters the verification code.
6. The system validates the code and activates the account.

Postcondition: The driver's account is active, the vehicle information is saved and the driver is logged into the application.

**Alternative Flow:** Returning drivers can sign in using their existing account information. If a driver forgets their password, the system provides a secure account recovery process that verifies their identity before allowing them to reset their password.

### UC-02: Real-Time Interactive Parking Map Search

- Actor: Driver
- Supporting System: Mapping and Location Service
- Precondition: The driver is authenticated, location services are enabled and the driver has granted location access.

Steps:

1. The driver opens the parking map.
2. The system retrieves the driver's current location.
3. The system searches for participating parking facilities near the driver's location.
4. The system retrieves current parking availability and published parking rates.
5. The system displays nearby facilities on an interactive map.
6. The driver selects a facility.
7. The system displays facility details such as parking availability, parking types, EV charging availability, ADA parking, height restrictions, operating hours and parking rates.

Postcondition: The driver can view nearby parking facilities and their current parking information.

If parking availability cannot be confirmed, the system identifies the information as unavailable or outdated and does not allow reservations against unconfirmed capacity.

### UC-03: Reserve Parking

- Actor: Driver
- Precondition: The driver is authenticated and the selected parking facility has confirmed reservable capacity for the requested time period.

Steps:

1. The driver selects a parking facility.
2. The driver enters the desired arrival time, departure time and parking type.
3. The system checks parking availability for the selected time period.
4. The system calculates the reservation cost.
5. The driver reviews the reservation details, pricing and facility policies.
6. The driver selects "Proceed to Checkout".
7. The system checks availability again and creates a temporary hold to prevent overbooking.
8. The system displays the checkout screen.

Postcondition: The requested parking capacity is temporarily held for the driver while payment is completed.

The initial checkout hold is 10 minutes. If the driver does not complete the payment within the configured time, the system releases the hold after confirming the payment status.

### UC-04: Process Digital Payment

- Actor: Driver
- Supporting System: Stripe Payment Service
- Precondition: The driver has an active temporary reservation hold and is on the payment screen.

Steps:

1. The driver selects a saved payment method or enters a supported payment method.
2. The system sends the payment request to Stripe.
3. Stripe processes the payment.
4. Stripe returns the transaction result to the system.
5. The system confirms that the payment went through and the garage can still honor the reservation.
6. The system records the successful transaction and confirms the parking reservation.
7. The system generates a unique QR entry credential for the reservation.

Postcondition: The payment is recorded as successful, the reservation is confirmed and the driver's QR entry credential is available in the application.

If payment fails, the system does not confirm the reservation. If the payment status is uncertain, the system checks the transaction before retrying the payment or releasing the hold. If the payment is successful but the garage cannot honor the reservation, the system initiates a refund.

### UC-05: Navigate to Parking Facility

- Actor: Driver
- Supporting System: Mapping and Location Service
- Precondition: The driver has a confirmed parking reservation and access to the supported navigation service.

Steps:

1. The driver opens the active reservation.
2. The driver selects "Navigate to Facility".
3. The system sends the facility location to the mapping and location service.
4. The mapping and location service provides routing information.
5. The application displays the directions or opens the supported navigation service.
6. The application keeps the QR entry credential accessible to the driver.

Postcondition: The driver has access to directions to the selected parking facility and the QR entry credential needed for check-in.

### UC-06: Check In at Parking Facility via QR Code

- Actor: Driver
- Supporting System: Facility QR Scanner and Gate Controller
- Precondition: The driver has a valid reservation and is at the parking facility entrance during the permitted arrival period.

Steps:

1. The driver presents the QR entry credential to the facility scanner at the entrance.
2. The scanner reads the QR credential and sends it to the system for validation.
3. The system checks that the reservation is valid, the driver has arrived during the permitted time, the vehicle information matches and the QR code has not already been used.
4. The system authorizes entry.
5. The system sends a command to the gate controller to open the gate.
6. The gate opens and the vehicle entry is verified through supported equipment or confirmation by an authorized attendant.
7. The system updates the reservation status from Reserved to Checked-In.
8. The system records the driver's arrival time.
9. The system updates the facility's occupancy information without counting the same parking capacity twice.

Postcondition: The driver's entry is confirmed and the parking session becomes active.

If the gate fails to open or vehicle entry cannot be verified, the system does not complete the check-in process. See UC-12 for manual assistance.

### UC-07: Extend Parking Reservation Duration

- Actor: Driver
- Supporting System: Stripe Payment Service
- Precondition: The driver has an active checked-in parking session and the facility permits parking extensions.

Steps:

1. The driver opens the active parking session.
2. The driver selects "Extend Parking Duration".
3. The driver chooses the amount of additional parking time.
4. The system checks whether the additional time and parking capacity are available.
5. The system calculates any additional payment required.
6. The driver reviews and confirms the extension.
7. The system temporarily holds the additional parking capacity while any required payment is processed.
8. The system processes the additional payment through Stripe when required.
9. The system updates the reservation expiration time after the payment and extension have been confirmed.
10. The system records the updated parking session and transaction information.

Postcondition: The parking session is extended and any additional payment is recorded.

If the extension cannot be accommodated or the payment fails, the original expiration time remains. Uncertain payments must be reconciled before the additional capacity is released or another payment is attempted.

### UC-08: View Reservation History and Download Receipts

- Actor: Driver
- Precondition: The driver is authenticated and has previous parking activity associated with their account.

Steps:

1. The driver opens "Parking History".
2. The system retrieves the driver's previous reservations and parking sessions.
3. The system displays previous parking sessions, transactions, reservations and applicable refund information.
4. The driver selects a specific transaction.
5. The system displays the transaction details.
6. The driver selects "Download Receipt PDF" when a receipt is available.
7. The system generates the requested PDF receipt.

Postcondition: The driver can view their previous parking activity and download available receipts.

**Category B: Parking Facility and Administrative Interactions**

### UC-09: Configure Facility and Parking Inventory

- Actor: Parking Facility Operator
- Precondition: The operator is authenticated and has permission to manage the parking facility.

Steps:

1. The operator opens "Facility Setup".
2. The operator enters the facility name, address, total capacity, operating hours, number of floors or zones and supported parking types.
3. The operator defines parking types such as Standard, Compact, EV and ADA.
4. The operator maps supported parking sensors to physical spaces or parking zones.
5. The operator saves the facility configuration.
6. The system validates the facility information and inventory configuration.
7. The operator confirms that the required equipment and parking inventory are ready for use.
8. The system publishes the facility so drivers can find it when searching for nearby parking.

Postcondition: The parking facility and its verified inventory configuration are available to drivers.

The operator can also view, update or remove facility information when permitted. Changes should not interfere with existing reservations or remove historical transaction records.

### UC-10: Configure Dynamic Pricing Rules

- Actor: Parking Facility Operator or Authorized Administrator
- Precondition: The user is authenticated and authorized to manage facility pricing and policies.

Steps:

1. The user opens "Rate Management".
2. The user creates a dynamic pricing rule or updates an existing facility policy.
3. For dynamic pricing, the user selects an occupancy threshold or another permitted pricing condition.
4. The user defines the price adjustment or updates the applicable facility policy.
5. The system checks the proposed changes against configured pricing limits and business rules.
6. The system alerts the user if the proposed changes violate a configured restriction.
7. The user activates the approved pricing rule or facility policy.
8. The system applies the changes to eligible reservations without changing the terms already accepted by drivers.

Postcondition: The approved dynamic pricing rule or facility policy is active for the selected parking facility.

Authorized personnel can also configure cancellation, refund, arrival grace period and overstay policies. These policies must be available to drivers before checkout.

### UC-11: Generate Garage Occupancy and Revenue Report

- Actor: Parking Facility Operator or Finance Personnel
- Precondition: The user is authenticated and has the appropriate reporting permissions.

Steps:

1. The user opens "Analytics & Reports".
2. The user selects a parking facility.
3. The user selects a reporting period.
4. The user selects the desired reporting metrics.
5. The system retrieves the required occupancy and transaction information.
6. The system calculates the requested metrics.
7. The system displays charts and summary information.
8. The user may export the report in a supported format.

Postcondition: The requested occupancy or revenue report is displayed and can be exported when needed.

### UC-12: Manual Gate Override

- Actor: Facility Attendant or Authorized Parking Operator
- Precondition: The user is authenticated, has permission to override the gate and the gate control system is available.

Steps:

1. The attendant identifies a driver experiencing a gate, QR check-in or exit problem.
2. The attendant opens the "Gate Override" function.
3. The attendant enters the vehicle license plate and reviews the available reservation or session information.
4. The attendant records the reason for the override.
5. The system records the employee, time, vehicle information and reason for the action.
6. The attendant confirms the override.
7. The system sends the authorized command to open the gate and records the outcome.
8. The attendant verifies whether the vehicle actually entered or exited before the system makes any occupancy changes.

Postcondition: The gate override and its outcome are recorded in the system audit log.

If the physical gate or connected equipment is unavailable, the garage follows its approved local procedure. Occupancy information is only updated after entry or departure has been verified.

### UC-13: Manage Users and Role-Based Access Control

- Actor: System Administrator
- Precondition: The administrator is authenticated and authorized to manage system access.

Steps:

1. The administrator opens "User & Access Control".
2. The administrator searches for an employee or administrative user.
3. The system displays the user's current role and permissions.
4. The administrator modifies the user's role or permissions when necessary.
5. The administrator may suspend or revoke access when required.
6. The system updates the user's access permissions.
7. The system records the administrative change.

Postcondition: The user's permissions and account status are updated.

**Category C: Automated Platform Services**

### UC-14: Expire Unused Reservation and Release Inventory

- Trigger: The reservation grace period expires without a verified driver check-in.
- Precondition: The reservation start time has passed by the configured grace period and the driver's entry has not been confirmed.

Steps:

1. The system identifies reservations that have passed the permitted arrival grace period.
2. The system verifies that no successful check-in occurred and that there are no pending entry events requiring further review.
3. The system changes the reservation status to No-Show / Expired.
4. The system invalidates the reservation's QR credential.
5. The system releases the unused reserved parking capacity once.
6. The system applies the facility's published no-show policy.
7. The system records the expiration event.
8. The system sends an expiration notification to the driver.

Postcondition: The unused reservation is closed and the previously reserved parking capacity is released.

The initial arrival grace period is 15 minutes. If vehicle entry is uncertain, the system flags the reservation for reconciliation before releasing the reserved capacity.

### UC-15: Send Parking Expiration Warning

- Trigger: An active parking session reaches the configured expiration-warning threshold.
- Supporting System: Apple Push Notification Service and Firebase Cloud Messaging
- Precondition: The driver has an active checked-in parking session and notifications are enabled.

Steps:

1. The system monitors active parking session expiration times.
2. The system identifies a parking session that has reached the warning threshold.
3. The system creates an expiration warning message.
4. The system sends the notification through the appropriate mobile notification service.
5. The driver's device receives and displays the notification when delivery succeeds.
6. The system records the notification event and any available delivery information.

Postcondition: An expiration warning is sent, allowing the driver to return to the application and extend their session when permitted.

The proposed warning threshold is 15 minutes before the parking session expires, as established in the Quality Management section.

**Category D: Parking Session Lifecycle**

### UC-16: Cancel Parking Reservation

- Actor: Driver
- Precondition: The driver has a confirmed reservation and has not checked in.

Steps:

1. The driver opens the reservation.
2. The system displays the cancellation policy and any eligible refund.
3. The driver selects the option to cancel the reservation.
4. The system verifies the current reservation status and cancellation eligibility.
5. The driver confirms the cancellation.
6. The system rechecks eligibility, cancels the reservation and invalidates the QR credential.
7. The system releases the unused reserved parking capacity once.
8. The system sends a cancellation confirmation and initiates an eligible refund.

Postcondition: The reservation is canceled, the reserved capacity is released and any eligible refund is tracked.

If the reservation is not eligible for cancellation, the system informs the driver and the reservation remains active.

### UC-17: Process Parking Refund

- Actor: Finance Personnel or Authorized Automated Process
- Supporting System: Stripe Payment Service
- Precondition: An eligible refund has been identified based on the original transaction and applicable business rules.

Steps:

1. The system checks the original payment, refund eligibility and any previous refunds associated with the transaction.
2. The authorized user or automated process submits the refund request to Stripe with a unique idempotency key for that logical request. Retries reuse the same key.
3. The system checks the response from Stripe and records the refund status.
4. The system updates the associated transaction records.
5. The system notifies the driver of the refund status.

Postcondition: The system records whether the refund succeeded, failed or remains pending. An unconfirmed refund must be reconciled before another attempt.

Verified duplicate charges and reservations that the garage cannot honor qualify for a refund. Other refunds are handled according to the facility's published policy.

### UC-18: Exit Facility and Complete Parking Session

- Actor: Driver
- Supporting System: Supported Facility Exit Equipment and Gate Controller
- Precondition: The driver has an active checked-in or overstay parking session.

Steps:

1. The driver approaches the facility exit.
2. The system identifies the active session and checks for additional charges.
3. The system handles outstanding charges according to the facility policy or refers them to an authorized attendant.
4. The system authorizes the gate to open when applicable.
5. Supported equipment or an authorized attendant confirms that the vehicle has departed.
6. The system records the departure, closes the session, updates occupancy once and records the transaction.
7. The driver can view the completed session, available receipts and any outstanding balance.

Postcondition: The session is closed and occupied capacity is released after departure is verified.

Opening the gate does not confirm departure. If departure cannot be verified, the system flags the session for review and keeps the capacity occupied.

### UC-19: Manage Parking Overstay

- Actor: Automated System and Driver
- Supporting System: Stripe Payment Service
- Precondition: The paid parking time has ended and the vehicle departure has not been confirmed.

Steps:

1. The system identifies the overstay and updates the session status.
2. The system continues to count the parking capacity as occupied.
3. The system calculates any additional charges based on the facility's published overstay policy.
4. The system sends an overstay notification to the driver.
5. The driver can review and pay any applicable additional charges through the application.
6. The system records the payment status or outstanding balance for reconciliation.

Postcondition: The overstay and any additional charges are recorded. The parking capacity remains occupied until the vehicle departure is verified.

### UC-20: Reconcile Parking Occupancy and Payment Exceptions

- Actor: Authorized Parking Operator or Finance Personnel
- Supporting System: Stripe Payment Service and Supported Facility Equipment
- Precondition: A payment or occupancy discrepancy has been identified and flagged by the system.

Steps:

1. The authorized user opens the flagged discrepancy.
2. The user reviews the affected reservation, equipment events or payment records.
3. The system checks the available payment provider records and confirmed vehicle entry and exit information.
4. The user reviews the information and determines whether a correction can be verified.
5. The authorized user records the correction and the reason for the change.
6. The system updates the affected records and saves the action in the audit log.
7. If the discrepancy cannot be resolved, the system keeps it flagged for further review.

Postcondition: The discrepancy is resolved or remains flagged for follow-up.

Parking operators and finance personnel can only review and correct records within their authorized responsibilities. Unconfirmed payment or occupancy information must not be treated as verified.

### 5.1 Parking Reservation and Session Lifecycle

After developing the use cases, I wanted to show how the different stages of the parking process connect to each other. I split the lifecycle into checkout and reservation, followed by active parking and exit.

The first diagram shows checkout, reservation, cancellation and no-show handling.

![Flow from parking selection through reservation confirmation, with payment and capacity exceptions](images/parking_reservation_lifecycle.png)

<sub>**Figure 3a.** Checkout, payment, reservation, cancellation and no-show flow.</sub>

The next diagram follows a confirmed reservation through parking and departure.

![Flow for verified entry, session extensions, overstay handling, and verified departure](images/parking_session_lifecycle.png)

<sub>**Figure 3b.** Active parking, extensions, overstay handling and verified exit.</sub>

One of the most important things to consider throughout this process is the difference between reserved parking capacity and physical occupancy. A reservation can be canceled or expire before the driver arrives, allowing unused reserved capacity to be released. Once the vehicle has entered the garage, capacity remains occupied until departure is verified.

I would use these diagrams when planning development because they show how features depend on each other. The system must confirm a reservation and payment before issuing a QR code, and verify departure before returning occupied capacity to inventory.

## 6. Work Breakdown Structure, Agile Estimation, and Project Schedule

### 6.1 Estimation Approach

I used a three-level Work Breakdown Structure to divide the platform into manageable pieces. Level 1 is the platform, level 2 covers its main parts and level 3 lists the features and tasks.

I estimated the level 3 feature tasks using the Fibonacci scale (1, 2, 3, 5, 8 and 13). The points compare relative complexity, risk and effort; they are not hours.

I used Navigate to Parking Facility (Use Case 5) as the one-point baseline. It mainly sends the selected facility location to the mapping service and displays the route. I estimated the other features relative to this one.

### 6.2 Three-Level Work Breakdown Structure

```mermaid
flowchart LR
    P["1.0 Smart Parking Platform"]

    P --- A["1.1<br/>Driver Account and Access"]
    A --- A1["1.1.1<br/>Registration, Authentication and<br/>Profile Setup — 3 SP"]

    P --- B["1.2<br/>Parking Discovery and Reservation"]
    B --- B1["1.2.1<br/>Interactive Parking Map Search<br/>— 5 SP"]
    B --- B2["1.2.2<br/>Reservation and Temporary Capacity Hold<br/>— 5 SP"]
    B --- B3["1.2.3<br/>Navigate to Parking Facility<br/>— 1 SP"]

    P --- C["1.3<br/>Payment and Parking Session Management"]
    C --- C1["1.3.1<br/>Digital Payment and QR Credential<br/>— 8 SP"]
    C --- C2["1.3.2<br/>Extend Parking Duration — 5 SP"]
    C --- C3["1.3.3<br/>Parking History and Receipts — 3 SP"]
    C --- C4["1.3.4<br/>Reservation Cancellation — 5 SP"]
    C --- C5["1.3.5<br/>Parking Refund — 5 SP"]
    C --- C6["1.3.6<br/>Parking Overstay Management<br/>— 5 SP"]

    P --- D["1.4<br/>Facility Operations and Hardware Integration"]
    D --- D1["1.4.1<br/>QR Check-In and Gate Control — 8 SP"]
    D --- D2["1.4.2<br/>Facility and Inventory Configuration<br/>— 8 SP"]
    D --- D3["1.4.3<br/>Manual Gate Override and Audit Logging<br/>— 5 SP"]
    D --- D4["1.4.4<br/>Verified Exit and Session Completion<br/>— 8 SP"]
    D --- D5["1.4.5<br/>Occupancy and Payment Reconciliation<br/>— 8 SP"]

    P --- E["1.5<br/>Operator, Reporting and Administration"]
    E --- E1["1.5.1<br/>Dynamic Pricing Rules — 8 SP"]
    E --- E2["1.5.2<br/>Occupancy and Revenue Reports — 5 SP"]
    E --- E3["1.5.3<br/>Users and Role-Based Access — 5 SP"]
    E --- E4["1.5.4<br/>Operator Portal and Policy Management<br/>— 5 SP"]

    P --- F["1.6<br/>Automated Platform Services"]
    F --- F1["1.6.1<br/>Reservation Expiration and Inventory Release<br/>— 5 SP"]
    F --- F2["1.6.2<br/>Expiration Warnings and Lifecycle Notifications<br/>— 5 SP"]

    P --- G["1.7<br/>Project Planning and Management"]
    G --- G1["1.7.1<br/>Project Acquisition and Charter"]
    G --- G2["1.7.2<br/>Requirements and Backlog Review"]
    G --- G3["1.7.3<br/>Schedule, Budget, Risk and Change Monitoring"]

    P --- H["1.8<br/>Architecture, Testing and Release"]
    H --- H1["1.8.1<br/>Architecture and Development Environments"]
    H --- H2["1.8.2<br/>Integration, Functional, Security and<br/>Performance Testing"]
    H --- H3["1.8.3<br/>Deployment Preparation and Handover"]

    P --- I["1.9<br/>Project Closure"]
    I --- I1["1.9.1<br/>Acceptance Review and Closure Report"]
    I --- I2["1.9.2<br/>Post-Project Maintenance Proposal"]

    classDef root fill:#183B56,color:#ffffff,stroke:#183B56
    classDef major fill:#DCEAF5,color:#183B56,stroke:#7194AF
    classDef feature fill:#F4F8FB,color:#233746,stroke:#A6B8C7
    classDef support fill:#F2F2F2,color:#333333,stroke:#AAAAAA

    class P root
    class A,B,C,D,E,F,G,H,I major
    class A1,B1,B2,B3,C1,C2,C3,C4,C5,C6,D1,D2,D3,D4,D5,E1,E2,E3,E4,F1,F2 feature
    class G1,G2,G3,H1,H2,H3,I1,I2 support
```

<sub>**Figure 4.** Three-level Work Breakdown Structure of the Smart Parking Platform.</sub>

Planning, architecture, testing and closure are included in the proposed 1,540 labor hours. Section 6.3 estimates the main use-case features; Section 7 breaks the work into smaller stories. These are different levels of estimation, so their points should not be added together.

### 6.3 Story Point Estimation

| WBS ID | Work Package | Story Points | Reason for Estimate |
|---|---|---:|---|
| 1.1.1 | User Registration and Profile Setup | 3 | Includes creating an account, saving vehicle information, checking the user's information, and sending an SMS code. |
| 1.2.1 | Real-Time Interactive Parking Map Search | 5 | Uses the driver's location, searches nearby facilities, and shows current availability, rates, hours, and parking types. |
| 1.2.2 | Reserve Parking and Temporary Capacity Hold | 5 | Checks availability, calculates the cost, and holds the parking capacity while the driver completes checkout. |
| 1.2.3 | Navigate to Parking Facility | 1 | Baseline: Mainly sends the facility location to the mapping service and displays the directions that are returned. |
| 1.3.1 | Process Digital Payment and Generate QR Credential | 8 | Uses Stripe to process digital payments, records the transaction, confirms the reservation, and creates the QR entry credential. |
| 1.3.2 | Extend Parking Reservation Duration | 5 | Checks if more time and parking capacity is available, calculates the extra cost, processes payment, and updates the reservation. |
| 1.3.3 | View Reservation History and Download Receipts | 3 | Retrieves previous parking sessions and transactions and creates a PDF receipt when the driver requests one. |
| 1.3.4 | Cancel Parking Reservation | 5 | Checks cancellation eligibility and releases reserved capacity once. |
| 1.3.5 | Process Parking Refund | 5 | Verifies the original payment, refund eligibility and provider result. |
| 1.3.6 | Manage Parking Overstay | 5 | Calculates applicable charges while retaining the occupied status. |
| 1.4.1 | QR Check-In and Gate Control Integration | 8 | Checks the QR code, communicates with the gate system, verifies entry, and updates the reservation and occupancy. |
| 1.4.2 | Configure Facility and Parking Inventory | 8 | Allows operators to enter facility information, set up floors or zones, parking types, and map supported sensors. |
| 1.4.3 | Manual Gate Override and Audit Logging | 5 | Allows an authorized employee to open the gate and records the employee, vehicle, time, reason and outcome. |
| 1.4.4 | Verify Exit and Complete Session | 8 | Connects the exit equipment, session status and occupancy update. |
| 1.4.5 | Reconcile Occupancy and Payment Exceptions | 8 | Checks the equipment and payment records and records corrections. |
| 1.5.1 | Configure Dynamic Pricing Rules | 8 | Allows operators to set pricing rules based on demand or occupancy and checks the rules against pricing limits. |
| 1.5.2 | Generate Occupancy and Revenue Reports | 5 | Retrieves parking and transaction information, calculates the requested results, and allows reports to be exported. |
| 1.5.3 | Manage Users and Role-Based Access Control | 5 | Allows administrators to change roles and permissions, remove access when needed, and record the change. |
| 1.5.4 | Operator Portal and Policy Management | 5 | Provides the additional management interfaces and authorized facility policies. |
| 1.6.1 | Expire Unused Reservations and Release Inventory | 5 | Finds reservations that passed the grace period, closes them, returns the parking capacity, and notifies the driver. |
| 1.6.2 | Send Expiration and Lifecycle Notifications | 5 | Monitors session time and sends warnings and other lifecycle updates. |
| **Total** | | **115** | |

### 6.4 Project Schedule and Task Dependencies

I planned the project over 12 weeks, from September 14 to December 4, 2026, in six two-week sprints. November 26 and 27 are planned non-working days.

The dates in the table represent work windows rather than full-time assignments. Different teams can work at the same time. A finish-to-start (FS) dependency requires the predecessor to be finished before the next activity begins. A start-to-start (SS) relationship allows work to overlap; where a specific intermediate result is needed, I identified that readiness condition separately.

| WBS ID | Work Package | Start–Finish (2026) | Dependency | Lead |
|---|---|---|---|---|
| 1.7.1 | Acquisition and charters | 09-14–09-18 | None | Alice Morgan |
| 1.7.2 | Requirements and backlog review | 09-14–09-18 | 1.7.1 (SS) | Alice Morgan |
| 1.7.3 | Schedule, cost, and risk monitoring | 09-14–12-04 | Throughout the project | Alice Morgan |
| 1.8.1 | Architecture and environments | 09-14–09-18 | 1.7.2 (SS) | Bob Carter |
| 1.1.1 | Registration and profile | 09-14–10-09 | Initial account design; registration in S1, recovery in S2 | Carol Reed |
| 1.5.3 | User access and permission changes | 09-14–10-09 | Initial access in S1; changes in S2 | Carol Reed |
| 1.2.1 | Map search (sample S1; live check S3) | 09-17–10-23 | 1.8.1 (SS); live availability after facility and telemetry readiness | Henry Davis |
| 1.2.2 | Reservation hold and consistency | 09-21–10-09 | Initial account and map ready; hold in S1, consistency in S2 | Carol Reed |
| 1.3.1 | Payment and QR credential | 09-23–09-25 | Initial hold ready, 1.2.2 (SS); further transaction checks in 1.4.5 | Isabel Clark |
| 1.2.3 | Directions to garage | 09-28–09-28 | 1.3.1 (FS) | Henry Davis |
| 1.4.2 | Facility configuration and sensors | 09-28–10-23 | Initial operator access; setup S2, live display S3 | Emma Wilson |
| 1.5.4 | Operator portal and policies | 09-28–10-09 | Initial operator access; final policy rules verified before feature acceptance | Emma Wilson |
| 1.3.4 | Cancellation | 09-28–10-09 | Initial policy, hold and payment capabilities; final policy validation before acceptance | Carol Reed |
| 1.6.1 | No-show expiry and inventory release | 09-28–10-09 | Initial reservation hold and payment ready; final policy validation before acceptance | Carol Reed |
| 1.4.5 | Payment and occupancy reconciliation | 09-28–11-20 | Payment checks S2; occupancy after entry/exit; diagnostics S5 | Carol Reed |
| 1.3.5 | Refunds | 10-12–10-23 | 1.3.4 (FS); payment reconciliation foundation ready | Isabel Clark |
| 1.4.1 | QR entry and check-in | 10-12–10-16 | 1.3.1 (FS); facility and sensor setup ready | Frank Ellis |
| 1.3.3 | History and receipts | 10-12–10-23 | 1.3.1 (FS); exit validation staged in S3 | Dan Brooks |
| 1.3.2 | Session extension | 10-19–10-23 | 1.4.1 (FS) | Carol Reed |
| 1.4.3 | Manual override and audit logging | 10-19–10-23 | 1.4.1 and 1.5.3 (FS) | Frank Ellis |
| 1.4.4 | Verify exit and complete session | 10-19–10-23 | 1.4.1 (FS) | Frank Ellis |
| 1.5.1 | Dynamic pricing | 10-26–11-06 | 1.4.2 and 1.5.4 (FS) | Emma Wilson |
| 1.3.6 | Overstay charges | 10-26–11-06 | 1.4.4 and 1.5.4 (FS) | Isabel Clark |
| 1.6.2 | Expiration and lifecycle notifications | 10-26–11-06 | Applicable cancellation, refund, exit and overstay events; staged overlap | Dan Brooks |
| 1.5.2 | Reports and remaining analytics | 10-26–12-01 | 1.4.1 and 1.4.4 (FS); staged S4–S6 | Emma Wilson |
| 1.8.2 | Integration, functional, security, accessibility, usability, recovery and performance testing | 09-14–12-02 | Test each feature; final review after analytics | Grace Bennett |
| 1.8.3 | Deployment preparation and handover | 11-23–12-04 | Prepare in parallel; release after readiness | Bob Carter |
| 1.9.1 | Acceptance review and closure | 11-23–12-04 | Final decision after testing and handover review | Alice Morgan |
| 1.9.2 | Maintenance proposal | 11-23–12-04 | Alongside closure review | Alice Morgan |

Sprint 1 uses sample facility data for the driver map and test checkout. The checkout flow should show sample terms only; the garage must confirm its actual policies before feature acceptance. Facility configuration and initial sensor connections are planned for Sprint 2. In Sprint 3, I would verify the live map and occupancy display using current facility information. The team would complete the remaining transaction checks before relying on the payment and gate integrations.

The diagram shows the main dependencies between features. Entry depends on a valid reservation, confirmed payment and ready facility equipment. Cancellation and refund work can happen alongside entry and exit development. Grace would review each sprint's acceptance checks, and the final release decision would follow integration testing and a handover review.

```mermaid
flowchart LR
    A[Account access and sample map] --> H[Initial reservation hold]
    H --> P[Test payment and QR credential]
    P --> C[Cancellation and refund workflow]
    POLICY[Authorized facility policies] --> C
    F[Facility inventory and initial equipment setup] --> LIVE[Live map and occupancy verification]
    F --> G[Verified entry]
    P --> G
    G --> X[Verified exit and session completion]
    G --> EXT[Session extension]
    G --> O[Overstay detection and charges]
    POLICY --> O
    C --> R[Payment and occupancy reconciliation]
    X --> R
    O --> N[Lifecycle alerts]
    C --> N
    X --> N
    R --> REP[Reports and final analytics]
    LIVE --> Q[Final acceptance checks]
    EXT --> Q
    REP --> Q
    N --> Q
    Q --> D[Release and acceptance decision]
    classDef main fill:#DCEAF5,color:#183B56,stroke:#7194AF
    classDef gate fill:#183B56,color:#ffffff,stroke:#183B56
    class A,H,P,C,POLICY,F,LIVE,G,X,O,EXT,R,REP,N main
    class Q,D gate
```

<sub>**Figure 5.** Main feature dependencies and proposed release-readiness checks.</sub>

I would use the schedule table to review the specific dates and predecessors for each work package.

### 6.5 Project Milestones

| Target Date | Planned Milestone | What Needs to Be Ready |
|---|---|---|
| 09/18/2026 | Requirements and Planning Baseline | Scope, requirements, backlog, architecture outline, and estimates reviewed. |
| 09/25/2026 | Core Driver Functions | Account access, sample-data search, reservation hold, test payment, and QR pass connected. |
| 10/09/2026 | Facility Setup and Data Integrity | Facility setup, initial sensor connectivity, operator access, policies and transaction checks ready for integration. |
| 10/23/2026 | Payment and Parking Entry/Exit Integration | Facility data, payment, QR check-in, extension, refund, receipt and verified exit checked together. |
| 11/20/2026 | Operational Features | Main pricing, reconciliation, notifications and reporting functions ready for final checks. |
| 12/01/2026 | Final Analytics | Remaining planned reports ready for final review. |
| 12/02/2026 | Release Readiness | Required integration and acceptance tests reviewed; deployment and rollback material ready. |
| 12/04/2026 | Final Smart Parking Platform Delivery | Final delivery and acceptance decision. |

I would mark a milestone complete only after reviewing its required evidence. Final delivery depends on the sponsor and garage representative accepting the platform.

### 6.6 Gantt Chart

This Gantt chart shows the work-package dates and leads from Section 6.4 alongside the six sprints and eight milestones in Section 6.5. The schedule table provides the full testing scope and dependencies.

![Smart Parking Platform Project Gantt Chart](images/project_gantt.png)

<sub>**Figure 6.** Proposed project schedule showing work packages, sprint allocations and project milestones.</sub>

## 7. Agile Backlog and Sprint Planning

### 7.1 Product Backlog Overview

The Jira backlog has 48 stories across four epics; I selected 13 for Sprint 1 and left 35 in the product backlog. I added nine lifecycle stories, tracked separately from Jira issue IDs, to cover the full parking process. The 57 stories total 235 points and retain the existing IDs and estimates where applicable.

The Jira board and backlog screenshots show how the Sprint 1 work fits into the overall backlog.

### 7.2 Sprint 1 Planning

For Sprint 1, I selected 13 stories totaling 49 points. I called it Sprint 1 — Smart Parking Foundation because it focuses on the features a driver needs to get started: account access, garage search, reservation holds, payment and QR passes.

I selected 4 Login & Authentication stories worth 14 points, 5 UI stories worth 17 points, and 4 Backend stories worth 18 points. I prioritized these stories because they support each other. For example, a driver needs to create an account and find a garage before making a reservation. The platform also needs to hold the parking capacity during checkout, process the payment, and generate a QR pass after the reservation is confirmed.

For the initial garage map and detail cards, I would use sample facility data until the operator setup work is ready in a later sprint. This lets me build out the driver experience while the operator tools are being developed.

I would use the 49 points to set an initial sprint scope, then compare the workload with the team's capacity during sprint planning.

### 7.3 Jira Backlog and Sprint Evidence

I created the Scrum project in Jira, added the four epics, and imported all 48 stories. I then assigned each story to its matching epic and moved my 13 selected stories into Sprint 1. My Jira backlog shows the Sprint 1 goal, the 49-point estimate, and the 35 stories remaining in the product backlog.

Together, these screenshots show the Sprint 1 board and its place in the product backlog.

![Jira Sprint 1 planning board showing the 13 selected stories and 49 planned points](images/jira_sprint_1_board.png)

<sub>**Figure 7.** Jira Sprint 1 board with 13 planned work items and a 49-point estimate.</sub>

![Jira Sprint 1 work items and total estimate](images/jira_sprint_1_work_items.png)

<sub>**Figure 8.** Jira Sprint 1 list showing all 13 planned work items and the 49-point total.</sub>

![Jira product backlog showing 35 remaining work items](images/jira_product_backlog.png)

<sub>**Figure 9.** Jira product backlog with 35 work items remaining after the Sprint 1 selection.</sub>

![Jira product backlog work items and story point estimates](images/jira_backlog_estimates.png)

<sub>**Figure 10.** Jira backlog list showing remaining driver, backend and reporting stories with estimates.</sub>

![Jira backlog continuation with remaining reporting work items](images/jira_reporting_backlog.png)

<sub>**Figure 11.** Jira backlog continuation showing reporting work items and their estimates.</sub>

![Jira final backlog items and total remaining work](images/jira_backlog_summary.png)

<sub>**Figure 12.** Final Jira backlog view showing the remaining work items and total estimate.</sub>

### 7.4 Complete Product Backlog

I kept the original story IDs and acceptance checks wherever they still apply. The actors in the stories describe who uses the platform, while Section 9 lists the nine project team members. The LIFE stories are new planning IDs, not Jira issue numbers. All stories are planned.

#### Login & Authentication — 6 Stories / 21 Points

**AUTH-01 / SCRUM-9: Driver Account Registration & License Plate Setup — 3 SP**

As a driver, I want to register my account and vehicle so that I can manage my parking reservations.

Acceptance: Validate required fields and duplicate email; save the vehicle against the correct account.

**AUTH-02 / SCRUM-10: SMS Account Verification — 3 SP**

As a driver, I want to verify my phone number with an SMS code so that I can activate my account.

Acceptance: Accept a valid unused code; reject invalid or expired codes and limit repeated attempts.

**AUTH-03 / SCRUM-11: Operator Web Portal Login & Role Access — 3 SP**

As an operator, I want to log in with my assigned role so that I can access permitted facility functions.

Acceptance: Authenticate the operator; reject requests outside the assigned role and facility.

**AUTH-04 / SCRUM-12: Forgot Password Email Recovery Link — 2 SP**

As a user, I want to recover my password through an email link so that I can regain access securely.

Acceptance: Issue a single-use expiring reset link without revealing whether an account exists; invalidate used links.

**AUTH-05 / SCRUM-13: Manage Employee Permissions and Accounts — 5 SP**

As an administrator, I want to modify or revoke employee permissions so that I can limit access to authorized staff.

Acceptance: Apply server-side role changes; deny revoked access on the next protected request and record the change.

**AUTH-06 / SCRUM-14: Secure API Authentication — 5 SP**

As a user, I want the system to verify my access so that other people cannot use my account data without permission.

Acceptance: Validate token signature, expiry and intended audience; reject expired or invalid tokens; authenticate returning drivers.

#### UI - Driver & Operator — 16 Stories / 54 Points

**UI-01 / SCRUM-15: Interactive GPS Garage Search Map — 5 SP**

As a driver, I want to search a map of nearby garages so that I can locate participating parking.

Acceptance: In Sprint 1, request location consent, display sample facilities, and explain denied permission or network failure. In Sprint 3, retrieve current facility and occupancy data, flag data older than 60 seconds, and prevent reservations against unconfirmed capacity.

**UI-02 / SCRUM-16: Garage Detail Cards (Rates, Capacity, ADA, EV) — 3 SP**

As a driver, I want to view facility details so that I can compare capacity, rates and parking types.

Acceptance: Display rates, hours, ADA/EV options and height restrictions; identify stale or unavailable occupancy.

**UI-03 / SCRUM-17: Spot Reservation Checkout Screen — 3 SP**

As a driver, I want to review a parking reservation at checkout so that I know the time, capacity hold and price.

Acceptance: Validate arrival before departure; display the total, disclosed facility policies and server-controlled hold expiry before payment.

**UI-04 / SCRUM-18: Digital Wallet Saved Credit Cards Screen — 3 SP**

As a driver, I want to use a saved payment method so that I can pay without re-entering card details.

Acceptance: Display only provider references and masked card details; show declined or pending payment without confirmation.

**UI-05 / SCRUM-19: Active Ticket Encrypted QR Pass Screen — 3 SP**

As a driver, I want to display my active QR pass so that I can present a valid entry credential.

Acceptance: Display the QR credential only after payment and reservation capacity are confirmed. Show the facility and validity period. Reject canceled or invalid credentials at validation.

**UI-06 / SCRUM-20: Directions to Parking Facility — 1 SP**

As a driver, I want to open directions to the garage entrance so that I can reach the correct facility.

Acceptance: Pass the confirmed entrance coordinates to the supported mapping service; show address if routing is unavailable.

**UI-07 / SCRUM-21: Active Session Screen with Extend Parking Button — 3 SP**

As a driver, I want to view and extend my active session so that I can add permitted parking time.

Acceptance: Display current end time; update it only after capacity and additional payment are confirmed.

**UI-08 / SCRUM-22: Parking History List (Completed & Canceled Sessions) — 2 SP**

As a driver, I want to view completed and canceled sessions so that I can review my parking history.

Acceptance: Return only my own records; show status and payment/refund state without treating time expiry as vehicle exit.

**UI-09 / SCRUM-23: Download PDF Receipt Button — 2 SP**

As a driver, I want to download a receipt so that I can retain a payment record.

Acceptance: Download the selected transaction PDF; prevent access to another driver's receipt.

**UI-10 / SCRUM-24: Operator Facility Setup Dashboard — 5 SP**

As an operator, I want to configure my facility so that drivers can find valid parking inventory.

Acceptance: Create, read and update facility details; reject negative capacity and prevent deleting inventory with active bookings.

**UI-11 / SCRUM-25: Visual Floor Grid Editor for Sensor Mapping — 8 SP**

As an operator, I want to map sensors to floors and spaces so that occupancy corresponds to the correct inventory.

Acceptance: Validate capacity and unique sensor mappings; distinguish Standard, Compact, EV and ADA inventory.

**UI-12 / SCRUM-26: Rate Configuration UI for Base Hourly & Surge Rules — 5 SP**

As an operator, I want to configure base rates and surge rules so that I can manage published parking prices.

Acceptance: Validate configured limits; preview the rule and retain the price accepted for an existing reservation.

**UI-13 / SCRUM-27: Attendant Manual Gate Override Screen — 3 SP**

As an attendant, I want to request a manual gate override so that I can assist a driver whose valid entry or exit fails.

Acceptance: Require authorized access, plate and reason; show controller success or failure and record either result.

**UI-14 / SCRUM-28: User Role Management Screen for System Admins — 3 SP**

As an administrator, I want to manage employee roles so that I can grant or revoke permitted access.

Acceptance: Display current role; validate changes and show the recorded administrative outcome.

**UI-15 / SCRUM-29: Mobile Push Expiration Warning Banner (15 Mins) — 2 SP**

As a driver, I want to see an expiration warning so that I can return to extend my session.

Acceptance: Display the warning and end time; open the active session and handle disabled push permissions.

**UI-16 / SCRUM-30: Real-time Header Occupancy Gauge Widget — 3 SP**

As an operator, I want to view a current occupancy gauge so that I can recognize capacity and stale data.

Acceptance: Display last update time; flag telemetry older than 60 seconds and avoid reporting it as current.

#### Backend Processes — 16 Stories / 77 Points

**BE-01 / SCRUM-31: Reservation Hold and Capacity Control — 5 SP**

As a driver, I want my reservation held during checkout so that another driver cannot book the same parking capacity.

Acceptance: Enforce capacity in one database transaction; expire the configurable ten-minute hold once after payment verification and reject overbooking under concurrency.

**BE-02 / SCRUM-32: Stripe Payment Processing — 8 SP**

As a driver, I want to have my payment processed once so that a timeout does not produce a duplicate charge.

Acceptance: Use Stripe tokens instead of saving card details; check uncertain payment results before retrying the same logical payment with its original idempotency key ([B10](https://docs.stripe.com/api/idempotent_requests)). Use a new key for a genuinely new payment attempt, confirm parking capacity before issuing a pass, and reconcile uncertain results.

**BE-03 / SCRUM-33: Secure QR Credential Generation — 3 SP**

As a driver, I want a QR pass linked to my confirmed reservation so that I can enter the correct garage.

Acceptance: Bind a secure credential to the reservation, facility and validity period; reject tampering, replay and unpaid reservations.

**BE-04 / SCRUM-34: QR Check-In and Gate Control — 8 SP**

As a driver, I want to scan my QR pass at the gate so that I can enter the garage I booked.

Acceptance: Validate credential and arrival window; send an idempotent command and verify entry before check-in.

**BE-05 / SCRUM-35: Confirm Check-In and Update Occupancy — 3 SP**

As an operator, I want to record entry and update occupancy so that the session reflects confirmed entry.

Acceptance: Move Reserved to Checked-In once; update physical occupancy without subtracting the same reserved capacity twice.

**BE-06 / SCRUM-36: Parking Sensor Data Integration — 8 SP**

As an operator, I want to receive updates from parking sensors so that the availability shown matches what is happening in the garage.

Acceptance: Validate device identity and event ordering; deduplicate messages and flag telemetry older than 60 seconds.

**BE-07 / SCRUM-37: Calculate Extension Charges — 5 SP**

As a driver, I want to reserve and pay for additional time so that my session can extend safely.

Acceptance: Atomically validate extension capacity; charge once and retain the original end time if extension fails.

**BE-08 / SCRUM-38: Reservation Grace-Period Expiration — 5 SP**

As an operator, I want to identify reservations past their arrival grace period so that unused bookings can expire.

Acceptance: Use the configured grace period (initially 15 minutes); exclude checked-in sessions and resolve simultaneous check-in versus expiration atomically.

**BE-09 / SCRUM-39: Expired Reservation Capacity Release — 3 SP**

As an operator, I want to release unused reserved capacity so that the same inventory can be booked again.

Acceptance: Release a qualifying expired reservation once; retain the payment record and apply the disclosed no-show and refund policy.

**BE-10 / SCRUM-40: Parking Expiration Push Notification — 3 SP**

As a driver, I want to receive a warning before session expiry so that I have time to act.

Acceptance: Queue the alert 15 minutes before expiry; submit within 60 seconds and log acceptance separately from device delivery.

**BE-11 / SCRUM-41: Apply Occupancy-Based Pricing Rules — 8 SP**

As an operator, I want to evaluate occupancy pricing rules so that new quotes use the configured rate.

Acceptance: Evaluate current permitted data; reject conflicting rules and preserve an accepted checkout quote during its hold.

**BE-12 / SCRUM-42: Manual Gate Override Audit Log — 5 SP**

As an operator, I want a record of each manual gate override so that I can review who opened the gate and why.

Acceptance: Record authenticated employee, time, vehicle, facility, reason and outcome; prevent ordinary users from editing the log.

**BE-13 / SCRUM-43: PDF Receipt Generation — 3 SP**

As a driver, I want to generate a PDF transaction receipt so that I can verify my payment.

Acceptance: Include reservation, transaction, facility and charge breakdown; reconcile totals and label refunds separately.

**BE-14 / SCRUM-44: Validate Vehicle Information — 2 SP**

As a driver, I want to validate my vehicle information so that the correct vehicle is linked to my reservation.

Acceptance: Normalize and validate input length and characters; reject malformed input without assuming one universal plate format.

**BE-15 / SCRUM-45: Reservation and Database Consistency — 5 SP**

As an operator, I want reservation records to stay accurate when several people book at once so that we do not confirm conflicting reservations.

Acceptance: Test rollback, timeout and duplicate-event cases; preserve confirmed records and reconcile unresolved payment states.

**BE-16 / SCRUM-46: Employee Permission Change Log — 3 SP**

As an administrator, I want to audit permission changes so that access decisions remain traceable.

Acceptance: Record actor, target, timestamp and before/after permission values; restrict access to the audit record.

#### Reporting & Analytics — 10 Stories / 40 Points

**REP-01 / SCRUM-47: Daily, Weekly, and Monthly Garage Revenue Reports — 5 SP**

As a finance user, I want to view daily, weekly and monthly revenue so that I can review facility earnings.

Acceptance: Filter by permitted facility and period; reconcile successful charges and refunds to the source ledger.

**REP-02 / SCRUM-48: Hourly Floor Occupancy Heatmaps — 5 SP**

As an operator, I want to view hourly floor occupancy heatmaps so that I can identify busy periods.

Acceptance: Aggregate valid observations by facility-local time; display missing intervals rather than treating them as empty spaces.

**REP-03 / SCRUM-49: Dataset CSV / Excel Export Engine — 3 SP**

As a finance user, I want to export report data as CSV or Excel so that I can analyze it outside the portal.

Acceptance: Match displayed filters and totals; restrict export to authorized data and neutralize spreadsheet formula input.

**REP-04 / SCRUM-50: Financial Reconciliation Report (Stripe Fees vs Gross) — 5 SP**

As a finance user, I want to reconcile Stripe fees and gross payments so that I can identify unmatched transactions.

Acceptance: Separate gross charges, fees, refunds and net amount; identify unmatched records without inventing settlement results.

**REP-05 / SCRUM-51: Peak Demand Utilization Analysis Report — 5 SP**

As an operator, I want to analyze peak demand utilization so that I can review pricing and capacity decisions.

Acceptance: Calculate utilization against configured capacity; exclude or label missing sensor intervals.

**REP-06 / SCRUM-52: Gate Override Audit Log Report — 3 SP**

As an operator, I want to review gate override logs so that I can investigate exceptional entry.

Acceptance: Filter by date, employee and facility; include reason and controller outcome and enforce reporting permission.

**REP-07 / SCRUM-53: No-Show and Expired Reservation Report — 3 SP**

As an operator, I want to review no-shows and expired reservations so that I can understand unused inventory.

Acceptance: Separate paid no-shows from unpaid hold expirations; show denominator and period for each rate.

**REP-08 / SCRUM-54: Driver Monthly Parking Expenditure Summary Chart — 3 SP**

As a driver, I want to view monthly parking expenditure so that I can understand my parking costs.

Acceptance: Restrict totals to my transactions; show refunds separately and match the receipt history.

**REP-09 / SCRUM-55: Offline Sensor Diagnostic Report — 5 SP**

As an operator, I want to review offline sensor diagnostics so that I can identify equipment data gaps.

Acceptance: List the sensor, its last update, and how long it was offline; label simulated test data separately from actual sensor records.

**REP-10 / SCRUM-56: Completed Parking Session Duration Report — 3 SP**

As an operator, I want to analyze parking stay durations so that I can understand facility usage.

Acceptance: Calculate completed stays from confirmed entry and exit times; leave out active sessions and sessions without a recorded exit.

#### Parking Lifecycle Additions — 9 Stories / 43 Points

**LIFE-01: Cancel Reservation and Release Capacity — 5 SP**

As a driver, I want to cancel an eligible reservation so that I can release parking I no longer need.

Acceptance: Provide the cancellation action in the app; cancel only eligible unchecked-in reservations, invalidate the QR credential and release reserved capacity once.

**LIFE-02: Configure Facility Cancellation and Overstay Policies — 5 SP**

As an operator, I want to configure facility policies so that drivers know what to expect before checkout.

Acceptance: Only authorized users may configure cancellation, refund, arrival grace-period and overstay policies. Record changes, disclose applicable policies before checkout and preserve terms already accepted by drivers.

**LIFE-03: Process Eligible Stripe Refunds — 5 SP**

As a finance user, I want to process eligible refunds so that incorrect or refundable charges are returned to drivers.

Acceptance: Verify eligibility and provider status ([B09](https://docs.stripe.com/refunds)); allow authorized refund review in the finance portal; use a unique idempotency key for each logical refund request, reuse it for retries of that request ([B10](https://docs.stripe.com/api/idempotent_requests)), reconcile uncertain results, prevent duplicate refunds and label pending refunds.

**LIFE-04: Validate Vehicle Exit Events — 5 SP**

As an operator, I want to verify vehicle departures so that the recorded occupancy reflects the garage.

Acceptance: Confirm departure using supported equipment or an authorized verified exception; reject duplicate events.

**LIFE-05: Complete Session and Update Occupancy — 5 SP**

As a driver, I want my session to close when I leave so that my history and the facility availability are correct.

Acceptance: Close the session once and release physical occupancy only after confirmed departure.

**LIFE-06: Calculate and Collect Overstay Charges — 5 SP**

As an operator, I want to apply the published overstay policy so that additional parking time is accounted for.

Acceptance: Apply disclosed terms, record payment or outstanding balance, and retain occupied status until departure. Display the additional charge to the driver.

**LIFE-07: Reconcile Uncertain Payment Results — 5 SP**

As a finance user, I want to verify uncertain transactions so that a driver is not charged or refunded twice.

Acceptance: Verify provider status before retry or release; record the reconciliation and use an idempotent operation.

**LIFE-08: Send Lifecycle Notifications — 3 SP**

As a driver, I want to receive updates about changes to my reservation and parking session.

Acceptance: Send and log cancellation, refund, overstay and completed-session notifications; distinguish accepted messages from actual delivery.

**LIFE-09: Review Reservations and Occupancy Discrepancies — 5 SP**

As an operator, I want to review reservations and discrepancies so that I can correct verified parking information.

Acceptance: Show reservation and session status, cancellation and departure records in the portal; restrict corrections by role, require supporting evidence and record the audit trail.

### 7.5 Individual Sprint Backlogs

After planning Sprint 1, I organized the remaining stories into five more sprints, considering feature dependencies and team responsibilities. I would adjust the plan based on the team's progress. The last two sprints have fewer feature points to leave time for testing, fixes and handover. November 26 and 27 are planned non-working days.

| Sprint | Dates | Workdays | Stories | Planned SP |
| --- | --- | --- | --- | --- |
| 1 | 09/14/2026–09/25/2026 | 10 | 13 | 49 |
| 2 | 09/28/2026–10/09/2026 | 10 | 14 | 63 |
| 3 | 10/12/2026–10/23/2026 | 10 | 13 | 52 |
| 4 | 10/26/2026–11/06/2026 | 10 | 8 | 36 |
| 5 | 11/09/2026–11/20/2026 | 10 | 7 | 29 |
| 6 | 11/23/2026–12/04/2026 | 8 | 2 | 6 |

#### Sprint 1 — Smart Parking Foundation

Dates: 09/14/2026–09/25/2026. Scope: 13 stories / 49 SP.

Goal: Connect account access, sample-data search, reservation holds, test payments, and QR passes.

| Proposed Lead | Stories |
| --- | --- |
| Carol | AUTH-01, AUTH-02, BE-01, BE-03, BE-14 |
| Emma | AUTH-03 |
| Bob | AUTH-06 |
| Henry | UI-01 |
| Dan | UI-02, UI-03, UI-04, UI-05 |
| Isabel | BE-02 |

Other work: Review architecture and environments; test input validation, expired holds, and payment retries.

#### Sprint 2 — Facility Setup and Data Integrity

Dates: 09/28/2026–10/09/2026. Scope: 14 stories / 63 SP.

Goal: Configure facilities and sensors, complete access management, cancellation policies and payment reconciliation foundation.

| Proposed Lead | Stories |
| --- | --- |
| Carol | AUTH-04, AUTH-05, BE-08, BE-09, BE-15, BE-16, LIFE-01 |
| Henry | UI-06 |
| Emma | UI-10, UI-11, UI-14, LIFE-02 |
| Frank | BE-06 |
| Isabel | LIFE-07 |

Other work: Check transaction consistency and confirm equipment access. Use simulated telemetry where needed and plan the physical checks.

#### Sprint 3 — Gate Entry and Session Management

Dates: 10/12/2026–10/23/2026. Scope: 13 stories / 52 SP.

Goal: Connect QR entry, verified exit, live occupancy, extensions, refunds, receipts, and manual override.

| Proposed Lead | Stories |
| --- | --- |
| Dan | UI-07, UI-08, UI-09 |
| Emma | UI-13, UI-16 |
| Frank | BE-04, LIFE-04 |
| Carol | BE-05, BE-12, BE-13, LIFE-05 |
| Isabel | BE-07, LIFE-03 |

Other work: Test duplicate scans, failed gate commands, stale data, verified exit and permission checks. Repeat UI-01 with live facility data and verify stale-data restrictions.

#### Sprint 4 — Pricing, Warnings, and Core Reports

Dates: 10/26/2026–11/06/2026. Scope: 8 stories / 36 SP.

Goal: Connect pricing, overstay charges, alerts, occupancy reconciliation and core revenue reports.

| Proposed Lead | Stories |
| --- | --- |
| Emma | UI-12, REP-01, LIFE-09 |
| Dan | UI-15, BE-10, LIFE-08 |
| Carol | BE-11 |
| Isabel | LIFE-06 |

Other work: Test accepted prices, alert timing and report totals against the records. Verify lifecycle notifications for cancellation, refund, overstay and completed sessions, including previously built features.

#### Sprint 5 — Reconciliation and Operational Reports

Dates: 11/09/2026–11/20/2026. Scope: 7 stories / 29 SP.

Goal: Complete exports, financial reconciliation, occupancy heatmaps, demand analysis, override and no-show reporting, and sensor diagnostics.

| Proposed Lead | Stories |
| --- | --- |
| Emma | REP-02, REP-03, REP-05, REP-06, REP-07 |
| Isabel | REP-04 |
| Frank | REP-09 |

Other work: Run security and performance checks, correct defects, and confirm holiday availability for the last sprint.

#### Sprint 6 — Final Analytics and Release Review

Dates: 11/23/2026–12/04/2026. Scope: 2 stories / 6 SP.

Goal: Complete the remaining analytics by December 1 and prepare for acceptance.

| Proposed Lead | Stories |
| --- | --- |
| Dan | REP-08 |
| Emma | REP-10 |

Other work: Repeat required integration tests, review defects, prepare deployment and rollback instructions, complete release-readiness review December 2 and handover.

Alice coordinates each sprint, Bob reviews technical decisions, and Grace checks acceptance results with the story leads. The Product Owner prioritizes the backlog and reviews the sprint goals. A story counts as finished after its acceptance checks pass, its code is reviewed, and its result is recorded. Finishing a screen is only part of the work. I also want to check that it works with the rest of the platform.

### 7.6 Planned Sprint Workload and Controls

Sprint 2 has the most story points because later features depend on facility setup, cancellation rules and accurate reservation records. I moved some reports to Sprint 5 to make room for lifecycle work in Sprint 4. The points are relative estimates, not hours. Before each sprint, I would review the workload against team availability and adjust the plan as needed. I would not remove important testing or security work just to meet a story-point target.

## 8. Risk, Quality, and Communication Management

In this section, I identified risks that could affect the Smart Parking Platform, planned how I would review system quality and outlined how the team would communicate.

### 8.1 Risk Management Plan and Risk Register

#### 8.1.1 Risk Management Strategy

When identifying risks, I considered the software, outside services, garage equipment and the people needed to develop the platform. For each risk, I identified an owner, estimated its likelihood and impact, and planned a response. I would review the register weekly and when project conditions change.

The four responses I would use are:

- Avoidance: Change the plan so we can avoid the risk entirely, for example removing an optional integration that has not been approved.
- Mitigation: Put something in place to reduce the chance of the problem or how badly it affects us. This could be testing, monitoring or a backup plan.
- Transfer: Use a contract or insurance for some of the financial risk. We still need to know which parts we are responsible for.
- Acceptance: Recognize the risk and continue monitoring it. We may still need a fallback even when we decide to accept it.

Stripe is a good example. Even though it handles payments, we still have to make sure our side of the connection is secure. The same goes for cloud services. Having a provider does not automatically take away our responsibility when something goes wrong.

#### 8.1.2 Probability and Impact Matrix

I used a scale of 1 to 5 for how likely each risk is and how much it would affect the project. I multiplied the two values:

Risk score = Probability x Impact

| Rating | Probability | Impact |
|---|---|---|
| 1 | Rare | Very small issue we can handle as part of the task. |
| 2 | Unlikely | Minor issue with a simple workaround or small amount of rework. |
| 3 | Possible | Moderate issue that may require changes to work, schedule or costs. |
| 4 | Likely | Major issue that could delay a milestone or affect reservations, payments or entry. |
| 5 | Almost certain | Severe issue such as sensitive data exposure, serious transaction loss or a long disruption. |

I grouped the scores into low (1 to 4), medium (5 to 9), high (10 to 16) and critical (17 to 25).

![Five by five probability and impact matrix](images/risk_matrix.png)

<sub>**Figure 13.** Risk probability and impact matrix using the proposed scoring thresholds.</sub>

A critical risk needs attention right away. High risks should be handled before releasing the part of the system they affect. I would check medium risks each sprint and keep low risks on the list in case they change. Something serious like unauthorized gate access needs to be reported right away, regardless of the score.

#### 8.1.3 Risk Register

I identified 14 risks to monitor throughout the project and recorded them in the risk register. Alice would record each review, follow-up action and status change.

**RSK-01: Stripe payment outage or uncertain payment result**

- Category: Technical / Financial
- Probability: 2 | Impact: 5 | Score: 10, High (Red)
- Owner: Isabel Clark (Payment Integration Engineer) | Strategy: Mitigation
- Risk: Stripe could time out while someone is paying. If we don't know whether the payment went through, we also shouldn't tell the driver their parking is confirmed (UC-04).
- Plan: Check payment status before trying to charge the driver again. If retrying the same payment, reuse its idempotency key to avoid creating a second charge ([B10](https://docs.stripe.com/api/idempotent_requests)). When Stripe isn't responding, stop checkout and tell the driver the payment is pending or unavailable. Issue a QR code only after payment is confirmed and the reservation can still be honored. If capacity is no longer available, use the normal refund process.
- Trigger and follow-up: A timeout, pending payment, or mismatch between Stripe and the reservation record triggers reconciliation before another charge or QR pass.

**RSK-02: Parking sensor information is missing or outdated**

- Category: Technical / Operational
- Probability: 3 | Impact: 4 | Score: 12, High (Red)
- Owner: Frank Ellis (Hardware & IoT Integration Specialist) | Strategy: Mitigation
- Risk: The sensor could stop sending information and the app may still show a parking space as open when it really isn't (FR4, NFR5, NFR12).
- Plan: Keep track of the last sensor update and try reconnecting if it stops. I would flag information that hasn't updated in 60 seconds. Until we can confirm a space is actually available, don't let drivers reserve it. The garage could provide a confirmed update when needed. Then compare the records before letting reservations start again, because just counting cars coming through the gate won't tell us which spaces are free.
- Trigger and follow-up: No valid update for 60 seconds triggers the stale-data warning and stops bookings against unconfirmed capacity.

**RSK-03: Two drivers reserve the same parking capacity**

- Category: Technical / Data
- Probability: 3 | Impact: 4 | Score: 12, High (Red)
- Owner: Carol Reed (Senior Backend Developer) | Strategy: Mitigation
- Risk: Two drivers could try to book the last available space at the same time, and both might end up thinking it's theirs (FR6, NFR5, UC-03).
- Plan: Check availability and create the hold in the same database transaction so another driver cannot book the same capacity between those steps. I would start with a configurable ten-minute hold and test simultaneous bookings, refreshes and retries. The database must enforce the capacity limit. Release a hold only after confirming it expired and reconciling any uncertain payment.
- Trigger and follow-up: A repeated capacity conflict or duplicate reservation triggers a review of the affected inventory and transaction records.

**RSK-04: QR scanner or garage gate does not respond**

- Category: Operational / Integration
- Probability: 2 | Impact: 4 | Score: 8, Medium (Yellow)
- Owner: Frank Ellis (Hardware & IoT Integration Specialist) | Strategy: Mitigation
- Risk: A driver paid for parking and has a valid QR code, but the scanner won't read it or the gate doesn't open (UC-06).
- Plan: Test normal QR codes, expired codes, incorrect codes and someone scanning the same code twice. If the gate doesn't open but the app and gate controller still work, an authorized attendant can use the manual override. We need to save who opened it, when, which vehicle and why (FR20). If the gate itself is broken or offline, the garage would use its own procedure.
- Trigger and follow-up: A failed entry or exit command triggers the documented fallback. If test equipment is unavailable before Sprint 3, Frank should notify Alice, use a simulator for early checks, and keep physical acceptance pending.

**RSK-05: Expiration notification is not delivered**

- Category: Operational
- Probability: 3 | Impact: 2 | Score: 6, Medium (Yellow)
- Owner: Dan Brooks (Lead Mobile Developer) | Strategy: Mitigation, with remaining delivery risk accepted
- Risk: A driver's warning about their parking time might not reach their phone (FR23, UC-15).
- Plan: Record whether Apple or Firebase accepted the notification and retry failed alerts while there is still time. Drivers should also see their end time when they open the app. We could look at text messages later, but that would add cost and require consent. Sending a notification doesn't always mean somebody saw it.
- Trigger and follow-up: A rejected or late alert triggers a retry while the warning is still useful; the session end time remains visible in the app.

**RSK-06: Houston weather causes a local power or internet outage**

- Category: Environmental / Operational
- Probability: 2 | Impact: 5 | Score: 10, High (Red)
- Owner: Grace Bennett (QA & Security Engineer) | Strategy: Mitigation
- Risk: Severe weather can affect garage power, connections, sensors and entry operations.
- Plan: Watch for garages losing their connection. If a garage loses power or internet, stop new bookings there and notify drivers. After service returns, Grace would review recovery checks while Frank and the garage operator verify equipment status and compare parking and payment records. Resume bookings only after the information is reconciled; the garage would use its local procedure for gate and equipment problems.
- Trigger and follow-up: Loss of the facility connection triggers a booking pause and contact with the garage operator.

**RSK-07: A developer is unavailable during Sprint 1**

- Category: Schedule / People
- Probability: 3 | Impact: 3 | Score: 9, Medium (Yellow)
- Owner: Alice Morgan (Project Manager) | Strategy: Mitigation
- Risk: One missing team member could hold up several tasks that depend on their work.
- Plan: I would keep the notes and backlog updated so somebody else can pick up work if needed. For important tasks, more than one person should understand what is going on. If someone is out, we can move the work around and decide which lower priority stories can wait. After that, update our sprint estimates.
- Trigger and follow-up: An absence affecting a dependent task triggers reassignment or a sprint-scope review.

**RSK-08: Cloud services and integrations cost more than expected**

- Category: Financial / Scope
- Probability: 3 | Impact: 3 | Score: 9, Medium (Yellow)
- Owner: Alice Morgan (Project Manager) | Strategy: Mitigation / Avoidance
- Risk: Cloud resources, maps, messages or extra reliability features could push costs beyond the proposed budget.
- Plan: Keep an eye on how much the cloud services, maps and messages are costing us. We should turn off testing resources we aren't using and put optional features on hold if the costs get too high. Any extra spending would need to be checked against the budget before changing the plan.
- Trigger and follow-up: A forecast above the remaining direct budget triggers a spending review before using contingency. A new feature or integration also needs a cost and schedule review.

**RSK-09: Unauthorized use of administrative access or gate overrides**

- Category: Security / Operational
- Probability: 2 | Impact: 5 | Score: 10, High (Red)
- Owner: Carol Reed (Senior Backend Developer) | Strategy: Mitigation
- Risk: An unauthorized person accesses administrator features or uses the manual gate override (NFR2, NFR13, UC-12, UC-13).
- Plan: Check permissions on the server, not just by hiding a button in the app. Protect login information and keep a record of administrative actions. If someone tries to use a feature they shouldn't have access to, or we see an unusual gate override, limit access and investigate. Keep the logs so we can see what happened, then test the fix before allowing access again.
- Trigger and follow-up: An unauthorized request or unexplained override triggers access restriction, log review, and escalation to Alice and Grace.

**RSK-10: Incorrect or duplicate refund**

- Category: Financial / Technical
- Probability: 3 | Impact: 4 | Score: 12, High (Red)
- Owner: Isabel Clark | Strategy: Mitigation
- Risk: A refund may be issued more than once or for the wrong transaction (FR26, FR30).
- Plan: Verify the original payment, facility policy and provider response. Use an idempotency key for each refund request, reuse it when retrying that request and record the reason. Reconcile a duplicate or unmatched refund before another attempt.

**RSK-11: Vehicle exit is not recorded or occupancy is released early**

- Category: Operational / Data
- Probability: 3 | Impact: 5 | Score: 15, High (Red)
- Owner: Frank Ellis | Strategy: Mitigation
- Risk: The system could show a parking space as available while a vehicle is still in the garage (FR27–FR28, FR33).
- Plan: Require a verified departure, flag uncertain occupancy and record any authorized correction. Test exit equipment and duplicate exit events.
- Trigger and follow-up: A missing or conflicting exit event triggers a review by Frank and the operator.

**RSK-12: Incorrect overstay charge**

- Category: Financial / Operational
- Probability: 3 | Impact: 4 | Score: 12, High (Red)
- Owner: Isabel Clark | Strategy: Mitigation
- Risk: The driver may be charged incorrectly or dispute the additional parking cost (FR29).
- Plan: Keep the terms the driver accepted, test the additional charge, and review disputed payments with finance.
- Trigger and follow-up: An incorrect or unmatched charge triggers a review before collection or refund.

**RSK-13: Staffing or holiday capacity shortage**

- Category: Schedule / People
- Probability: 3 | Impact: 4 | Score: 12, High (Red)
- Owner: Alice Morgan | Strategy: Mitigation
- Risk: The team may not have enough hours to finish testing and handover, especially around the November holidays.
- Plan: Review overall assignments and team capacity before each sprint, confirm holiday coverage and arrange backup support or reduce lower-priority scope if needed. Target release readiness by December 2.
- Trigger and follow-up: A dependency delay, staffing shortfall or missed milestone triggers a recovery plan.

**RSK-14: Regulatory, privacy or accessibility requirement missed**

- Category: Compliance / Security
- Probability: 2 | Impact: 5 | Score: 10, High (Red)
- Owner: Grace Bennett | Strategy: Mitigation
- Risk: The platform may not meet an applicable municipal, accessibility or payment security requirement.
- Plan: Review the facility requirements with the operator and appropriate specialists. Document and test the applicable controls.
- Trigger and follow-up: A mandatory requirement that has not been verified blocks the affected release.

I would review the risk register weekly and whenever project conditions change. If a risk occurs, I would record it as an issue, assign an action and review its impact on the project baseline.

### 8.2 Quality Management Plan

#### 8.2.1 Quality Assurance

I would use quality assurance throughout development to prevent problems rather than wait until the platform is finished. Before starting a story, the team should agree on its acceptance criteria. Code reviews, automated checks and updated documentation should be part of completing the work.

Database changes should be tested in a separate environment first, with a way to reverse them if they cause problems. Quality assurance helps prevent defects; quality control checks whether completed work meets its requirements.

#### 8.2.2 Quality Control

For quality control, I would go through the features in the SRS and see if they work the way we described. My main tests would be:

1. Driver process: Start with someone making an account, finding parking, reserving, paying and getting their QR code. Then test whether the code lets them check in, extend the session when permitted and complete the session after leaving.
2. Payment and reservation problems: Have multiple people try to reserve at once. Test expired holds, payment retries, duplicated responses, cancellations, refunds and payments we can't immediately confirm. Reservation, capacity and payment records should remain consistent, with no double bookings or duplicate charges.
3. Sensors, gates and permissions: Disconnect sensors, test different gate responses and attempt to access features without permission. Check that the audit logs contain the required information. A simulator can help before physical equipment is available, but the actual equipment must be checked before acceptance.
4. Speed: Have many users search for parking at the same time. Record the number of users, test duration, search times and failures.
5. Web and mobile interfaces: Test the supported devices and browsers, returning account access, accessibility and the permissions for each management role.

#### 8.2.3 Quality Targets

I set quality targets for availability, search speed, payment security and other key areas. Before release, the team would check them against the infrastructure, budget and operating needs.

**Availability (NFR18)**

- Goal: 99.99% availability when participating garages are supposed to be supported.
- Calculation: (Supported minutes - Unavailable minutes) / Supported minutes x 100.
- Check the main system functions and downtime records each month, including planned and unplanned outages during operating hours.
- For a system running all day, that is about 4.32 minutes down in a 30 day month or 52.56 minutes in a 365-day year.
- Responsible: Grace Bennett (QA & Security Engineer).

**Map search performance (FR3–FR4, NFR21)**

- Goal: In a proposed 15-minute test with 1,000 concurrent searches, at least 95% should finish in under 2 seconds and fewer than 1% should fail. The team should confirm that this scenario reflects expected demand.
- Start timing when someone searches and stop when the results show on the map. Record the test conditions too.
- Check before release and after major changes. Responsible: Grace and Henry.

**Payment data protection (NFR6–NFR7)**

- Goal: Do not save full card numbers or security codes in the database or logs. Use Stripe payment references and a secure HTTPS connection, following the applicable payment-security requirements ([B07](https://www.pcisecuritystandards.org/standards/pci-dss/); [B08](https://stripe.com/guides/pci-compliance)).
- Before release, check what the app saves and what shows up in logs. Review the payment security requirements too.
- Responsible: Isabel and Grace.

**Reservation and payment integrity (FR6–FR8, FR26, FR30–FR31, NFR5)**

- Goal: Run 10,000 checkout attempts with up to 100 at the same time and look for double bookings, duplicate charges and repeated QR passes. The goal is zero.
- Include expired holds, retries and timeouts, then compare the payment records to the reservations. Also test duplicate refunds and failed refunds.
- Responsible: Carol and Isabel. If we find an issue, we should fix it and run the tests again.

**Gate authorization and audit records (FR19–FR20, NFR2, NFR13)**

- Goal: Block every test where someone without permission tries to open the gate. For every approved override, save who did it, when, the vehicle, the reason and the result.
- Test with people who should have access and people who shouldn't, including after any role changes.
- Responsible: Frank and Grace.

**Parking expiration warning (FR23, UC-15)**

- Goal: Queue the warning 15 minutes before parking expires and submit it to the notification service within 60 seconds of that point. Apple and Firebase provide platform notification services; provider acceptance does not prove delivery to a device ([B11](https://developer.apple.com/documentation/usernotifications); [B12](https://firebase.google.com/docs/cloud-messaging)).
- Test the alerts before each release, including what happens when the provider is down. Keep track of accepted and rejected alerts and whether they reached a device.
- Responsible: Dan Brooks (Lead Mobile Developer).

**Session completion and occupancy (FR27–FR29, FR33)**

- Goal: No occupied capacity is released in the exit test cases without verified departure. Duplicate exit events should not release capacity twice.
- Test with supported equipment, including an overstay, missing sensor event, early exit and authorized correction.
- Responsible: Frank, Carol and Grace.

Before we release anything, I would make sure the required tests pass and we save the results. I wouldn't release a feature that lets the wrong person open a gate, charges a driver incorrectly or gives someone parking they can't actually use. Smaller bugs can be reviewed with the project manager and product owner to decide what gets fixed now.

I would work with Grace, the Product Owner and the technical leads to confirm the remaining acceptance targets before release. These include the supported devices and browsers, accessibility criteria, representative usability tasks, the expected growth scenario and recovery limits. The team would document the agreed targets in the acceptance checks and retain the results after testing.

| Quality Area | Evidence or Decision to Confirm |
|---|---|
| Accessibility (NFR19) | Applicable WCAG 2.2 AA criteria ([B06](https://www.w3.org/TR/WCAG22/)); manual keyboard, screen-reader and contrast checks where relevant. |
| Usability (NFR8–9) | Representative driver and operator tasks; agree task success and acceptable usability issues. |
| Recovery (NFR20) | Agree recovery time and acceptable data loss; verify preservation and reconciliation of confirmed records. |
| Scale (NFR14) | Agree expected users, facilities and devices; run load and scale tests. |
| Compatibility (NFR10–11) | Approve the device, operating-system and browser matrix; record tested combinations. |

Together, these checks give the team a clear basis for release testing. Appendix A summarizes the functional and non-functional requirements.

### 8.3 Communication Management Plan

#### 8.3.1 Communication Paths

I used the nine project team members from Section 9. To find how many ways they can communicate one on one, I used:

Communication paths = N(N - 1) / 2

N = 9

9(9 - 1) / 2 = 36 possible communication paths

That gives us 36 possible connections between the core team members. If the team gets bigger or smaller, I would redo the calculation. The external Product Owner and other stakeholders are not included in the nine core employees.

#### 8.3.2 Different Updates for Different People

I don't think everyone needs the same update. If Stripe stops taking payments, the sponsor would probably want to know if drivers can still book, if money is being affected and whether our schedule changes. Whoever is fixing it needs the actual error, what failed, and what we have already tried. It's the same problem, but different people need different details. We should write down decisions in the planning workbook or Teams so we aren't looking through old messages later.

#### 8.3.3 Communication Schedule

This is the communication schedule I would use. The urgent-response target applies during agreed working hours; the team would still need to decide how to handle problems outside those hours.

| Activity | When | Channel | Responsible | Audience and purpose |
|---|---|---|---|---|
| Daily team check-in | Each workday during a sprint, up to 15 minutes | Microsoft Teams and Excel | Development team; Alice facilitates as needed | Coordinates progress toward the sprint goal, identifies blockers and adapts the daily plan. |
| Sprint planning | Start of each sprint | Teams and Excel | Alice / Product Owner | Pick the sprint goal, decide what fits and check which tasks depend on others. |
| Sprint review | End of each sprint | Teams and Excel | Alice / Product Owner | Show completed work and gather feedback. |
| Sprint retrospective | End of each sprint | Teams and Excel | Alice | Discuss how the team can improve its work. |
| Weekly stakeholder report | Weekly | Microsoft Teams | Alice | Let the sponsor and facility contacts know how the schedule, costs and major problems are looking. Include decisions and due dates. |
| Risk and quality review | Weekly and before release | Teams, Excel and GitHub | Grace | Check open risks, bugs and test results with the project manager. |
| Technical decisions and code reviews | With each proposed change | GitHub | Relevant lead | Leave comments, test results and the reason for changes where the team can find them. |
| Urgent escalation | Immediately when detected | Teams call or alert, plus issue record | Risk owner and Alice | Explain what we know, who is working on it and when the next update is coming. Aim for a response within 15 minutes during coverage. |
| Weekly course update | According to assignment deadline | MS Teams recording and Canvas | Student / Project Manager | Share the course progress recording as required by the instructor. |

## 9. Resource Allocation and Cost Management

### 9.1 Resource Management Plan

The platform needs a team with skills in mobile and web development, databases, payments, mapping, garage equipment and testing. I based the proposed nine-person team on the requirements and work breakdown structure. Team members would coordinate where their responsibilities overlap.

#### 9.1.1 Project Team Composition

| Team Member | Project Role | Primary Responsibilities |
|---|---|---|
| Alice Morgan | Project Manager | Project delivery, schedule, budget, risk management, and stakeholder communication |
| Bob Carter | Lead Solutions Architect | System architecture, database design, API standards, and technical decisions |
| Carol Reed | Senior Backend Developer | Backend services, parking reservations, inventory processing and QR credentials |
| Dan Brooks | Lead Mobile Developer | Driver mobile application, reservation screens, session management and payment interface |
| Frank Ellis | Hardware & IoT Integration Specialist | Sensor telemetry, QR scanner communication, gate controller and exit equipment integration |
| Grace Bennett | QA & Security Engineer | Software testing, security verification, quality checks, and performance testing |
| Emma Wilson | Lead Web Developer | Operator dashboard, administrative portal and reporting interfaces |
| Henry Davis | Mapping & Location Services Engineer | GPS, interactive maps, navigation and mapping API integration |
| Isabel Clark | Payment Integration Engineer | Stripe integration, payment verification, refunds and reconciliation |

Alice would coordinate the schedule, budget, risks and stakeholder communication. Bob would review architecture early. Carol, Dan and Isabel would coordinate reservations and payments; Emma, Henry and Frank would coordinate facility information, maps and equipment. Grace would review acceptance checks throughout development.

| Development Team | Lead | Supporting Personnel |
|---|---|---|
| Mobile Application | Dan | Henry, Carol, Isabel |
| Web Application | Emma | Bob, Carol |
| Backend/API | Carol | Bob, Frank, Isabel |
| Mapping & Location Services | Henry | Dan, Carol |
| Payment Integration | Isabel | Carol, Dan |
| Quality Assurance & Testing | Grace | All technical leads |

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#FFFFFF","primaryColor":"#EAF2F8","primaryTextColor":"#17324D","primaryBorderColor":"#5B8EAD","lineColor":"#526F82","secondaryColor":"#EAF4F2","tertiaryColor":"#FFF3DB","fontFamily":"Arial, sans-serif","fontSize":"16px"}}}%%
flowchart TD
    S["Executive Management / Sponsor"] --> A["Alice Morgan<br/>Project Manager"]
    PO["Garage Representative<br/>Product Owner"] -. Priorities and feedback .-> A
    A --> ARCH["Architecture and facility integration<br/>Bob Carter — Solutions Architect<br/>Frank Ellis — Hardware and IoT"]
    A --> DEV["Product development — five teams<br/>Mobile: Dan Brooks<br/>Web: Emma Wilson<br/>Backend/API: Carol Reed<br/>Mapping: Henry Davis<br/>Payments: Isabel Clark"]
    A --> QA["Quality assurance and testing<br/>Grace Bennett"]
    classDef executive fill:#17324D,color:#FFFFFF,stroke:#17324D,stroke-width:2px
    classDef governance fill:#F2F5F8,color:#17324D,stroke:#8FA4B7,stroke-width:1.5px
    classDef manager fill:#DCEAF5,color:#17324D,stroke:#5B8EAD,stroke-width:2px
    classDef team fill:#EAF4F2,color:#17324D,stroke:#5E9B8B,stroke-width:1.5px
    classDef quality fill:#FFF3DB,color:#4A3410,stroke:#D8A33D,stroke-width:1.5px
    class S executive
    class PO governance
    class A manager
    class ARCH,DEV team
    class QA quality
```

<sub>**Figure 14.** Proposed reporting structure; the five product teams and quality team are shown by lead.</sub>

The Product Owner is a representative of the participating garage and is not a tenth paid member of the core team. Alice coordinates the project and facilitates Scrum. Bob and Frank support the development teams where their work overlaps.

#### 9.1.2 Percentage Allocations

I calculated each person's allocation against 12 weeks at 40 hours per week (480 hours), then recalculated it after excluding November 26 and 27 (464 hours). These percentages show the share of each person's available time assigned to the project. Actual availability still needs confirmation.

| Team Member | Project Hours | Average Hours per Week | Allocation (480 hrs) | Holiday-adjusted Allocation (464 hrs) |
|---|---:|---:|---:|---:|
| Alice Morgan | 120 | 10.00 | 25.00% | 25.86% |
| Bob Carter | 100 | 8.33 | 20.83% | 21.55% |
| Carol Reed | 240 | 20.00 | 50.00% | 51.72% |
| Dan Brooks | 220 | 18.33 | 45.83% | 47.41% |
| Frank Ellis | 140 | 11.67 | 29.17% | 30.17% |
| Grace Bennett | 120 | 10.00 | 25.00% | 25.86% |
| Emma Wilson | 240 | 20.00 | 50.00% | 51.72% |
| Henry Davis | 160 | 13.33 | 33.33% | 34.48% |
| Isabel Clark | 200 | 16.67 | 41.67% | 43.10% |
| **Total** | **1,540** | | | |

Those hours include meetings, reviews, testing, and handover, not just development. The team is part-time on the project, so having nine core employees does not mean nine full-time developers. I would confirm the hours needed for each work package before committing to the sprint scope.

#### 9.1.3 Planned Hours by Sprint

I divided the labor hours among the sprints based on when each person is needed. Hours show expected workload, while story points remain a separate effort estimate. Sprints 1–5 have 10 workdays; Sprint 6 has 8.

| Team Member | S1 | S2 | S3 | S4 | S5 | S6 | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Alice Morgan | 20 | 20 | 20 | 20 | 20 | 20 | 120 |
| Bob Carter | 35 | 25 | 12 | 8 | 10 | 10 | 100 |
| Carol Reed | 50 | 65 | 55 | 40 | 15 | 15 | 240 |
| Dan Brooks | 55 | 20 | 50 | 40 | 30 | 25 | 220 |
| Frank Ellis | 5 | 30 | 50 | 10 | 30 | 15 | 140 |
| Grace Bennett | 12 | 15 | 20 | 20 | 23 | 30 | 120 |
| Emma Wilson | 15 | 60 | 40 | 40 | 65 | 20 | 240 |
| Henry Davis | 65 | 25 | 30 | 15 | 15 | 10 | 160 |
| Isabel Clark | 45 | 35 | 50 | 40 | 20 | 10 | 200 |
| **Total** | 302 | 295 | 327 | 233 | 228 | 155 | **1,540** |

Before each sprint, I would ask the technical leads to review the hours needed for assigned work, meetings, reviews and testing. Alice would compare them with each person's availability. If the work does not fit, we would move lower-priority tasks, arrange support or request an approved budget or schedule change.

### 9.2 Responsibility Assignment Matrix

The RACI matrix shows who completes each major deliverable and who is accountable for it.

- Responsible (R): Performs the actual work.
- Accountable (A): Owns the deliverable and approves completion.
- Consulted (C): Provides technical input or feedback.
- Informed (I): Receives updates on progress or decisions.

#### 9.2.1 RACI Matrix

| Project Deliverable | Alice | Bob | Carol | Dan | Frank | Grace | Emma | Henry | Isabel |
|---|---|---|---|---|---|---|---|---|---|
| Requirements and SRS | A/R | C | C | C | C | C | C | C | C |
| System and Database Architecture | I | A/R | R | C | C | C | C | C | C |
| Driver Mobile Application | I | C | C | A/R | I | C | I | R | C |
| Reservation and Backend APIs | I | C | A/R | C | C | C | C | C | C |
| Stripe Payment Integration and Refunds | I | C | R | R | I | C | C | I | A/R |
| Parking Sensor and Gate/Exit Integration | I | C | R | I | A/R | C | C | I | I |
| Mapping and Location Services | I | C | C | R | I | C | I | A/R | I |
| Operator Portal and Reports | I | C | R | I | C | C | A/R | I | C |
| Security Audit and Compliance Review | I | C | R | C | C | A/R | C | C | R |
| Quality and Performance Testing | I | C | R | R | R | A/R | R | R | R |
| Deployment and CI/CD | I | A | R | C | C | R | C | C | C |
| Schedule, Budget, Risks, and Changes | A/R | C | C | C | C | C | C | C | C |
| Closure, Handover, and Maintenance Proposal | A/R | R | C | C | C | C | C | C | C |

The matrix covers internal project work. The sponsor and garage representative would make the final acceptance decision after reviewing evidence from Grace and the technical leads.

#### 9.2.2 Coordination of Responsibilities

Some work will require several people to coordinate. Isabel is accountable for the Stripe integration, but she would work with Dan on mobile checkout and Carol on reservation and payment records. Grace would test successful, failed and unconfirmed payments.

Frank and Carol would also coordinate the garage equipment and backend updates to parking sessions. Alice would monitor these dependencies and review schedule impacts if a task is delayed.

### 9.3 Resource Cost Estimation

I estimated labor costs by multiplying each person's planned hours by their hourly rate, then added infrastructure and development expenses. These estimates are a starting budget. I would review work-package hours with the technical leads and update the estimate if scope or resource needs change.

#### 9.3.1 Labor Cost Breakdown

| Team Member | Role | Estimated Hours | Hourly Rate | Total |
|---|---|---:|---:|---:|
| Alice Morgan | Project Manager | 120 | $50 | $6,000 |
| Bob Carter | Lead Solutions Architect | 100 | $75 | $7,500 |
| Carol Reed | Senior Backend Developer | 240 | $65 | $15,600 |
| Dan Brooks | Lead Mobile Developer | 220 | $65 | $14,300 |
| Frank Ellis | Hardware & IoT Specialist | 140 | $60 | $8,400 |
| Grace Bennett | QA & Security Engineer | 120 | $55 | $6,600 |
| Emma Wilson | Lead Web Developer | 240 | $65 | $15,600 |
| Henry Davis | Mapping & Location Services Engineer | 160 | $65 | $10,400 |
| Isabel Clark | Payment Integration Engineer | 200 | $70 | $14,000 |
| **Total** | | **1,540 hours** | | **$98,400** |

The total estimated labor requirement is 1,540 hours, with a cost of $98,400. These are proposed rates and hours rather than actual payroll expenses.

#### 9.3.2 Non-Labor and Infrastructure Costs

The platform will also need infrastructure and outside services.

| Expense Category | Estimated Cost | Description |
|---|---:|---|
| Cloud Infrastructure | $1,800 | Application hosting, database services, monitoring, and testing environments |
| Third-Party APIs and Developer Tools | $1,200 | Mapping API usage, developer accounts, messages and estimated external service charges |
| Security and Testing Tools | $1,000 | Vulnerability assessments, automated analysis, and performance testing resources |
| Total Non-Labor Cost | $4,000 | |

I estimated $4,000 for cloud services, external APIs and testing tools. Before approving it, I would check provider prices, expected test usage and the availability requirements. Live parking transaction fees and physical equipment are not included and would need to be discussed with the operator.

#### 9.3.3 Contingency Reserve

The risk register identifies issues that could require more time, services or testing. I included a 12% contingency reserve to help cover those possible costs.

The proposed reserve is 12% of direct project costs.

**Direct Project Cost**

$98,400 + $4,000 = **$102,400**

**Contingency Reserve**

$102,400 × 12% = **$12,288**

**Total Proposed Project Funding**

$102,400 + $12,288 = **$114,688**

Alice would review contingency requests against the risk register and project budget. Any spending that changes the performance baseline would go through change control. The contingency is separate from the assigned work budget.

### 9.4 Project Budget and Four-Week Cash Flow

The budget summary below shows the $102,400 direct-cost baseline and the separate contingency reserve.

#### 9.4.1 Project Budget Summary

| Cost Category | Amount |
|---|---:|
| Personnel Labor | $98,400 |
| Cloud Infrastructure | $1,800 |
| Third-Party APIs and Tools | $1,200 |
| Security and Testing Tools | $1,000 |
| **Direct Project Cost / Initial Performance Baseline** | **$102,400** |
| Contingency Reserve (12%) | $12,288 |
| **Total Proposed Funding** | **$114,688** |

The contingency reserve would be used only after additional expenses are approved.

#### 9.4.2 Four-Week Cash Flow Schedule

The project is planned for 12 weeks. These three four-week periods are September 14–October 9, October 12–November 6, and November 9–December 4. They match the schedule in Section 6. The amounts are planned costs, not recorded spending.

| Expense Category | Foundation (09/14–10/09) | Core Development and Integration (10/12–11/06) | Operational Features, Testing and Release (11/09–12/04) | Total |
| --- | --- | --- | --- | --- |
| Labor | $38,760 | $35,750 | $23,890 | $98,400 |
| Infrastructure, APIs, and Tools | $1,000 | $1,600 | $1,400 | $4,000 |
| **Period Total** | $39,760 | $37,350 | $25,290 | **$102,400** |
| **Cumulative Total** | $39,760 | $77,110 | $102,400 | — |

The hours below show how each person's proposed sprint allocation groups into these four-week periods. Applying the hourly rates gives the labor costs shown above.

| Team Member | Period 1 Hours | Period 2 Hours | Period 3 Hours | Total |
| --- | --- | --- | --- | --- |
| Alice Morgan | 40 | 40 | 40 | 120 |
| Bob Carter | 60 | 20 | 20 | 100 |
| Carol Reed | 115 | 95 | 30 | 240 |
| Dan Brooks | 75 | 90 | 55 | 220 |
| Frank Ellis | 35 | 60 | 45 | 140 |
| Grace Bennett | 27 | 40 | 53 | 120 |
| Emma Wilson | 75 | 80 | 85 | 240 |
| Henry Davis | 90 | 45 | 25 | 160 |
| Isabel Clark | 80 | 90 | 30 | 200 |
| **Total** | 597 | 560 | 383 | **1,540** |

**Period 1 — Foundation**

Alice and Bob will focus on planning, system architecture, and database design. Carol, Dan, Henry and Isabel will begin setting up the backend, mobile application, mapping and payment functions. Emma will begin the operator access and facility setup work.

**Period 2 — Core Development and Integration**

The team will connect and test the reservation, payment, entry, exit and session features. Frank will connect garage entry and live occupancy after the initial sensor setup. Emma will also work on the operator features and Isabel will handle refunds and overstay charges.

**Period 3 — Operational Features, Testing and Release**

Frank and Grace will finish the hardware checks, security review, and testing. The remaining work includes the last reports, defect fixes, deployment preparation, and handover. These period allocations are a planning estimate. The work package hours still need to be reviewed by the technical leads before committing resources.

### 9.5 Earned Value Management (EVM)

I would use Earned Value Management to compare the work planned, the work completed and the money spent.

#### 9.5.1 EVM Baseline and Planned Value

I developed a planned-value baseline for each sprint. I estimated labor using the proposed hours and rates, and divided non-labor costs across each four-week period. This non-labor timing is provisional. The initial Budget at Completion (BAC) is $102,400, excluding the separate $12,288 contingency. Any use of contingency would follow change control.

| Sprint End | Labor | Non-Labor* | Sprint PV | Cumulative PV |
|---|---:|---:|---:|---:|
| S1 — 09/25 | $19,760 | $500 | $20,260 | $20,260 |
| S2 — 10/09 | $19,000 | $500 | $19,500 | $39,760 |
| S3 — 10/23 | $20,875 | $800 | $21,675 | $61,435 |
| S4 — 11/06 | $14,875 | $800 | $15,675 | $77,110 |
| S5 — 11/20 | $14,340 | $700 | $15,040 | $92,150 |
| S6 — 12/04 | $9,550 | $700 | $10,250 | $102,400 |
| **Total** | **$98,400** | **$4,000** | **$102,400** | **$102,400** |

*The non-labor split is proposed and should be confirmed against when services and tools are expected to be incurred. The table preserves the existing period totals.*

![Cumulative planned value by sprint](images/planned_value.png)

<sub>**Figure 15.** Proposed cumulative planned value by sprint, excluding separately held contingency.</sub>

#### 9.5.2 EVM Performance Measurements

I would use these measures to track project performance.

| Metric | Formula | What It Tells Us |
|---|---|---|
| Planned Value (PV) | Budgeted scheduled work | How much work should be completed |
| Earned Value (EV) | Budgeted completed work | How much work is actually completed |
| Actual Cost (AC) | Recorded project expenses | How much we actually spent |
| Schedule Variance (SV) | EV − PV | Whether we're ahead or behind schedule |
| Cost Variance (CV) | EV − AC | Whether completed work is over or under budget |
| Schedule Performance Index (SPI) | EV / PV | Schedule efficiency |
| Cost Performance Index (CPI) | EV / AC | Cost efficiency |
| Estimate at Completion (EAC) | BAC / CPI | Estimated final project cost |

For SPI and CPI, **1.0 is on target**. Below 1.0 indicates a schedule or cost problem; above 1.0 is better than planned.

For our project:

**EAC = $102,400 / CPI**

This estimates the final cost if spending continues at the same rate relative to completed work. I would calculate EV from the budget for accepted work, not convert story points into dollars. These measures can be calculated once actual completion and spending records are available. SPI is undefined when PV is zero, CPI when AC is zero, and EAC when CPI is zero.

Before development, I would assign a planned budget to each work package or measurable deliverable using its estimated labor and share of non-labor costs. The work-package budgets should add up to the project baseline. I would use a documented 0/100 rule for small deliverables and weighted acceptance milestones for longer ones. I would record earned value only after the work meets its acceptance requirements.

#### 9.5.3 Performance Monitoring and Corrective Actions

Alice will review the project's SPI and CPI every two weeks.

| Status | SPI / CPI | Action |
|---|---|---|
| Green | Both ≥ 0.95 | Continue as planned; a value above 1.0 is favorable. |
| Yellow | Either ≥ 0.85 and below 0.95, with neither below 0.85 | Review delays, costs, and resources. |
| Red | Either below 0.85 | Investigate the problem and create a recovery plan. |

I would use these ranges to decide when the project needs closer review or corrective action. A 0.95 value is a review threshold, not the target; an index above 1.0 is favorable.

For example, if backend development is delayed, Alice will review the affected tasks with Carol and Bob to determine what needs to change. If spending is higher than expected, we will review expenses before approving additional funds.

Any changes to the budget or project scope will follow the change management process.

### 9.6 Resource and Cost Management Controls

Alice would compare work-package assignments and recorded costs with the approved WBS, schedule, budget and RACI. Changes to scope, funding or dates would follow change control.

### 9.7 Summary

The proposed baseline is 1,540 labor hours and $102,400 in assigned direct costs, with a separate $12,288 contingency reserve and $114,688 in total proposed funding. Section 9.1.1 identifies the team; Section 9.2.1 assigns internal responsibilities.

## 10. Team Governance and Stakeholder Management

This section identifies the people involved in the project, how decisions would be made and how the team would work together.

### 10.1 Stakeholder Analysis (Power–Interest Grid)

I used the Power–Interest Grid to group stakeholders by their influence and interest in the project.

| Stakeholder | Power | Interest | Primary Needs | Engagement |
|---|---|---|---|---|
| Drivers and vehicle owners | Low | High | Availability, entry, exit and parking costs | Surveys and feedback |
| Mobile application users | Low | High | Usability, account access and notifications | Usability reviews |
| Parking facility operators and garage owners | High | High | Occupancy, pricing, revenue and operations | Weekly review and sprint feedback |
| City transportation departments | High | Low | Traffic, accessibility and municipal compliance | Requirements and compliance review |
| System administrators | High | High | Secure access, availability and audit records | Technical and security reviews |
| Finance and billing personnel | High | High | Accurate payments, refunds and reconciliation | Financial reporting review |
| Third-party payment providers | High | Low | Secure, supported payment integration | Integration and incident reviews |
| Executive management / sponsor | High | High | Delivery, funding and business value | Weekly project report and decisions |
| Project Manager | High | High | Schedule, resources, risks and delivery | Daily coordination |
| Product Owner | High | High | Business priorities and acceptance | Sprint planning and review |
| Garage attendants | Low | High | Entry, exit and operational exceptions | Workflow and equipment reviews |
| Development team | Low | High | Clear requirements and manageable workload | Daily check-ins and sprint review |
| Mapping and equipment service providers | High | Low | Compatible, reliable integration | Technical review |
| Surrounding community / general public | Low | Low | Traffic and congestion | Monitor feedback |

![Stakeholder power interest grid](images/stakeholder_power_interest_grid.png)

<sub>**Figure 16.** Proposed stakeholder classifications by power and interest.</sub>

I placed garage operators and the sponsor in the high-power, high-interest group because they approve business priorities and funding. Drivers and attendants have high interest because the platform affects their day-to-day experience. City departments and external providers may have significant influence over compliance and integrations. I would revisit these classifications if their involvement changes.

For this course project, the instructor is an academic stakeholder because the instructor evaluates the assignment and receives course updates. The instructor is separate from the fictional business organization.

### 10.2 Project Charter

The Project Charter summarizes why the platform is needed, what the project would deliver and which resources it would require.

| Item | Description |
|---|---|
| Project | $oftware ¢orp. Smart Parking Platform |
| Project Manager | Alice Morgan |
| Project Sponsor | Executive Management (Proposed) |
| Product Owner | Designated garage-operator representative |
| Business Need | Drivers need an easier way to find and reserve parking, while garage operators need better ways to manage availability and revenue. |
| Project Goal | Develop a mobile app and operator portal that connect parking availability, reservations, Stripe payments, QR entry and verified vehicle exit, and garage management. |
| Project Scope | The 20 use cases from Section 5, including driver functions, facility operations, automated services and lifecycle management. |
| Out of Scope | Physical hardware manufacturing, installation and maintenance, municipal ticket enforcement, valet staffing and a separate driver website. |
| Project Duration | 12 weeks; September 14–December 4, 2026 planning scenario |
| Final Delivery Target | December 4, 2026 |
| Direct Project Budget | $102,400 |
| Contingency Reserve | $12,288 |
| Total Proposed Funding | $114,688 |
| Initial Rollout | One participating garage |
| Success Criteria | Required functionality, security, accessibility and integration checks pass; operator and sponsor review the evidence; release-blocking defects are resolved. |

The sponsor would need to approve this charter before authorizing the project. The schedule and milestones are in Section 6. If authorized, Alice would manage the schedule, budget and resources, while major changes to the project would require sponsor approval.

Success would include more than meeting the schedule. The platform would need to prevent duplicate charges, report verified parking availability, and secure garage entry and exit. The proposed quality targets in Section 8 would provide measures for acceptance.

### 10.3 Team Charter

The Team Charter describes how the proposed team would work together. It uses the same nine team members and responsibilities listed in Section 9.

#### 10.3.1 Team Roles

The nine core team members and six development teams are listed in Section 9.1.1. Alice would facilitate Scrum, and the garage representative would act as Product Owner. The technical leads would coordinate their assignments, Bob would review architectural decisions, and Grace would review the acceptance checks.

#### 10.3.2 Team Agreements

I would use Scrum to organize the work into six two-week sprints, with 15-minute daily check-ins on Microsoft Teams. Excel would track planning assignments and progress; GitHub would be used for code changes and reviews.

I would expect team members to communicate when work is blocked or a decision affects another team. If payment processing were delayed, Carol and Dan would need to know because it could affect reservations and mobile checkout. The same applies to Frank's garage integrations and Grace's testing.

I also want the team to be comfortable asking questions and bringing up mistakes. It's better to find out that something isn't working early than to discover it right before a release.

#### 10.3.3 Leadership and Conflict Resolution

I would use a collaborative leadership approach so team members can raise ideas and concerns. Some situations, especially those involving security or payments, may need a quick decision.

For example, if Stripe stops working right before a release, Isabel, Carol and Bob would investigate the problem and explain what can be done. Alice would then look at how the issue affects the schedule and decide whether the release needs to be delayed. I wouldn't want the team to push something out just to meet a deadline if it could cause problems for drivers.

Technical disagreements would first be discussed with Bob, while Alice would handle issues involving the schedule, resources, or budget. We would also document important decisions in the planning workbook or Teams so everyone knows what was agreed on.

I want the team to have clear responsibilities, communicate openly and adjust when something does not go as planned. Meeting the schedule matters, but the platform also needs to work safely for drivers and operators.

### 10.4 Change Control

I would record the requested change, why it is needed, and which requirements, costs, dates and risks are affected. Alice and Bob would review the impact with the Product Owner. Changes to the agreed scope, funding or schedule baseline would need approval from the sponsor. Once approved, Alice would update affected requirements, backlog, WBS and schedule, budget, risk register, traceability and stakeholder communications.

| Change Record | Information to document |
|---|---|
| Request | ID, date, requestor and reason |
| Impact | Affected requirements, work packages, estimates, costs, schedule and risk |
| Decision | Approved, rejected or deferred; decision owner and date |
| Follow-up | Updated baseline, assigned owner and notification to affected people |

## 11. Project Closure Report

**Internal - Smart Parking Platform**

### 11.1 Executive Summary

The project includes 20 use cases, a 57-story backlog, 29 work packages, documented risks, team responsibilities and a closure approach. The budget totals $114,688, including a separate contingency reserve.

### 11.2 Achievements and Shortfalls

I organized the requirements and delivery approach into 20 use cases, a 57-story backlog and 29 work packages. The backlog includes 48 Jira stories and nine additional lifecycle stories covering cancellations, refunds and parking-session completion. I also assigned responsibilities and documented risks involving payments, stale sensor data and gate operations.

### 11.3 Lessons Learned

I learned that a feature that sounds simple can depend on several connected behaviors. A payment flow, for example, needs to account for timeouts, retries and reservation-hold expiry.

I also learned that a working app does not prove the full process works. A driver who pays but cannot enter the garage still has a problem, so I would test the end-to-end process early. Requirements, changes and acceptance results need regular review.

### 11.4 Recommendations for Future Projects

For a future project, I would start with a smaller release and test the full process at one garage before adding more features. I would involve garage operators earlier to confirm their workflows, policies and equipment constraints.

I would use sprint results and expenses to adjust estimates and priorities as the work progresses. The team would review scope, workload and technical assumptions at each stage.

### 11.5 Proposed Maintenance Contract

I recommend a three-month maintenance agreement after acceptance and handover. This would give us time to monitor the system and address problems before considering more facilities. The agreement would be separate from the $114,688 project funding.

| Item | Details |
|---|---|
| Included work | Correct defects, review security updates, monitor payments and sensor connections, check backups, and provide a monthly support report. |
| Coverage | Monday–Friday, 9 a.m.–5 p.m. Central Time, excluding agreed holidays. No 24-hour staffed support is included. |
| Response target | Acknowledge a payment or entry incident within two coverage hours and provide an initial action plan that day. Review routine requests within two business days. Resolution depends on the cause and any outside provider. |
| Responsibilities | Alice coordinates support; Bob reviews technical changes; Carol, Dan, Frank, Emma, Henry and Isabel address their components; Grace checks fixes before release. The garage maintains physical equipment and provides an on-site contact. |
| Exclusions | New features, additional facilities, physical hardware repairs, and services beyond the agreed allowance require a separate estimate. |
| Review and handover | Review service records monthly. At the end of the term, renew by agreement or hand over current documentation, open issues, and authorized access. |

The monthly fee would be **$2,500**, or **$7,500 for three months**.

| Support Team Member | Monthly Hours | Estimated Labor Cost |
|---|---:|---:|
| Alice Morgan | 2 | $100 |
| Bob Carter | 3 | $225 |
| Carol Reed | 5 | $325 |
| Dan Brooks | 3 | $195 |
| Frank Ellis | 4 | $240 |
| Grace Bennett | 4 | $220 |
| Emma Wilson | 3 | $195 |
| Henry Davis | 2 | $130 |
| Isabel Clark | 4 | $280 |
| **Labor** | **30** | **$1,910** |
| Service allowance | | $400 |
| Support reserve | | $190 |
| **Monthly fee** | | **$2,500** |

Hours beyond the allowance need approval before work begins. The 99.99% target in Section 8 is a system availability goal, separate from maintenance coverage. Support would follow the hours and response targets above; 24-hour incident response would require a separate agreement and cost estimate. Outside staffed hours, the garage would use its local fallback and escalation procedure.

I would consider scaling after reviewing actual demand, support workload, and test results from the first garage. Adding facilities would need another scope, equipment review, and cost estimate rather than using the maintenance fee to cover new development.

### 11.6 Final Review and Handover

Before handing over the platform, I would review the test results and remaining issues with the team and garage operator. The handover would explain how to manage reservations, check payments, respond to gate failures and contact support. If issues remain, I would assign an owner and deadline and agree whether each must be fixed before release. The sponsor and garage representative would review the evidence and decide whether to accept or defer release.

| Acceptance Item | Evidence / Owner |
|---|---|
| Required functionality | Required acceptance checks pass, including verified exit and refunds; Grace and Product Owner review. |
| Security and reliability | Security review, permissions, transaction integrity and recovery checks completed; Grace and Bob review. |
| Equipment integration | Physical entry, exit, sensor and fallback checks confirmed with the garage; Frank reviews. |
| Operational readiness | Operator and attendant training, support contacts, documentation, approved deployment and rollback instructions; Bob and Alice review. |
| Open issues | No unresolved release-blocking defects; remaining issues have an owner, due date and accepted disposition. |
| Sponsor acceptance | Sponsor and garage representative approve or defer release based on the evidence. |

I would start with one participating garage and monitor reservation accuracy, payments, occupancy, availability and support issues. If a serious payment, access or occupancy issue occurred during deployment, the team would pause new bookings, protect existing records and follow the approved rollback and reconciliation procedure. I would not recommend expansion until the team had reviewed the first garage's results.

Appendix A summarizes the requirements behind these acceptance checks.

## Appendix A — Requirements Overview

The requirements fall into two groups: what the system should do and how well it should work.

| Requirement group | Count | Basic coverage |
|---|---:|---|
| Functional (FR1-FR33) | 33 | Accounts, parking search and reservations, payments, entry and exit, operator tools, and reports. |
| Non-functional (NFR1-NFR21) | 21 | Security, privacy, accessibility, usability, compatibility, reliability, recovery, and performance. |

## Appendix B — References

These sources support the product comparison in Section 2.5 and the standards and provider checks. I reviewed them on December 2, 2026.

### Product information

- **B01. ParkMobile - Parking integrations:** https://parkmobile.io/parking-providers/integrations
- **B02. PayByPhone - Reservation parking FAQs:** https://support.paybyphone.com/hc/en-001/articles/44058151082641-Reservation-Parking-FAQs
- **B03. SpotHero - How SpotHero Works:** https://spothero.com/faq
- **B04. ParkWhiz - Extending a parking stay:** https://help.parkwhiz.com/support/solutions/articles/60001010474-i-need-to-stay-longer-how-do-i-extend-my-parking-
- **B05. Passport - Platform:** https://www.passportinc.com/product/platform/

### Standards and provider information

- **B06. W3C - WCAG 2.2:** https://www.w3.org/TR/WCAG22/
- **B07. PCI Security Standards Council - PCI DSS:** https://www.pcisecuritystandards.org/standards/pci-dss/
- **B08. Stripe - PCI compliance:** https://stripe.com/guides/pci-compliance
- **B09. Stripe - Refunds:** https://docs.stripe.com/refunds
- **B10. Stripe - Idempotent requests:** https://docs.stripe.com/api/idempotent_requests
- **B11. Apple - User Notifications:** https://developer.apple.com/documentation/usernotifications
- **B12. Google - Firebase Cloud Messaging:** https://firebase.google.com/docs/cloud-messaging

## Appendix C — Supporting Project Postmortem

[Open the FBI Virtual Case File project postmortem](docs/Adetutu_Post_Mortem.docx). I used it as background for the lessons and recommendations in Section 11.
