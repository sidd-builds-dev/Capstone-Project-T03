System Architecture – Raksha Setu

1. Introduction

System architecture describes the overall structure of a software application and explains how its different components communicate with each other.

Raksha Setu is proposed to use a client-server architecture consisting of a mobile frontend, backend server, database and external services.

2. Architectural Components

2.1 Mobile Application Layer

The frontend will be developed using React Native.

Responsibilities:

- Displaying application screens.
- Managing user interactions.
- Requesting device permissions.
- Initiating SOS workflows.
- Displaying location information.
- Communicating with backend APIs.

2.2 Backend Layer

The backend will use Node.js and Express.js.

Responsibilities:

- Handling incoming API requests.
- Processing business logic.
- Managing user authentication.
- Managing trusted contacts.
- Recording emergency events.
- Interacting with the database.
- Coordinating supported notification services.

2.3 Database Layer

PostgreSQL will be used to store structured application data.

Responsibilities:

- Maintaining user records.
- Storing trusted contacts.
- Maintaining emergency records.
- Storing relevant location information.
- Maintaining notification and recording metadata.

2.4 External Services Layer

The application may interact with:

- Device GPS/location services.
- Google Maps Platform.
- SMS service or gateway.
- Firebase Cloud Messaging.
- Device microphone and audio-recording capabilities.

3. Proposed Architecture Diagram

             USER
               |
               v
     React Native Mobile App
               |
               v
       REST API Communication
               |
               v
       Node.js + Express.js
               |
        +------+------+
        |             |
        v             v
   PostgreSQL    Business Logic
        |             |
        +------+------+
               |
               v
       External Services
        /      |       \
       v       v        v
     GPS     SMS       FCM
       |
       v
  Google Maps

The diagram represents the proposed logical architecture. Actual integration may differ during implementation.

4. Working Flow

1. The user opens the Raksha Setu application.
2. The user registers or logs in.
3. The application loads the user's profile and configured trusted contacts.
4. The user grants the required device permissions.
5. During an emergency, the user activates the SOS feature.
6. The application initiates the configured emergency workflow.
7. The device location is retrieved where permission and location services are available.
8. The backend processes the relevant emergency information.
9. Configured notification services are used to communicate with trusted contacts.
10. The application displays the available response status to the user.

5. Communication Between Components

Component| Communicates With| Purpose
React Native App| Express API| Sends and receives application data
Express API| PostgreSQL| Stores and retrieves records
Mobile App| GPS Services| Retrieves device location
Mobile App| Maps| Displays location information
Backend / Notification Service| SMS Gateway| Sends SMS notifications
Backend / FCM| Mobile Devices| Sends push notifications

6. Architectural Considerations

- Authentication and authorization must be implemented.
- Sensitive information must be protected during transmission and storage.
- API requests should be validated.
- Device permissions must be handled properly.
- Errors and failed network requests must be managed.
- Emergency workflows should provide clear feedback to users.

7. Conclusion

The proposed architecture separates the mobile interface, backend processing, database operations and external integrations. This separation improves modularity and makes the application easier to maintain and extend.