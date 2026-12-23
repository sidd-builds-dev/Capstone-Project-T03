Technology Stack – Raksha Setu

1. Introduction

The technology stack defines the programming languages, frameworks, databases, APIs and development tools proposed for building Raksha Setu.

The project uses a mobile application architecture with a separate backend and database.

2. Frontend Technologies

2.1 React Native

React Native is a framework used to develop mobile applications using JavaScript or TypeScript and React concepts.

Purpose in Raksha Setu:

- Developing mobile application screens.
- Creating reusable UI components.
- Managing user interactions.
- Integrating device capabilities.
- Communicating with backend APIs.

2.2 JavaScript

JavaScript is the primary programming language proposed for frontend and backend development.

Purpose:

- Application logic.
- Event handling.
- API communication.
- Data processing.

3. Backend Technologies

3.1 Node.js

Node.js is a JavaScript runtime environment used to execute JavaScript outside the browser.

Purpose in Raksha Setu:

- Handling backend operations.
- Processing client requests.
- Managing application logic.
- Connecting with the database.

3.2 Express.js

Express.js is a web framework for Node.js.

Purpose:

- Creating REST APIs.
- Managing routes.
- Handling HTTP requests and responses.
- Implementing middleware.
- Managing authentication and authorization workflows.

4. Database Technology

PostgreSQL

PostgreSQL is an open-source relational database management system.

Purpose in Raksha Setu:

- Storing user information.
- Managing trusted contacts.
- Maintaining emergency records.
- Storing location records where required.
- Maintaining notification and recording metadata.

PostgreSQL supports relational tables, constraints, indexes and transactions.

5. API Communication

REST APIs

REST APIs will provide communication between the mobile application and backend server.

They will allow the frontend to send requests and receive responses using HTTP methods such as GET, POST, PUT and DELETE.

6. Location and Map Integration

React Native Geolocation

A suitable React Native location library will be used to request and retrieve device location with user permission.

Google Maps API

Google Maps Platform may be used to display geographical locations on a map.

7. Notification Technologies

7.1 SMS Service

The project may use an Android-compatible SMS mechanism or an SMS gateway to send emergency messages.

The final choice will depend on device compatibility, platform restrictions, permissions and service requirements.

7.2 Firebase Cloud Messaging

Firebase Cloud Messaging (FCM) may be used for push notifications to supported devices.

FCM push notifications and SMS are different communication mechanisms.

8. Audio Recording

A compatible React Native audio-recording library will be selected to access the microphone and record audio with user permission.

The recording storage mechanism will be selected according to privacy, security and project requirements.

9. Development Tools

Tool| Purpose
Visual Studio Code| Code editor
Android Studio| Android development and emulator tools
Postman| API testing
Git| Version control
GitHub| Repository hosting and collaboration
Node.js| Backend runtime
PostgreSQL tools| Database management

10. Technology Selection Summary

Layer| Proposed Technology
Mobile Frontend| React Native
Programming Language| JavaScript
Backend Runtime| Node.js
Backend Framework| Express.js
Database| PostgreSQL
API Communication| REST API
Location| React Native location library
Maps| Google Maps API
Push Notifications| Firebase Cloud Messaging
SMS| Android SMS mechanism / SMS Gateway
Audio| React Native audio-recording library
Version Control| Git and GitHub

11. Conclusion

The selected technologies provide a foundation for developing a modular mobile application. Their final versions and configurations will be documented as the implementation progresses.