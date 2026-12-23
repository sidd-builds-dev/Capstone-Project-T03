Database Documentation – Raksha Setu

1. Introduction

Database documentation describes how application information is organized, stored and managed.

Raksha Setu proposes to use PostgreSQL, a relational database management system, for storing structured application information.

2. Database Objectives

The database is intended to:

- Store user account information.
- Maintain trusted contact details.
- Store emergency records.
- Maintain relevant location information.
- Store notification records.
- Maintain audio recording metadata.

3. Proposed Database Tables

3.1 Users

Stores registered user information.

Field| Suggested Data Type| Description
user_id| UUID| Primary key
full_name| VARCHAR(100)| User's name
email| VARCHAR(255)| Email address, if used
phone_number| VARCHAR(20)| Contact number
password_hash| TEXT| Hashed password
created_at| TIMESTAMP| Account creation time
updated_at| TIMESTAMP| Last update time

3.2 Trusted_Contacts

Stores emergency contacts associated with users.

Field| Suggested Data Type| Description
contact_id| UUID| Primary key
user_id| UUID| Reference to Users
contact_name| VARCHAR(100)| Contact's name
phone_number| VARCHAR(20)| Contact number
relationship| VARCHAR(50)| Relationship with user
created_at| TIMESTAMP| Record creation time

3.3 Emergency_Records

Stores emergency events initiated by users.

Field| Suggested Data Type| Description
emergency_id| UUID| Primary key
user_id| UUID| Reference to Users
emergency_type| VARCHAR(50)| Type of emergency
status| VARCHAR(30)| Current emergency status
started_at| TIMESTAMP| Activation time
cancelled_at| TIMESTAMP| Cancellation time, if applicable

3.4 Location_Records

Stores relevant location information associated with an emergency.

Field| Suggested Data Type| Description
location_id| UUID| Primary key
emergency_id| UUID| Reference to Emergency_Records
latitude| DECIMAL(10,7)| Latitude
longitude| DECIMAL(10,7)| Longitude
recorded_at| TIMESTAMP| Location timestamp

3.5 Notifications

Stores notification request and status information.

Field| Suggested Data Type| Description
notification_id| UUID| Primary key
emergency_id| UUID| Related emergency
contact_id| UUID| Intended trusted contact
notification_type| VARCHAR(30)| SMS or push
status| VARCHAR(30)| Request status
created_at| TIMESTAMP| Creation time

3.6 Audio_Records

Stores metadata about audio recordings.

Field| Suggested Data Type| Description
audio_id| UUID| Primary key
emergency_id| UUID| Related emergency
storage_reference| TEXT| Private storage reference
duration_seconds| INTEGER| Recording duration
created_at| TIMESTAMP| Recording creation time

The actual audio file should be stored using an appropriately secured storage mechanism rather than directly inside an ordinary database field.

4. Proposed Relationships

- One user can have multiple trusted contacts.
- One user can initiate multiple emergency records.
- One emergency record can have multiple location records.
- One emergency record can generate multiple notification records.
- One emergency record may be associated with audio recording metadata.

5. Relationship Overview

USERS
  |
  |------ TRUSTED_CONTACTS
  |
  |------ EMERGENCY_RECORDS
              |
              |------ LOCATION_RECORDS
              |
              |------ NOTIFICATIONS
              |
              |------ AUDIO_RECORDS

6. Database Constraints

The proposed database design will use:

- Primary keys to uniquely identify records.
- Foreign keys to maintain relationships.
- NOT NULL constraints for required fields.
- UNIQUE constraints where appropriate.
- CHECK constraints for valid status values.
- Indexes for frequently searched fields.

7. Security Considerations

- Passwords must be stored as secure hashes.
- Access to personal records must be restricted.
- Sensitive location information should have limited retention.
- Database credentials must be stored outside public source code.
- Backups must be protected.

8. Conclusion

The proposed PostgreSQL structure provides a foundation for managing user, contact, emergency, location and notification information. The final schema will be updated according to actual application requirements.