## 1. Introduction

During my internship, I am working with Setu AI, a web-based enterprise application that provides email and collaboration features.

My learning and testing activities focus on understanding web technologies, application architecture, email communication protocols, API functionality, and application testing.

## 2. Technologies and Concepts Learned

### Web Technologies
- HTML – Defines the structure of web pages.
- CSS – Handles styling and layout.
- JavaScript – Provides dynamic functionality.
- React.js – Used for frontend user interface development.
- REST APIs – Enable communication between frontend and backend.
- JSON – Used for exchanging structured data.

### Email Communication Protocols

**SMTP (Simple Mail Transfer Protocol)**
- Used for sending emails.
- Supports email transfer between mail servers.

**IMAP (Internet Message Access Protocol)**
- Used to access emails stored on mail servers.
- Synchronizes mailbox information across devices.

**JMAP (JSON Meta Application Protocol)**
- A modern JSON-based protocol for accessing and managing email data over HTTP.

### Mail Server

**Stalwart Mail Server**
- Supports email communication protocols.
- Provides SMTP, IMAP and JMAP functionality.
- Handles email delivery and mailbox access.

## 3. Application Architecture

The application can be understood through the following layers:

1. Presentation Layer – Frontend user interface.
2. Application Layer – Backend services and business logic.
3. Data Layer – Database and application information.
4. Email Infrastructure – Mail server and email protocols.

## 4. Email Features Studied and Tested

- Inbox
- Sent
- Drafts
- Scheduled Emails
- Trash
- Junk / Spam
- Archive
- Starred Emails
- CC and BCC
- Reply and Reply All
- Email Attachments
- Email Groups
- Distribution Lists (DL)
- External Email Communication

## 5. Email Groups and Distribution Lists

Studied the definitions, functionality and differences between Groups and Distribution Lists.

Testing activities included:
- Creating email groups and distribution lists.
- Sending emails to multiple members.
- Understanding Reply and Reply All behaviour.
- Checking recipient visibility.
- Removing members and observing the impact.
- Understanding membership and email delivery behaviour.

## 6. API and HTTP Concepts

Studied HTTP methods used in web applications:

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create or submit information |
| PUT | Update complete resources |
| PATCH | Update specific fields |
| DELETE | Remove resources |

Also studied HTTP status codes and their meanings.

## 7. External Email Testing

### Testing Objective

To investigate why external Gmail messages were not reaching the updated development environment.

### Environments Compared

- Existing environment: https://setu-dev.yntec.in/email
- Updated environment: https://dev.local.yntec.in/email

### Testing Activities

1. Verified external email sending from Gmail.
2. Checked whether emails reached the Setu AI mailbox.
3. Compared email functionality across both environments.
4. Investigated possible mail server and API integration issues.
5. Observed email receiving and mailbox display behaviour.

### Testing Observation

External email functionality was working in the existing development environment, while incoming external Gmail messages were not appearing in the updated development environment during testing.

Further investigation is required to identify the root cause.

## 8. Git and Development Workflow

Studied Git version control concepts:

- Repository management.
- Branch creation.
- Development and production branches.
- Feature branches.
- Commit and push operations.
- Pull requests.
- Code review and merging.

## 9. Key Learnings

- Understanding full-stack web application architecture.
- Learning frontend and backend communication.
- Understanding REST APIs and JSON.
- Learning SMTP, IMAP and JMAP protocols.
- Understanding email groups and distribution lists.
- Performing functional and comparative testing.
- Identifying issues in development environments.
- Understanding Git branching and collaboration workflows.

## 10. Conclusion

This internship has helped me gain practical knowledge of web technologies, enterprise email applications, mail server architecture, API communication, and software testing.

I am continuing to improve my technical understanding through hands-on learning, application testing, and development activities.

---
