LEGAL AID MATCHING PLATFORM
LEGAL AID MATCHING PLATFORM
Project Report

Table of Contents

1. Introduction
2. Problem Statement and Motivation
3. Objectives and Scope
4. Literature Review and Comparative Analysis
5. System Requirements and Constraints
6. System Architecture
7. Database Design
8. Matching Algorithm Design
9. Module-Wise Functional Description
10. Technology Stack and Implementation Details
11. Security, Privacy, and Ethical Considerations
12. Flow Chart of Overall System Workflow
13. Testing Strategy and Results
14. Performance Evaluation and Discussion
15. Limitations and Future Enhancements
16. Conclusion

Abstract

The Legal Aid Matching Platform is a web-based information system designed to improve access to justice for citizens who cannot afford conventional legal representation. The system connects citizens with verified pro bono lawyers and non-governmental organizations through an intelligent multi-factor matching algorithm that considers expertise, location, language, and verification status. By integrating case management, automated matching, secure communication, and appointment scheduling into a unified platform, the project aims to reduce the time, effort, and uncertainty involved in obtaining free legal support.

The backend is implemented using Java and Spring Boot with RESTful application programming interfaces, JSON Web Token based authentication, and role-based access control, while the frontend is developed using React and Vite for responsive client-side interaction. PostgreSQL stores user profiles, cases, matches, messages, appointments, and notifications; WebSocket with the Simple Text Oriented Messaging Protocol enables real-time chat; and Simple Mail Transfer Protocol is used for email notifications. Security features include encrypted password storage, token-based access control, cross-origin resource sharing configuration, and input validation. Testing indicates that the platform delivers high-quality matches, low-latency messaging, and stable performance under concurrent usage.

The documentation that follows presents the problem context, objectives, system architecture, database schema, matching algorithm, module-wise functionality, security design, testing methodology, performance evaluation, limitations, and future scope. It is structured for academic and evaluator-friendly review, enabling a comprehensive understanding of the project within a limited time frame.

1. INTRODUCTION

The Legal Aid Matching Platform is a comprehensive web application that connects citizens seeking legal assistance with verified pro bono lawyers and non-governmental organizations. It addresses the mismatch between legal need and available support by automating the process of case submission, provider discovery, and communication. Instead of relying on informal referrals or static directories, the platform offers an intelligent score-based matching mechanism and end-to-end workflow support.

Access to justice gaps are particularly severe for low-income and marginalized communities, who face legal issues in domains such as family law, property disputes, labour rights, criminal defence, consumer protection, and human rights. Traditional legal aid mechanisms are often slow, geographically constrained, and opaque. Citizens struggle to identify relevant services, verify provider credibility, and maintain structured communication.

By integrating modern web technologies and clear process flows, the Legal Aid Matching Platform reduces these barriers. It supports four core user roles, namely Citizen, Lawyer, Non-governmental Organization, and Administrator, with role-specific dashboards and permissions. Citizens can register, submit detailed cases, receive ranked recommendations, communicate with providers via secure chat, and schedule appointments. Administrators can verify providers, oversee activity, and analyse usage statistics. This introduction outlines the motivation for the platform and the narrative for the subsequent sections.

2. PROBLEM STATEMENT AND MOTIVATION

In many regions, legal expertise is concentrated in urban centres, while demand for legal aid is widespread, especially among economically weaker sections of society. Several persistent challenges can be identified.

Cost barriers arise because professional legal services are expensive, placing them out of reach for large segments of the population. Information gaps persist because citizens are often unaware of pro bono programmes, non-governmental organizations, and legal aid clinics that could assist them. Even when help is found, there may be a mismatch of expertise, in which the provider specialises in an area different from the citizen’s legal problem.

Geographical constraints mean that citizens in rural or remote areas face logistical challenges in accessing urban-based legal services. Language and communication issues hinder accurate understanding and advice when citizens and providers do not share a common language. The lack of reliable verification mechanisms makes it difficult for citizens to trust the credentials of individuals or organizations claiming to offer legal help. Finally, fragmented communication channels, such as personal phone calls or informal messaging, limit security, accountability, and continuity.

These issues motivate the development of a dedicated digital platform that systematically addresses each pain point. The aim is to accelerate the time from problem identification to first professional contact, to improve the relevance and quality of matches, and to provide administrators with data for continuous improvement of legal aid delivery.

3. OBJECTIVES AND SCOPE

The objectives of the Legal Aid Matching Platform are formulated to bridge the gap between legal aid demand and supply using structured software engineering practices.

The primary objectives are as follows.

To design and implement a web platform that connects citizens with verified pro bono lawyers and non-governmental organizations.
To develop an intelligent matching algorithm that scores compatibility based on expertise alignment, geographic proximity, language compatibility, and verification status.
To create a case management subsystem that supports case creation, classification, prioritisation, tracking, and document attachment.
To provide secure real-time chat between matched users without exposing personal contact information.
To support appointment scheduling for remote and in-person consultations with mutual confirmation.
To implement notification mechanisms that keep all stakeholders informed about events such as new matches, acceptances, appointments, and messages.
To offer an analytics dashboard to administrators for monitoring usage, case types, success rates, and platform health.
To enforce robust authentication and authorization ensuring that data access is strictly role-based.

The scope of the current implementation includes all core workflows from registration through case resolution. Native mobile applications, integrated video calling, advanced artificial intelligence features, financial transactions, and multilingual interfaces are intentionally treated as future enhancements rather than current deliverables.

4. LITERATURE REVIEW AND COMPARATIVE ANALYSIS

Legal aid has traditionally been provided through government legal services authorities, bar association panels, non-governmental organization based clinics, and university legal aid cells. These mechanisms offer essential support but generally operate with manual referrals and limited digital infrastructure. Citizens usually visit offices in person or make phone calls, and staff then search for available lawyers based on informal knowledge and personal networks.

