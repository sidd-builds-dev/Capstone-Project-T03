Functional Requirements – Raksha Setu

1. Introduction

Functional requirements describe the operations and services that a software system must provide.

This document defines the proposed functional requirements of the Raksha Setu mobile application.

2. User Management

FR-01: User Registration

The system shall allow a new user to register using the required information.

FR-02: User Login

The system shall allow registered users to authenticate themselves.

FR-03: User Profile Management

The system shall allow users to view and update permitted profile information.

FR-04: Logout

The system shall allow authenticated users to log out.

3. Trusted Contact Management

FR-05: Add Trusted Contact

The system shall allow users to add trusted emergency contacts.

FR-06: View Trusted Contacts

The system shall display the contacts registered by the user.

FR-07: Update Trusted Contact

The system shall allow users to update contact information.

FR-08: Delete Trusted Contact

The system shall allow users to remove unwanted contacts.

4. SOS Emergency Module

FR-09: SOS Activation

The system shall provide an interface for initiating an SOS emergency workflow.

FR-10: Emergency Record Creation

The system shall maintain an emergency record when the SOS workflow is successfully initiated.

FR-11: Emergency Cancellation

The system shall provide a mechanism to cancel an active emergency workflow where supported.

FR-12: Emergency Status

The system shall display the available status of the emergency request.

5. GPS Location Module

FR-13: Location Permission

The system shall request the necessary location permission from the user.

FR-14: Location Retrieval

The system shall retrieve device location when permission and location services are available.

FR-15: Location Sharing

The system shall support sharing available location information with authorized trusted contacts.

FR-16: Map Display

The system shall display location information on a map when the map service is available.

6. SMS Notification Module

FR-17: Emergency Message Preparation

The system shall prepare an emergency notification containing relevant information.

FR-18: SMS Delivery Request

The system shall initiate an SMS delivery request through the selected supported service.

FR-19: Delivery Status

The system shall display delivery information when such information is provided by the selected service.

7. Audio Recording Module

FR-20: Microphone Permission

The system shall request microphone permission before recording audio.

FR-21: Start Recording

The system shall allow the user to initiate audio recording.

FR-22: Stop Recording

The system shall allow the user to stop an active recording.

FR-23: Recording Management

The system shall provide the configured mechanism for accessing and managing recordings.

8. Disguise Mode

FR-24: Disguise Interface

The system shall provide a discreet interface as designed for the application.

FR-25: Access to Selected Functions

The system shall allow access to selected safety functions through the configured Disguise Mode interaction.

9. Security and Administration

FR-26: Authentication

The system shall authenticate users before allowing access to protected features.

FR-27: Authorization

The system shall restrict protected information and operations to authorized users.

FR-28: Input Validation

The system shall validate user input before processing it.

10. Conclusion

These functional requirements define the expected behaviour of Raksha Setu. They will be reviewed and updated as the application design and implementation become more detailed.