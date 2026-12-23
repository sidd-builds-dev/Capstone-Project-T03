Non-Functional Requirements – Raksha Setu

1. Introduction

Non-functional requirements define the quality attributes, performance expectations, security considerations and operational constraints of a software system.

They explain how the Raksha Setu application should perform rather than only describing what it should do.

2. Usability

- The interface should be simple and understandable.
- Important emergency features should be easy to locate.
- Navigation should be consistent.
- Instructions and error messages should be clear.
- The application should support an accessible interface.

3. Performance

- Common application operations should respond within a reasonable time.
- API requests should be processed efficiently.
- Unnecessary database operations should be minimized.
- Location updates should follow the configured update policy.

4. Security

- User authentication should be implemented.
- Protected APIs should enforce authorization.
- Passwords must not be stored in plain text.
- Sensitive information should be transmitted through secure connections.
- Input validation should be performed.
- Secrets and API credentials must not be exposed in the source repository.

5. Privacy

- The application should request only necessary permissions.
- Location access should follow the user's consent and application requirements.
- Microphone access should require appropriate permission.
- Users should be informed about the collection and use of personal information.
- Retention and deletion policies should be defined for sensitive records.

6. Reliability

- The application should handle unexpected errors gracefully.
- Network failures should not cause uncontrolled application behaviour.
- Failed notification requests should be reported appropriately.
- Emergency workflow status should be communicated accurately.

7. Availability

- The backend should be accessible when its hosting service is operational.
- The application should communicate service unavailability clearly.
- External services should be monitored for availability.

8. Maintainability

- The source code should be modular.
- Frontend and backend responsibilities should be separated.
- APIs should follow consistent naming conventions.
- Documentation should be updated when implementation changes.
- Version control should be maintained using Git and GitHub.

9. Compatibility

- The mobile application should support the Android versions selected for the project.
- Device-specific permission behaviour should be considered.
- Different screen sizes should be supported.
- Third-party library compatibility should be checked.

10. Scalability

- The backend should be designed to support future increases in users and requests.
- Database indexes should be considered where appropriate.
- Application modules should be designed for future expansion.

11. Conclusion

These non-functional requirements establish the expected quality standards for Raksha Setu. They will guide implementation and testing throughout development.