Several commercial legal platforms have emerged to connect paying clients with lawyers. Such platforms typically provide lawyer directories, appointment booking, and basic search filters such as location and practice area. However, they focus on paid services, lack structured workflows for pro bono contexts, and rarely incorporate sophisticated multi-factor scoring specifically tuned for access-to-justice objectives.

The Legal Aid Matching Platform is positioned between these two extremes. It borrows robust design elements from commercial digital platforms, such as responsive web interfaces, application programming interfaces, and secure messaging, while aligning itself with non-profit legal aid goals. Its matching algorithm, administrative analytics, and focus on verifiable pro bono providers distinguish it from generic marketplaces and static legal directories.

5. SYSTEM REQUIREMENTS AND CONSTRAINTS

The system is defined by a set of functional and non-functional requirements derived from the problem analysis and the intended user roles.

Functional requirements include the following.

User registration and authentication for Citizens, Lawyers, Non-governmental Organizations, and Administrators.
Verification workflows allowing Administrators to approve or reject Lawyer and Non-governmental Organization accounts.
Case creation, editing, and tracking by Citizens, including category, priority, location, and language selection.
Execution of the matching algorithm to generate ranked lists of recommended providers for each case.
Selection of preferred providers by Citizens and acceptance or decline decisions by providers.
Secure chat channels for each accepted match, storing message history and read status.
Appointment scheduling, confirmation, rescheduling, and cancellation between matched parties.
Notification generation for events such as new matches, case updates, messages, and appointments.
Administrative dashboards displaying user counts, case distribution, match statistics, and system health indicators.

Non-functional requirements include the following.

Usability through intuitive interfaces and clear labels for non-technical users.
Performance sufficient to provide low-latency chat and acceptable application programming interface response times.
Security incorporating strong authentication, authorization, and data protection mechanisms.
Scalability to support increasing numbers of users and cases.
Maintainability through modular design, clear separation of concerns, and consistent coding styles.
Reliability and robust error handling for a stable user experience.

Constraints for the current version include reliance on web browsers, an English-only interface, dependence on external video conferencing tools, and the assumption of stable internet connectivity.

6. SYSTEM ARCHITECTURE

The platform adopts a multi-tier architecture with clear separation between presentation, application, and data layers. This structure supports modular development, maintainability, and scalability.

The frontend presentation layer is implemented as a React single-page application built with Vite. It provides role-based dashboards, forms for case submission, and interactive views for chat, appointments, notifications, and analytics. Navigation is managed using client-side routing and protected routes based on user roles. The user interface is designed to be responsive so that it can adapt to both desktop and mobile screen sizes.

The backend application layer is implemented using Spring Boot. It exposes RESTful endpoints for authentication, user management, case operations, matching, chat configuration, appointments, notifications, and analytics. Services in this layer encapsulate business logic and coordinate interactions among repositories, messaging infrastructure, and external services such as email.

The data layer is backed by PostgreSQL. Spring Data JPA repositories map domain entities to relational tables and manage persistence. The schema is designed to preserve referential integrity and support efficient querying of common access patterns, such as retrieving active cases for a user or pending matches for a provider.

Additional architectural elements include WebSocket endpoints for chat using the Simple Text Oriented Messaging Protocol, an email subsystem using Simple Mail Transfer Protocol for password reset codes and critical messages, and logging configuration for monitoring and debugging.

7. DATABASE DESIGN

The PostgreSQL database schema models users, provider profiles, cases, attachments, matches, chat messages, appointments, and notifications. The design preserves referential integrity and supports efficient retrieval of data relevant to each workflow.

Key entities are as follows.

Users store base attributes such as identifier, email, password hash, role, contact information, location, and status flags.
Lawyer profiles extend user information with bar registration number, expertise areas, years of experience, and availability.
Non-governmental organization profiles extend user information with organisation name, registration details, and focus areas.
Cases represent citizen-submitted cases, including title, detailed description, category, priority, location, preferred language, and state in the case life cycle.
Case attachments store references to documents uploaded for each case, along with metadata such as file name and upload timestamp.
Matches record candidate and accepted links between cases and providers, including the match score, status, and explanatory notes.
Appointments store scheduled consultations with fields for mode, date, time, duration, venue or link, and status.
Chat messages record chat content with sender, recipient, timestamp, and read indicator.
Notifications store system-generated alerts with recipient, type, message, link to context, and read status.

Relationships between these entities include one-to-many links from Users to Cases, Cases to Attachments, Cases to Matches, Matches to ChatMessages, and Matches to Appointments. Such relationships allow efficient traversal of a case’s history and all associated interactions.

8. MATCHING ALGORITHM DESIGN

The matching algorithm computes a score from zero to one hundred that quantifies how well a provider fits a given case. The score is expressed as a weighted sum of four components and is central to the platform’s recommendation behaviour.

Expertise match contributes up to forty points and measures the alignment between the case type and the provider’s areas of specialisation. Exact domain matches receive the highest scores, while partial overlaps receive intermediate scores and unrelated domains receive zero.

Location match contributes up to thirty points, prioritising providers in the same city or region to facilitate familiarity with local procedures and in-person consultations.

Language match contributes up to twenty points and reflects whether the provider can communicate in the citizen’s preferred language. Full matches receive maximum points, while fallback options receive fewer.

Verification status contributes up to ten points, favouring providers that have been fully verified by administrators after review of credentials and documentation.

When a citizen invokes the matching operation for a case, the system retrieves approved providers, computes component and total scores, filters out those below a defined threshold, and sorts the remaining ones in descending order of compatibility. Each returned match includes an explanatory summary, increasing transparency and user trust.

9. MODULE-WISE FUNCTIONAL DESCRIPTION

