# Documentation Roadmap and Overview
## Purpose and Scope of the SAD
> This section explains the SAD's overall purpose and scope, the criteria for deciding which design decisions are architectural (and therefore documented in the SAD), and which design decisions are non-architectural (and therefore documented elsewhere).

This wiki describes the architectural structure of the Mister Ed web application. This application provides a means for patients to recieve a preliminary, virtual assessment of their condition, and recieve recommendations for further actions. It also allows them to book an appointment at the ER, rather than waiting on-site for an open spot. The application has a frontend constructed in VUE JS, a backend written in Python, and was managed via source control through GitHub.

This Software Architecture Document (SAD) was constructed based on [this](https://wiki.sei.cmu.edu/confluence/display/SAD/Software+Architecture+Documentation+Template) template. See [here](https://wiki.sei.cmu.edu/confluence/display/SAD/Sad+template+xml) for an in-depth breakdown of the template.


<br>

## How the SAD is Organized
> This section provides a narrative description of the seven major sections of the SAD and the overall contents of each. Readers seeking specific information can use this section to help them locate it more quickly.

The SAD is organized into the following sections:
- [Documentation Roadmap and Overview](#Documentation-Roadmap-and-Overview): Provides a guide to the document's structure, summarizing its content and purpose.
- [Architecture Background](#Architecture-Background): Explains the system's context, constraints, and key drivers influencing architectural decisions (e.g., business goals, technical requirements).
- [Views](#Views): Represents the system's architecture from different perspectives (module, component, and allocation views) to address stakeholder concerns.
- [Mapping Between Views](#Mapping-Between-Views): Illustrates how elements in different architectural views relate to one another to ensure consistency and coherence.
- [Referenced Materials](#Referenced-Materials): Lists external documents, standards, or resources cited in the architecture document for further context or validation.
- [Glossary and Acronyms](#Glossary-and-Acronyms): Defines key terms and acronyms used in the document to ensure clarity and consistent understanding.

<br><br>

# Architecture Background
## Problem Background
> The sub-parts of this section explain the constraints that provided the significant influence over the architecture.

There are several restrictions that influenced the design of the Mister Ed architecture:
* Patients and medical staff must have different privileges.
* Medical staff must be able to access data that patients have explicitly provided while seeking medical attention, while maintaining security of user data.
* For patients to receive quick and targeted responses, interactions between patients and medical staff must be one-to-many, and interactions from medical staff to patients must be one-to-one or many-to-one.

<br>

### System Overview
> This section describes the general function and purpose for the system or subsystem whose architecture is described in this SAD.

The Mister Ed application is a web-based system providing health assessments and hospital bookings to users. The system can thus be broken into two parts:
1. **Virtual Triage:** users will enter their symptoms and recieve a preliminary diagnosis.
2. **Appointment booking:** users can book an appointment at a local ER.

<br>

### Context
> This section describes the goals and major contextual factors for the software architecture. The section includes a description of the role software architecture plays in the life cycle, the relationship to system engineering results and artifacts, and any other relevant factors.

The primary goal of this software architecture is to create a light, modular system that is easy to maintain. Since Mister Ed is an emergency service, ensuring a high level of availability is important, and part of providing a high up-time is limiting clutter in the front and back end.

<br>

### Driving Requirements
> This section lists the functional requirements quality attributes and design constraints. It may point to a separate requirements document.

**Symptoms and severity**
- Users should be prompted for the serverity of their situation before describing their symptoms
- A relatively large field should be provided for symptom descriptions

**Diagnosis**
- Diagnoses provided by Mister Ed should include (but not be limited by) the symptoms provided by the user
- Diagnoses should be relatively fast to produce
- If a diagnosis cannot be made, Mister Ed should prompt the user for additional info

**Appointments**
- Users should be able to view the details of their appointments at any time
- Hospital staff should be able to book, cancel, and reschedule appointments
- Appointments should be listed based on priority (higher severity = higher priority)

<br>

## Solution Background
> The sub-parts of this section provide a description of why the architecture is the way that it is, and a convincing argument that the architecture is the right one to satisfy the behavioral and quality attribute goals levied upon it.

<br>

### Architectural Approaches
> This section provides a rationale for the major design decisions embodied by the software architecture. It describes any design approaches applied to the software architecture, including the use of architectural styles or design patterns, when the scope of those approaches transcends any single architectural view. The section also provides a rationale for the selection of those approaches. It also describes any significant alternatives that were seriously considered and why they were ultimately rejected. The section describes any relevant COTS issues, including any associated trade studies.

The design necessitated providing different user types with different roles, with the medical roles being able to access information from the patient roles while not compromising personal information. This strongly favoured a design built around a central backend database, which allows each user type access to information they are authorized, and a frontend responsible for displaying said information. Given high uptime can be critical in medical applications, the design should also seek to be as reliable as possible. This led to the decision of having a backup database in case of data corruption. Medical decisions also need quick responses, but should always be made under the decision of human experts, in order to maximize patient health outcomes. This led to the design of the virtual triage system, which aims to provide an initial priority assessment based on user reports, lightening the burden on medical workers and shifting focus to more urgent cases while not interfering with or overriding the decisions of medical professionals.

<br>

### Analysis Results
> This section describes the results of any quantitative or qualitative analyses that have been performed that provide evidence that the software architecture is fit for purpose. If an Architecture Tradeoff Analysis Method evaluation has been performed, it is included in the analysis sections of its final report. This section refers to the results of any other relevant trade studies, quantitative modeling, or other analysis results.

While functional testing has not been performed, the UI design was well-received during architecture design review. Reviewers were satisfied with the practicality and visual appeal of the frontend application.

<br>

### Mapping Requirements to Architecture
> This section describes the requirements (original or derived) addressed by the software architecture, with a short statement about where in the architecture each requirement is addressed.

**Symptoms and severity**
- Users should be prompted for the serverity of their situation before describing their symptoms
        - Addressed in the design of the frontend software interface
- A relatively large field should be provided for symptom descriptions
        - Addressed in the design of the frontend software interface

**Diagnosis**
- Diagnoses provided by Mister Ed should include (but not be limited by) the symptoms provided by the user
        - Addressed via virtual triage system, allowing initial tentative diagnosis from Mister Ed, and then follow-up from medical staff
- Diagnoses should be relatively fast to produce
        - Addressed via virtual triage system allowing speedy initial diagnosis, followed by review from medical professionals
- If a diagnosis cannot be made, Mister Ed should prompt the user for additional info
        - Addressed in the design of the frontend software interface

**Appointments**
- Users should be able to view the details of their appointments at any time
        - Addressed in the design of the frontend software interface
- Hospital staff should be able to book, cancel, and reschedule appointments
        - Addressed in frontend interface design, and in maintaining separate user privilege levels for staff and patients
- Appointments should be listed based on priority (higher severity = higher priority)
        - Addressed in frontend interface design and virtual triage prioritization system

<br><br>

# Views
> How a view is documented:
> 1. Primary Presentation
> - Is usually graphical
> - Should include a key that explains the notation
> - Shows elements and relations among them
> - Shows the information you want to convey about the view first
> - Should identify elements that are external to scope of the view
> - If external entities are not clearly marked in the diagram, consider adding a context diagram
> 2. Element Catalog
> - Explains elements depicted in primary presentation and their properties
> - Is usually a table with element name and textual description
> - May contain interface documentation
> - May contain behavior documentation
> 3. Variability Guide
> - Points where system can be parameterized or reconfigured. Examples:
> - Number of instances in a pool
> - Support for plug-ins or add-ons
> - Support for different versions of OS, database server or runtime environment
> - Maybe the view is a reference architecture
> - Provide guidelines to instantiate it
> 4. Other Information (optional)
> - Description and rationale for important design decisions (including relevant rejected alternatives)
> - Results of analysis, prototypes and experiments
> - Context diagram
> 5. Parent View (optional)
> - If the current view is the refinement of another view, indicate which one

<br>

## Module View
### Primary Presentation
[Module](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Untitled%20Diagram.drawio#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%229f46799a-70d6-7492-0946-bef42562c5a5%22%3E7Vpdc%2BI2FP01PKZj%2BRMel5BsukNnmZBuu33pKLYw2siWRxYB9tdXsiUbIwiUEOyZJQ%2FEuvqwdc7V1bmWe85tsvrMYDb%2Fg0aI9GwrWvWcUc%2B2B54rfqVhXRp8Z1AaYoaj0gRqwxT%2FRMpoKesCRyhvNOSUEo6zpjGkaYpC3rBBxuiy2WxGSfOuGYyRYZiGkJjWv3DE58oKLKuueEA4nqtb9z1V8QzDl5jRRarul9IUlTUJ1MOopvkcRnS5YXLues4to5SXV8nqFhGJqkas7He%2Fp7Z6ZIZSfkyHoD%2FwAfAGM8tHgz7q34CgHOIVkoXC4VOWUZzyRA5pW1PEXnEoeCmfn681XPkSJwSKmTrDOU%2BIMAJxOaMpn6pGsgwJjlNxHYrREBOGV8Q4FqB%2FUhWcZsIazjGJxnBNF3IaOReI6tJwThn%2BKYaF%2Bh6imnHlP7bfaDGVPYXZElaGctFmorEBlWkMc67ahJQQmOX4uXrgBLIYp0PKOU1UIz3Te0zILSWUFQA4s%2BJPjiqpR5FurSkux09wqK4JfEZkWPmKHqnwFjkpRl8qxyug3LidaiTRvYcJJnKJfUMsginUoJd4ANt0CeUlEnm02jApF%2FmMaII4W4smqtZV3qoWct8pi8t6VTi6yXxjQTi%2BciaoVmJcjVy7pLhQXnmshw4MDzV8keBtPzwKTu2cBM34DtdMcBSRgpsMhjiNn6Srjm5AbRkXHUdObXlUcDiFX3DIYelalQNMaI45pnJ8VrYdFsutgMwb9rxRYWH8lqZiEhAXLCLhsksk3XZo8rt%2FUR9mXFEsltFRFPffT%2FDXmy8P9%2Bk%2FTz764tsBof%2F%2BPmQ3nsHxkNIXgadBdXOxLeeYo6mAXtYuxbbU9II9MBwF316sHPc4rHzrg8DyDbC%2BvsoojZYdRGvQNlrmBvfEsJQCtvWI8gXh5tbWPmrAaxu2vgHbA845VSN3Cy0btI2WuUf9mUWQoy6CFbQNltbNG7CgSEhxVRR735zGNIXkrrZuiay6zZgWu7KE6wfifK10EFxwugtMeaO9UCpTThcsRG9MADi7EWaIQI5fmzfYBZ%2FqOpEbfy27gqCpu5zBFgNC98aIq15bJFSPcTovwDG9OBeiXU4sxlKMFMJFPI%2FIdMRvGApOdoTPa2bQ5czgQDg5kBn4W6mBdVwssZ2PCiY69F%2FTg8304ADJ%2FyuqdSRFAGaOMKZiQYrBxH8ZED5%2Brz0Ft9bTBWDmC49FPJehvZOQtZ4z7HgrNmFUhAhUSAixQi%2BSmZ6CXfuZg21G5Crjyq9vE385zdBvSgbPbl0z2OZWctUMJwWjcq13VjPY5tb3rXhNJjKaS736OQW31jWDveNYKPqxEN5i%2BzCRMKTPeVZB0DkAW1cQtvn%2B7BHlqDWRegCv9lWDY758GMlQB3OpG7Dc72cSlo%2FH7%2B3dzN96SRM45nYGBpdETtO0iRxNoMyMriLrVxFZPmi6pWu1rrJcYPjlVWWdFLxdazf3HVFZrm0QfZdkhK7RjkTvQvvdAchaF1iuud1tfHfTVdhal1Wu%2BW5hAjnuMGTtKysPGNBc4LgNrTD%2FW3b%2FzVOl7xs1o5UauSisdSEV81WdgoE2fC8MFgi0oe5clBq9J4hhAZvULYWxnPpZTv00aeUp3EEp%2B47jwffRbe6yl6C7oq5Jm%2B0dYO2MBOmk9SBBbrsEua0SBJoEHeJHr2OwsYrrNb17HZ%2BR02MpLTXQ2Y%2FkqyP4SmptfeJYTuDDjuQ9r83Y3eQ8eJv0fREguGAE8I70lvIs8fwBQBTrb7lLH6g%2FlXfu%2FgM%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)
### Element Catalog
#### Patient
The main users of the Mister Ed system; the targets of the virtual triage.
<br>
#### HospitalStaff
Encompasses all hospital workers with access to the system for the purposes of managing appointments.
<br>
#### SystemAdmin
Maintainers of the Mister Ed system with root access to databases, servers, and source code.
<br>
#### LoginPage
It is neccessary for *all* users to sign in with valid credentials before accessing the web interface of Mister Ed.
<br>
#### UserDB
JSON file acting as a database with user info (name, username, password, email, phone number, etc.).
<br>
#### HomePage
Main page of the Mister Ed web interface. Includes ability to navigate between components (virtual triage, appointment booking, settings, user profile, etc.).
<br>
#### Web Interface
Web-side interface of Mister Ed to be displayed to users. Allows for navigation of pages and user input.
<br>
#### VirtualTriage
Assessment page for users to enter symptoms and severity, and recieve a diagnosis from Mister Ed based on matching symptoms in the IllnessDB. Will tell user if a hospital visit is recommended or not.
<br>
#### IllnessDB
JSON file acting as a database to store various illnesses and their associated systems. Used by the VirtualTriage to assess a patient's condition.
<br>
#### Appointment
Sets an appointment at the ER for patient's that are recommended a hospital visit by the VirtualTriage. Appointments must be confirmed by hospital staff at the relevant ER before the booking is confirmed for the patient.

<br>

### Variability Guide
#### Cancel appointment
Both patients and hospital staff have the ability to cancel the booking of an appointment.
<br>
#### Not enough info for assessment
If sufficient info is not provided for an assessment, Mister Ed will alert the user and prompt them for additional symptoms.

<br>

## C&C View
### Primary Presentation
![Comp](https://github.com/user-attachments/assets/c96610ee-ba29-47d0-a4fb-1756461f537b)
<br>
### Element Catalog
#### Patient
The main users of the Mister Ed system; the targets of the virtual triage.
<br>
#### HospitalStaff
Encompasses all hospital workers with access to the system for the purposes of managing appointments.
<br>
#### SystemAdmin
Maintainers of the Mister Ed system with root access to databases, servers, and source code.
<br>
#### LoginPage
It is neccessary for *all* users to sign in with valid credentials before accessing the web interface of Mister Ed.
<br>
#### UserDB
JSON file acting as a database with user info (name, username, password, email, phone number, etc.).
<br>
#### HomePage
Main page of the Mister Ed web interface. Includes ability to navigate between components (virtual triage, appointment booking, settings, user profile, etc.).
<br>
#### Web Interface
Web-side interface of Mister Ed to be displayed to users. Allows for navigation of pages and user input.
<br>
#### VirtualTriage
Assessment page for users to enter symptoms and severity, and recieve a diagnosis from Mister Ed based on matching symptoms in the IllnessDB. Will tell user if a hospital visit is recommended or not.
<br>
#### IllnessDB
JSON file acting as a database to store various illnesses and their associated systems. Used by the VirtualTriage to assess a patient's condition.
<br>
#### Appointment
Sets an appointment at the ER for patient's that are recommended a hospital visit by the VirtualTriage. Appointments must be confirmed by hospital staff at the relevant ER before the booking is confirmed for the patient.

<br>

### Variability Guide
#### Cancel appointment
Both patients and hospital staff have the ability to cancel the booking of an appointment.
<br>
#### Not enough info for assessment
If sufficient info is not provided for an assessment, Mister Ed will alert the user and prompt them for additional symptoms.

<br>

## Allocation View
![allocation drawio](https://github.com/user-attachments/assets/5d275cb3-e457-4be9-84d4-f845b27a4554)
<br>
### Element Catalog
#### Backend Server
Machine running backend code, responsible for managing the internal database.
<br>
#### Backend Code
Software running on the backend server, which receives requests from frontend software, performs queries, and responds with the appropriate data.
<br>
#### JSON Database
JSON files containing user data and illness data. Queried by backend code.
<br>
#### Frontend Device
Any machine used to access Mister Ed.
<br>
#### Browser Accessing Mister Ed
Browser running on the frontend device, which will access Mister Ed via the web interface.
<br>
#### Web Interface
User-facing portion of Mister Ed. Allows users to enter data, then sends requests to backend software, providing appropriate feedback to users.

<br>

### Variability Guide
#### Database Failure
If the primary database is inaccessible or corrupted, a copy of the database will be used instead. This should ensure that uptime is high.
<br>
#### Backend Outage
If the backend server is not running, then the frontend will recognize this after a timeout, and provide an appropriate error message to users.

<br><br>

# Mapping Between Views
> Each of the views specified in Views provides a different perspective and design handle on a system, and each is valid and useful in its own right. Although the views give different system perspectives, they are not independent. Elements of one view will be related to elements of other views, and we need to reason about these relations. For example, a module in a decomposition view may be manifested as one, part of one, or several components in one of the component-and-connector views, reflecting its runtime alter-ego. In general, mappings between views are many to many. This section describes the relations that exist among the view. As required by ANSI/IEEE 1471-2000, it also describes any known inconsistencies among the views.

<br><br>

# Referenced Materials
> This section provides citations for each reference document.

| **Short Name** | **Reference** |
|----------------|---------------|
| Name 1 | Reference 1 |
| Name 2 | Reference 2 |

<br><br>

# Glossary and Acronyms
> List of definitions of special terms and acronyms used in the SAD. If terms are used in the SAD that are also used in t a parent SAD and the definition is different, this section explains why.

| **Term** | **Definition** |
|----------|----------------|
| Term 1 | Definition 1 |
| Term 2 | Definition 2 |