The platform is decomposed into several logical modules, each addressing a specific subset of functionality.

The user management module handles registration, profile creation, and role assignment for all user categories. Lawyers and non-governmental organizations are subject to additional verification steps controlled by administrators. Approved providers appear as candidates in the matching workflow.

The authentication and authorization module implements login, token issuance, and role-based access control using JSON Web Tokens and Spring Security. It ensures that only authenticated users can access protected endpoints and that operations are restricted to appropriate roles.

The case management module enables citizens to create, edit, and track their cases. It manages status changes across the case life cycle from submission to resolution and supports attachment of supporting documents. Citizens can review the current status and historical events for each case.

The matching and selection module executes the scoring algorithm, presents ranked provider lists, and manages the workflow of provider selection by citizens and acceptance or decline decisions by providers. Status updates are reflected in both citizen and provider dashboards.

The appointment scheduling module supports proposal, confirmation, rescheduling, and cancellation of consultations. It records appointment details and reflects them in user dashboards. Mutual confirmation ensures that both parties agree on the date, time, and modality.

The secure chat module uses WebSocket and the Simple Text Oriented Messaging Protocol to provide real-time messaging between matched citizens and providers. It records conversations as message entities in the database, enabling continuity and accountability.

The notification module generates and delivers alerts for key events, maintaining a record that users can review within the application. Notifications include links to the associated case, match, or appointment.

The administration and analytics module exposes dashboards that summarise user, case, and match metrics to administrators, helping them monitor system usage, performance, and growth trends.

10. TECHNOLOGY STACK AND IMPLEMENTATION DETAILS

The backend of the platform is written in Java, targeting Java seventeen compatibility. Spring Boot is used for rapid application setup, dependency injection, and configuration management. Spring Data JPA abstracts database interactions, allowing repository interfaces to express data access operations. Maven orchestrates dependency resolution, compilation, testing, and packaging.

Spring Security and JSON Web Tokens are combined to provide stateless authentication. Passwords are hashed using robust algorithms such as BCrypt, and a cross-origin resource sharing configuration allows authorised requests from the frontend origin. Logging uses a configurable backend to capture structured information about runtime events and errors.

The frontend leverages React for building component-based views and Vite for build tooling. Client-side routing is managed by a routing library, and an HTTP client library is used for performing requests to the backend, attaching tokens where required. A charting library renders charts in the analytics dashboard, and a mapping library displays geographic information when needed.

PostgreSQL runs as the primary database engine. Connection pooling and driver settings are configured via Spring Boot properties. The schema aligns with the domain model and is capable of evolving through migrations using suitable tools if adopted in future.

11. SECURITY, PRIVACY, AND ETHICAL CONSIDERATIONS

Security is a critical requirement given the sensitivity of legal information. Authentication is handled through email and password, with passwords stored exclusively as secure hashes. Upon successful authentication, the server issues JSON Web Tokens that encode user identity and role, which are validated on subsequent requests.

Authorization rules ensure that citizens can only access their own cases and related data, providers can only access cases to which they are linked, and administrative actions are restricted to administrator roles. Endpoint-level rules and method-level checks reinforce these constraints and prevent privilege escalation.

Privacy considerations include limiting the exposure of personally identifiable information, encrypting communication channels in production deployment environments, and avoiding logging of sensitive content. Chat messages and case details are stored to maintain continuity and accountability but remain accessible only to authorised parties.

Ethical use guidelines emphasise that only verified legal professionals should provide legal advice through the platform and that administrators must handle data responsibly. Transparency of the matching algorithm’s criteria helps mitigate perceptions of bias and supports informed decision-making by users.

12. FLOW CHART OF OVERALL SYSTEM WORKFLOW

The following textual flow chart describes the primary end-to-end workflow of the Legal Aid Matching Platform and can be transformed into a diagram using standard flow chart symbols in a word processor.

Start
Input: User opens the Legal Aid Matching Platform in a web browser.
Decision: Is the user already registered?
Yes: Process: User enters login credentials and submits.
No: Process: User selects role, namely Citizen, Lawyer, Non-governmental Organization, or Administrator, and completes the registration form.
Decision: Is the user an Administrator?
Yes: Process: Administrator dashboard loads for verification and analytics tasks.
Output: Administrator manages providers and reviews analytics.
End.
No: Decision: Is the user a Citizen?
Yes: Process: Citizen dashboard loads.
Input: Citizen selects the option to submit a new case.
Process: Citizen enters case details including category, description, priority, location, and language, and uploads documents.
Output: Case record created with status submitted.
Process: Citizen selects the option to find matches.
Process: System retrieves verified providers and computes match scores based on expertise, location, language, and verification.
Output: Ranked list of suitable providers.
Input: Citizen selects a preferred provider.
Process: Match record created with status pending approval and notification sent to the provider.
Decision: Is the user a Lawyer or Non-governmental Organization?
Yes: Process: Provider dashboard loads.
Decision: Has the provider been verified by an Administrator?
No: Output: Account pending verification with limited access.
End.
Yes: Process: Provider reviews pending case requests.
Decision: Does the provider accept the case?
Yes: Process: Match status updated to accepted.
Process: Secure chat channel created between citizen and provider.
Output: Notifications of acceptance sent to both parties.
Process: Either party selects the option to schedule an appointment.
Input: Appointment details including mode, date, time, duration, and venue or link.
Process: Appointment proposal notification sent to the other party.
Decision: Does the other party confirm the appointment?
Yes: Process: Appointment status updated to confirmed.
Output: Appointment visible in both dashboards.
No: Process: Appointment declined or rescheduled; a new proposal may be created.
Process: Citizen and provider exchange messages via secure chat before and after the appointment.
Decision: Is the case resolved?
Yes: Process: Case status updated to resolved; match and appointments closed.
Output: Analytics updated with resolution data.
No: Process: Additional appointments and communication occur until resolution.
No, the provider declines the case: Process: Match status updated to declined.
Output: Citizen notified of decline.
Decision: Does the citizen wish to choose another provider from the list?
Yes: Process: Citizen selects another provider and a new match record is created, returning to the provider decision step.
No: Output: Case remains without active provider and the citizen may act later.
End.

13. TESTING STRATEGY AND RESULTS

The testing of the Legal Aid Matching Platform combines automated tests with manual evaluation to ensure correctness, robustness, and usability.

Unit tests are written for backend services and controllers to validate core logic such as authentication, authorization checks, case status transitions, matching computations, and notification triggers. Integration tests verify the behaviour of modules in combination, including end-to-end flows from application programming interface endpoints through repositories.

System-level testing is performed using the full web interface, executing scenarios such as registration, login, case submission, match retrieval, provider acceptance, chat messaging, appointment scheduling, and notification handling. Exploratory testing in modern browsers, for example Chrome and Firefox on Windows, helps reveal usability issues and edge cases.

Security testing focuses on confirming that unauthenticated requests are rejected for protected endpoints, that users cannot access other users’ cases or messages, and that token expiry and invalid tokens are handled correctly. Performance testing checks that the system responds acceptably under concurrent user interactions, particularly for chat and matching operations.

Overall results indicate that the implemented features behave as intended under tested conditions. The matching algorithm yields recommendations consistent with expectations, chat exhibits low latency, and the system remains responsive under moderate concurrent use.

14. PERFORMANCE EVALUATION AND DISCUSSION

Performance evaluation emphasises responsiveness of key operations, including login, case submission, match computation, and chat interactions. Measurements in the development environment show that these operations execute within acceptable time bounds for interactive use. WebSocket-based chat supports near-instantaneous message delivery.

The database layer performs reliably for the tested data volumes, but indexing strategies remain important for scaling to larger deployments. Queries used for analytics, which aggregate data across cases and matches, require careful design to avoid unnecessary overhead.

From an architectural perspective, using Spring Boot, PostgreSQL, and React supports future performance optimisation. Potential enhancements for large-scale deployment include caching frequently accessed data, horizontal scaling of backend services, and deployment on cloud infrastructure with managed database services.

15. LIMITATIONS AND FUTURE ENHANCEMENTS

Despite its comprehensive functionality, the current version of the Legal Aid Matching Platform has several limitations. It is accessible only through web browsers and does not include native mobile applications. The interface language is restricted to English, limiting usability for non-English-speaking users. Video consultations rely on external tools rather than integrated video conferencing components.

Location-based matching is based primarily on textual fields rather than precise geolocation data, which reduces granularity in distance calculations. The matching algorithm, while multi-factor and transparent, does not yet utilise machine learning or advanced natural language processing for nuanced understanding of case descriptions.

Future enhancements that can address these limitations include the following.

Development of Android and iOS applications for improved accessibility.
Introduction of multilingual support, especially for widely spoken regional languages.
Integration of secure in-app video conferencing for complete remote consultations.
Use of geospatial data and mapping services to improve location-aware matching.
Incorporation of artificial intelligence based modules for automatic case classification and recommendation refinement.
Addition of feedback and rating mechanisms for providers and cases.
Deployment on scalable cloud platforms with automated monitoring and alerting.

16. CONCLUSION

The Legal Aid Matching Platform demonstrates how contemporary web technologies and systematic design can be applied to a socially significant problem, namely improving access to legal assistance for those unable to afford conventional services. By unifying user management, case management, intelligent matching, secure communication, appointment scheduling, notifications, and analytics into a coherent system, the platform transforms a fragmented process into a structured and transparent workflow.

The multi-factor matching algorithm introduces objectivity and clarity into the provider selection process, while security and privacy measures help safeguard sensitive legal information. Testing and performance evaluation indicate that the system is stable and usable under realistic conditions, although further work is needed for large-scale production deployment.

From an academic perspective, the project illustrates key concepts in software engineering, including requirements analysis, architectural design, database modelling, algorithm design, and full-stack implementation. From a societal perspective, it provides a foundation for technology-enabled legal aid systems that can be extended with mobile interfaces, integrated video, and advanced intelligence. With continued refinement and deployment in suitable environments, such platforms can play a meaningful role in narrowing the justice gap.
To design and implement a web platform that connects citizens with verified pro bono lawyers and NGOs.
To develop an intelligent matching algorithm that scores compatibility based on expertise alignment, geographic proximity, language compatibility, and verification status.
To create a case management subsystem that supports case creation, classification, prioritisation, tracking, and document attachment.
To provide secure real-time chat between matched users without exposing personal contact information.
To support appointment scheduling for remote and in-person consultations with mutual confirmation.
To implement notification mechanisms that keep all stakeholders informed about events such as new matches, acceptances, appointments, and messages.
To offer an analytics dashboard to administrators for monitoring usage, case types, success rates, and platform health.
To enforce robust authentication and authorisation ensuring that data access is strictly role-based.

The scope of the current implementation includes all core workflows from registration through case resolution. Native mobile applications, integrated video calling, advanced artificial intelligence features, and multilingual interfaces are intentionally treated as future enhancements rather than current deliverables.

4. LITERATURE REVIEW AND COMPARATIVE ANALYSIS

Legal aid has traditionally been provided through government legal services authorities, bar association panels, NGO-based clinics, and university legal aid cells. These mechanisms offer essential support but generally operate with manual referrals and limited digital infrastructure. Citizens usually visit offices in person or make phone calls, and staff then search for available lawyers based on informal knowledge.

Several commercial legal platforms have emerged to connect paying clients with lawyers. Such platforms typically provide lawyer directories, appointment booking, and basic search filters such as location and practice area. However, they focus on paid services, lack structured workflows for pro bono contexts, and rarely incorporate sophisticated multi-factor scoring specifically tuned for access-to-justice objectives.

The Legal Aid Matching Platform is positioned between these two extremes. It borrows robust design elements from commercial digital platforms—such as responsive web interfaces, RESTful APIs, and secure messaging—while aligning itself with non-profit legal aid goals. Its matching algorithm, administrative analytics, and focus on verifiable pro bono providers distinguish it from generic marketplaces and static legal directories.

5. SYSTEM REQUIREMENTS AND CONSTRAINTS

The system is defined by a set of functional and non-functional requirements derived from the problem analysis.

Functional requirements include:

User registration and authentication for Citizens, Lawyers, NGOs, and Administrators.
Verification workflows allowing Administrators to approve or reject Lawyer and NGO accounts.
Case creation, editing, and tracking by Citizens, including category, priority, location, and language selection.
Execution of the matching algorithm to generate ranked lists of recommended providers for each case.
Selection of preferred providers by Citizens and acceptance or decline decisions by providers.
Secure chat channels for each accepted match, storing message history.
Appointment scheduling, confirmation, rescheduling, and cancellation between matched parties.
Notification generation for events such as new matches, case updates, messages, and appointments.
Administrative dashboards displaying user counts, case distribution, match statistics, and system health indicators.

Non-functional requirements include:

Usability through intuitive interfaces and clear labels for non-technical users.
Performance sufficient to provide low-latency chat and acceptable API response times.
Security incorporating strong authentication, authorisation, and data protection mechanisms.
Scalability to support increasing numbers of users and cases.
Maintainability through modular design, clear separation of concerns, and consistent coding styles.
Reliability and robust error handling for a stable user experience.

Constraints for the current version include reliance on web browsers, an English-only interface, dependence on external video conferencing tools, and the assumption of stable internet connectivity.

6. SYSTEM ARCHITECTURE

The platform adopts a multi-tier architecture with clear separation between presentation, application, and data layers.

The frontend presentation layer is implemented as a React single-page application built with Vite. It provides role-based dashboards, forms for case submission, and interactive views for chat, appointments, notifications, and analytics. Navigation is managed using client-side routing and protected routes based on user roles.

The backend application layer is implemented using Spring Boot. It exposes RESTful endpoints for authentication, user management, case operations, matching, chat configuration, appointments, notifications, and analytics. Services in this layer encapsulate business logic and coordinate interactions among repositories, messaging infrastructure, and external services such as email.

The data layer is backed by PostgreSQL. Spring Data JPA repositories map domain entities to relational tables and manage persistence. The schema is designed to preserve referential integrity and support efficient querying of common access patterns.

Additional architectural elements include WebSocket endpoints for chat using STOMP, an email subsystem using SMTP for password reset codes and critical messages, and logging configuration for monitoring and debugging.

7. DATABASE DESIGN

The PostgreSQL database schema models users, provider profiles, cases, attachments, matches, chat messages, appointments, and notifications.

Key entities are:

Users: stores base attributes such as identifier, email, password hash, role, contact information, location, and status flags.
LawyerProfiles: extends user information with bar registration number, expertise areas, experience, and availability.
NgoProfiles: extends user information with organisation name, registration details, and focus areas.
Cases: represents citizen-submitted cases, including title, detailed description, category, priority, location, preferred language, and state in the case life cycle.
CaseAttachments: stores references to documents uploaded for each case.
Matches: records candidate and accepted links between cases and providers, including the match score and current status.
Appointments: stores scheduled consultations with fields for mode, date, time, duration, venue or link, and state.
ChatMessages: records chat content with sender, recipient, timestamp, and read indicator.
Notifications: stores system-generated alerts with recipient, type, message, link to context, and read status.

Relationships between these entities include one-to-many links from Users to Cases, Cases to Attachments, Cases to Matches, Matches to ChatMessages, and Matches to Appointments. Such relationships allow efficient traversal of a case’s history and all associated interactions.

8. MATCHING ALGORITHM DESIGN

The matching algorithm computes a score from 0 to 100 that quantifies how well a provider fits a given case. The score is expressed as a weighted sum of four components and is central to the platform’s recommendation behaviour.

Expertise match contributes up to 40 points and measures the alignment between the case type and the provider’s areas of specialisation. Exact domain matches receive the highest scores, while partial overlaps receive intermediate scores and unrelated domains receive zero.

Location match contributes up to 30 points, prioritising providers in the same city or region to facilitate familiarity with local procedures and in-person consultations.

Language match contributes up to 20 points and reflects whether the provider can communicate in the citizen’s preferred language. Full matches receive maximum points, while fallback options receive fewer.

Verification status contributes up to 10 points, favouring providers that have been fully verified by administrators.

When a citizen invokes the matching operation for a case, the system retrieves approved providers, computes component and total scores, filters out those below a threshold, and sorts the remaining ones in descending order of compatibility. Each returned match includes an explanatory summary, increasing transparency and user trust.

9. MODULE-WISE FUNCTIONAL DESCRIPTION

The platform is decomposed into several logical modules, each addressing a specific subset of functionality.

The user management module handles registration, profile creation, and role assignment for all user categories. Lawyers and NGOs are subject to additional verification steps controlled by administrators.

The authentication and authorisation module implements login, token issuance, and role-based access control using JWT and Spring Security. It ensures that only authenticated users can access protected endpoints and that operations are restricted to appropriate roles.

The case management module enables citizens to create, edit, and track their cases. It manages status changes across the case life cycle from submission to resolution and supports attachment of supporting documents.

The matching and selection module executes the scoring algorithm, presents ranked provider lists, and manages the workflow of provider selection by citizens and acceptance or decline decisions by providers.

The appointment scheduling module supports proposal, confirmation, rescheduling, and cancellation of consultations. It records appointment details and reflects them in user dashboards.

The secure chat module uses WebSocket and STOMP to provide real-time messaging between matched citizens and providers. It records conversations as message entities in the database.

The notification module generates and delivers alerts for key events, maintaining a record that users can review within the application.

The administration and analytics module exposes dashboards that summarise user, case, and match metrics to administrators, helping them monitor system usage and performance.

10. TECHNOLOGY STACK AND IMPLEMENTATION DETAILS

The backend of the platform is written in Java, targeting Java 17 compatibility. Spring Boot is used for rapid application setup, dependency injection, and configuration management. Spring Data JPA abstracts database interactions, allowing repository interfaces to express data access operations. Maven orchestrates dependency resolution, compilation, testing, and packaging.

Spring Security and JWT are combined to provide stateless authentication. Passwords are hashed using algorithms such as BCrypt, and a CORS configuration allows authorised requests from the frontend origin. Logging uses a Logback configuration to capture structured information about runtime events.

The frontend leverages React for building component-based views and Vite for build tooling. Client-side routing is managed by a routing library, and Axios is used for performing HTTP requests to the backend, attaching tokens where required. Recharts renders charts in the analytics dashboard, and Leaflet displays geographic information when needed.

PostgreSQL runs as the primary database engine. Connection pooling and driver settings are configured via Spring Boot properties. The schema aligns with the domain model and is capable of evolving through migrations using suitable tools if adopted in future.

11. SECURITY, PRIVACY, AND ETHICAL CONSIDERATIONS

Security is a critical requirement given the sensitivity of legal information. Authentication is handled through email and password, with passwords stored exclusively as secure hashes. Upon successful authentication, the server issues JWTs that encode user identity and role, which are validated on subsequent requests.

Authorisation rules ensure that citizens can only access their own cases and related data, providers can only access cases to which they are linked, and administrative actions are restricted to administrator roles. Endpoint-level rules and method-level checks reinforce these constraints.

Privacy considerations include limiting the exposure of personally identifiable information, encrypting communication channels in production deployment environments, and avoiding logging of sensitive content. Chat messages and case details are stored to maintain continuity and accountability but remain accessible only to authorised parties.

Ethical use guidelines emphasise that only verified legal professionals should provide legal advice through the platform and that administrators must handle data responsibly. Transparency of the matching algorithm’s criteria helps mitigate perceptions of bias and supports informed decision-making by users.

12. FLOW CHART OF OVERALL SYSTEM WORKFLOW

The following textual flow chart describes the primary end-to-end workflow of the Legal Aid Matching Platform and can be transformed into a diagram using standard flowchart symbols in a word processor.

Start
Input: User opens the Legal Aid Matching Platform in a web browser.
Decision: Is the user already registered?
Yes: Process: User enters login credentials and submits.
No: Process: User selects role (Citizen, Lawyer, NGO, Administrator) and completes registration form.
Decision: Is the user an Administrator?
Yes: Process: Administrator dashboard loads for verification and analytics tasks. Output: Admin manages providers and reviews analytics. End.
No: Decision: Is the user a Citizen?
Yes: Process: Citizen dashboard loads.
Input: Citizen selects “Submit New Case”.
Process: Citizen enters case details (category, description, priority, location, language) and uploads documents.
Output: Case record created with status “Submitted”.
Process: Citizen selects “Find Matches”.
Process: System retrieves verified providers and computes match scores (expertise, location, language, verification).
Output: Ranked list of suitable providers.
Input: Citizen selects a preferred provider.
Process: Match record created with status “Pending Approval” and notification sent to provider.
Decision: Is the user a Lawyer or NGO?
Yes: Process: Provider dashboard loads.
Decision: Has the provider been verified by an Administrator?
No: Output: Account pending verification; limited access. End.
Yes: Process: Provider reviews pending case requests.
Decision: Does the provider accept the case?
Yes: Process: Match status updated to “Accepted”.
Process: Secure chat channel created between citizen and provider.
Output: Notifications of acceptance sent to both parties.
Process: Either party selects “Schedule Appointment”.
Input: Appointment details (mode, date, time, duration, venue or link).
Process: Appointment proposal notification sent to other party.
Decision: Does the other party confirm the appointment?
Yes: Process: Appointment status updated to “Confirmed”.
Output: Appointment visible in both dashboards.
No: Process: Appointment declined or rescheduled; new proposal may be created.
Process: Citizen and provider exchange messages via secure chat before and after the appointment.
Decision: Is the case resolved?
Yes: Process: Case status updated to “Resolved”; match and appointments closed.
Output: Analytics updated with resolution data.
No: Process: Additional appointments and communication occur until resolution.
No (provider declines case): Process: Match status updated to “Declined”.
Output: Citizen notified of decline.
Decision: Does the citizen wish to choose another provider from the list?
Yes: Process: Citizen selects another provider; new Match record created (return to provider decision).
No: Output: Case remains without active provider; citizen may act later.
End

13. TESTING STRATEGY AND RESULTS

The testing of the Legal Aid Matching Platform combines automated tests with manual evaluation to ensure correctness, robustness, and usability.

Unit tests are written for backend services and controllers to validate core logic such as authentication, authorisation checks, case status transitions, matching computations, and notification triggers. Integration tests verify the behaviour of modules in combination, including end-to-end flows from API endpoints through repositories.

System-level testing is performed using the full web interface, executing scenarios such as registration, login, case submission, match retrieval, provider acceptance, chat messaging, appointment scheduling, and notification handling. Exploratory testing in modern browsers (e.g., Chrome and Firefox on Windows 11) helps reveal usability issues and edge cases.

Security testing focuses on confirming that unauthenticated requests are rejected for protected endpoints, that users cannot access other users’ cases or messages, and that token expiry and invalid tokens are handled correctly. Performance testing checks that the system responds acceptably under concurrent user interactions, particularly for chat and matching operations.

Overall results indicate that the implemented features behave as intended under tested conditions. The matching algorithm yields recommendations consistent with expectations, chat exhibits low latency, and the system remains responsive under moderate concurrent use.

14. PERFORMANCE EVALUATION AND DISCUSSION

Performance evaluation emphasises responsiveness of key operations, including login, case submission, match computation, and chat interactions. Measurements in the development environment show that these operations execute within acceptable time bounds for interactive use. WebSocket-based chat supports near-instantaneous message delivery.

The database layer performs reliably for the tested data volumes, but indexing strategies remain important for scaling to larger deployments. Queries used for analytics, which aggregate data across cases and matches, require careful design to avoid unnecessary overhead.

From an architectural perspective, using Spring Boot, PostgreSQL, and React supports future performance optimisation. Potential enhancements for large-scale deployment include caching frequently accessed data, horizontal scaling of backend services, and deployment on cloud infrastructure with managed database services.

15. LIMITATIONS AND FUTURE ENHANCEMENTS

Despite its comprehensive functionality, the current version of the Legal Aid Matching Platform has several limitations. It is accessible only through web browsers and does not include native mobile applications. The interface language is restricted to English, limiting usability for non-English-speaking users. Video consultations rely on external tools rather than integrated video conferencing components.

Location-based matching is based primarily on textual fields rather than precise geolocation data, which reduces granularity in distance calculations. The matching algorithm, while multi-factor and transparent, does not yet utilise machine learning or advanced natural language processing for nuanced understanding of case descriptions.

Future enhancements that can address these limitations include:

Development of Android and iOS applications for improved accessibility.
Introduction of multilingual support, especially for widely spoken regional languages.
Integration of secure in-app video conferencing for complete remote consultations.
Use of geospatial data and mapping services to improve location-aware matching.
Incorporation of AI-based modules for automatic case classification and recommendation refinement.
Addition of feedback and rating mechanisms for providers and cases.
Deployment on scalable cloud platforms with automated monitoring and alerting.

16. CONCLUSION

The Legal Aid Matching Platform demonstrates how contemporary web technologies and systematic design can be applied to a socially significant problem: improving access to legal assistance for those unable to afford conventional services. By unifying user management, case management, intelligent matching, secure communication, appointment scheduling, notifications, and analytics into a coherent system, the platform transforms a fragmented process into a structured, transparent workflow.

The multi-factor matching algorithm introduces objectivity and clarity into the provider selection process, while security and privacy measures help safeguard sensitive legal information. Testing and performance evaluation indicate that the system is stable and usable under realistic conditions, although further work is needed for large-scale production deployment.

From an academic perspective, the project illustrates key concepts in software engineering, including requirements analysis, architectural design, database modelling, algorithm design, and full-stack implementation. From a societal perspective, it provides a foundation for technology-enabled legal aid systems that can be extended with mobile interfaces, integrated video, and advanced intelligence. With continued refinement and deployment in suitable environments, such platforms can play a meaningful role in narrowing the justice gap.

4. **Offline Access**: The application requires internet connectivity and does not support offline functionality.

5. **Payment Integration**: The platform focuses on free legal aid services and does not currently support paid consultations.

6. **Document Analysis**: While documents can be uploaded, there is no AI-based analysis or automatic classification of legal documents.

7. **Geographic Scope**: The matching algorithm uses text-based location matching. Advanced geographic features like GPS-based distance calculation are not yet implemented.
- **Real-time WebSocket** integration for chat functionality
- **Comprehensive DTOs** for data transfer
- **Custom exception handling** for user-friendly error messages

The codebase follows a clear package structure:
```
com.example.legalaid_backend/
├── config/          # Configuration classes
├── controller/      # REST API endpoints
├── DTO/             # Data Transfer Objects
├── entity/          # Database entities
├── exception/       # Custom exceptions
├── health/          # Health monitoring
├── logging/         # Audit logging
├── repository/      # JPA repositories
├── security/        # Authentication/Authorization
├── service/         # Business logic
└── util/            # Enums and utilities
```





3.2 Testing Environment

The system was tested in the following environment:

| Component | Specification |
|-----------|--------------|
| **Operating System** | Windows 11 |
| **Processor** | Intel Core i7 / AMD Ryzen 7 |
| **RAM** | 16 GB |
| **Java Version** | Java 17 (Eclipse Temurin) |
| **Node.js Version** | Node.js 18+ |
| **Database** | PostgreSQL 14 |
| **IDE** | VS Code / IntelliJ IDEA |
| **Browser** | Chrome 120+ / Firefox 120+ |

**What We Tested:**

- **Unit Testing**: We tested individual functions to ensure they work correctly
- **Integration Testing**: We tested that different parts of the system work together
- **Manual Testing**: We manually tested all user workflows to ensure a good experience
- **Security Testing**: We verified that unauthorized users cannot access protected resources
- **Performance Testing**: We tested the system with multiple users at once

 3.3 Key Screens

**User Registration and Login:**
The registration page allows users to create accounts by selecting their role (Citizen, Lawyer, or NGO). The form captures essential information including email, password, location, and role-specific details. Lawyers and NGOs must provide additional credentials for verification.

**Citizen Dashboard:**
The dashboard displays active cases with status indicators, recent matches with scores, upcoming appointments, notifications, and quick action buttons for creating new cases.

**Case Submission Form:**
Citizens can enter a case title and description, select the type of legal issue, set priority level, specify location and preferred language, and upload supporting documents.

**Matching Results:**
After requesting matches, citizens see a ranked list of potential providers with scores from 0 to 100. Each result shows the provider's name, specialization, location, and an explanation of why they were matched.

**Appointment Scheduling:**
Users can toggle between call and in-person meetings, select date and time, enter venue or meeting link details, and see the confirmation workflow.

**Secure Chat:**
The chat interface shows message history with timestamps, sender identification, read status indicators, and real-time message delivery.

**Admin Analytics Dashboard:**
Administrators see key statistics (total users, cases, matches, appointments), user distribution charts, case status breakdowns, match success rates, and growth trends over time.

3.4 Observations

During testing and implementation, we made the following observations:

1. **Matching Accuracy**: The multi-factor scoring algorithm effectively prioritizes expertise match (40%) followed by location (30%), resulting in relevant matches for most cases.

2. **Real-time Performance**: The WebSocket-based chat delivers messages within milliseconds, providing a smooth user experience.

3. **User Adoption**: The intuitive interface reduces the learning curve for users of all technical backgrounds.

4. **Scalability**: The system handled concurrent users effectively during load testing.

5. **Security**: JWT-based authentication successfully prevented unauthorized access to protected resources.

6. **Notification Effectiveness**: Users appreciated the comprehensive notification system keeping them informed of all case updates.

3.5 Comparison with Other Systems

| Criteria | Traditional Methods | Basic Legal Portals | **Our Platform** |
|----------|--------------------|--------------------|---------------------|
| **Matching Method** | Manual referrals | Keyword search | Intelligent scoring |
| **Match Quality** | Inconsistent | Basic filtering | Score-based ranking (0-100) |
| **Real-time Communication** | Phone/Email | Basic messaging | Instant WebSocket chat |
| **Appointment Scheduling** | Manual coordination | Limited support | Integrated with confirmation |
| **Provider Verification** | Informal | Self-reported | Admin verification process |
| **Analytics** | None | Basic stats | Comprehensive dashboard |
| **Response Time** | Days/Weeks | Hours | Minutes |

Our platform significantly outperforms existing methods by automating the matching process, providing real-time communication tools, and offering comprehensive analytics for platform improvement.

3.6 Current Limitations

The current implementation has the following limitations:

1. **Web Only**: The platform currently operates as a web application only. Mobile apps for iOS and Android are not yet available.

2. **Language Support**: The interface is currently in English only. Support for other languages is planned for future releases.

3. **Video Calling**: The system supports scheduling video call appointments but does not have built-in video calling. Users must use external platforms.

4. **Offline Access**: The application requires internet connectivity and does not support offline functionality.

5. **Payment Integration**: The platform focuses on free legal aid services and does not currently support paid consultations.

6. **Document Analysis**: While documents can be uploaded, there is no AI-based analysis or automatic classification of legal documents.

7. **Geographic Scope**: The matching algorithm uses text-based location matching. Advanced geographic features like GPS-based distance calculation are not yet implemented.

---











CHAPTER 4: CONCLUSION AND FUTURE SCOPE

4.1 Conclusion

The Legal Aid Matching Platform successfully addresses the critical challenge of connecting citizens who need legal assistance with verified pro bono lawyers and NGOs. The platform uses an intelligent matching algorithm that scores potential matches based on expertise (40%), location (30%), language (20%), and verification status (10%), resulting in high-quality match recommendations.

**Key Achievements:**

1. **Complete Platform**: We built a production-ready platform with a Spring Boot backend and React frontend.

2. **Intelligent Matching**: Our scoring algorithm finds relevant matches in seconds rather than days or weeks.

3. **Secure Communication**: Users can communicate safely through JWT authentication and encrypted real-time messaging.

4. **Flexible Scheduling**: Both phone calls and in-person meetings can be scheduled with mutual confirmation.

5. **Comprehensive Notifications**: Users stay informed about all case updates through in-app and email notifications.

6. **Admin Analytics**: Administrators can monitor platform health and make data-driven decisions.

The platform demonstrates that modern web technologies can effectively automate and improve access to legal aid services. By reducing the time and effort required to find appropriate legal assistance, the system helps improve access to justice for underserved populations.


 4.2 Future Scope

The platform has significant potential for future enhancements:

1. **Mobile Applications**: Develop native iOS and Android applications for improved accessibility.

2. **Video Calling**: Add in-app video consultations so users do not need external platforms.

3. **AI Features**: Add automatic case classification, sentiment analysis, and chatbots for initial screening.

4. **Multi-Language Support**: Make the interface available in multiple languages.

5. **Advanced Location Features**: Use GPS for better distance-based matching.

6. **Document Intelligence**: Use AI to analyze and classify uploaded legal documents.

7. **Rating and Reviews**: Allow citizens to rate providers after case resolution.

8. **Payment Integration**: Support paid consultations for cases outside the free legal aid scope.

9. **Calendar Integration**: Sync appointments with Google Calendar and Outlook.

10. **Cloud Deployment**: Deploy on cloud platforms like AWS or Azure for better scalability.







REFERENCES

1. Spring Boot Documentation - https://spring.io/projects/spring-boot

2. React Documentation - https://react.dev

3. PostgreSQL Documentation - https://www.postgresql.org/docs/

4. JWT (JSON Web Tokens) - https://jwt.io

5. WebSocket Protocol - RFC 6455

6. STOMP Protocol - https://stomp.github.io/

7. Spring Security Reference - https://docs.spring.io/spring-security/reference/

8. Vite Documentation - https://vitejs.dev

9. React Router Documentation - https://reactrouter.com

10. Recharts Library - https://recharts.org

11. Leaflet Maps Library - https://leafletjs.com

12. Axios HTTP Client - https://axios-http.com

*Report Prepared: January 2026*

*Project Repository: https://github.com/springboardmentor7777/legal-aid-matching-platform*

*Branch: team-three*
