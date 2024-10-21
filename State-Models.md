## Nurse State Machine Diagram 

![Entity Relationship Diagram - Page 3 (1)](https://github.com/user-attachments/assets/39818583-2111-4692-a695-3d8a7da91145)

The Nurse State Machine Diagram visually represents the various states a nurse can be in while interacting with the system, and the transitions between these states based on specific events or actions. This diagram illustrates how a nurse progresses from logging in to performing tasks such as reviewing triage results, scheduling follow-up appointments, updating patient information, and monitoring resources.

### Diagram Explanation:

**States and Transitions:**

1. **Login Screen:**
   - This is the initial state where the nurse must enter login credentials to access the system.
   - **Transition:**
     - If correct information is entered, the nurse moves to the Homepage.
     - If incorrect information is entered, the system remains in the Login Screen until valid credentials are provided.

2. **Homepage:**
   - Once logged in, the nurse is directed to the homepage where they can perform various tasks.
   - **Transitions:**
     - The nurse can navigate to different functionalities from the homepage, such as scheduling follow-up appointments, updating patient information, reviewing triage results, and monitoring resources.

3. **Scheduling Follow-Up Appointments:**
   - The nurse can schedule follow-up appointments for a patient after reviewing their triage results or ED visit details.
   - **Transition:**
     - Once appointments are scheduled, the nurse returns to the Homepage.

4. **Updating Patient Information:**
   - The nurse can update a patient’s medical or personal details.
   - **Transition:**
     - After completing the update, the system returns the nurse to the Homepage.

5. **Reviewing Triage Results:**
   - The nurse can review the virtual triage results of a patient, which may lead to follow-up actions such as updating patient information or scheduling an appointment.
   - **Transition:**
     - After reviewing the results, the nurse may proceed to schedule an appointment or return to the Homepage.

6. **Monitoring Resources:**
   - The nurse can monitor the availability of emergency department (ED) resources such as beds and equipment using the resource availability dashboard.
   - **Transition:**
     - After checking resource availability, the nurse returns to the Homepage.

7. **Notifying Patients:**
   - The nurse can send notifications to patients regarding ED availability or updates on their appointments or triage results.
   - **Transition:**
     - Once notifications are sent, the system directs the nurse back to the Homepage.

<br><br>
## Virtual Triage State Machine Diagram
![StateMachine1](https://github.com/user-attachments/assets/3b0aa4f7-d08f-4f28-8ae3-cce24b68bc73)

### Diagram Explanation

**States and Transitions**

1. **Undergo assessment:**
   - This is the initial state where a patient chooses to undergo a virtual health assessment.
   - **Transitions:**
     - Patient enters symptoms into Mister Ed.

2. **Recieve diagnosis:**
   - Mister Ed cross-references the provided symptoms with a list of known ailments.
   - **Transitions:**
     - Not enough information to provide diagnosis. Ask patient for more info.
     - Diagnosis provided but no ER visit necessary. END.
     - Diagnosis provided and ER visit recommended but patient chooses not to book appointment. END.
     - Diagnosis provided and ER visit recommended, patient wants to book appointment.

3. **Book appointment:**
   - Patient chooses a nearby hospital and is automatically given the next available appointment time.
   - **Transitions:**
     - Patient cancels process and is returned to initial assessment screen.
     - No appointments available at nearby hospitals. END.
     - Appointment booked. Pending confirmation from hospital staff.

4. **Notify appointment confirmed:**
   - Alert patient that appointment has been confirmed by hospital staff.
   - **Transitions:**
     - Wait for appointment time before sending a notification.
     - Patient confirms that they are headed to ER. END.

<br><br>
## Login State Machine Diagram

![](https://private-user-images.githubusercontent.com/157174496/376001534-b55f26dd-b9f5-48bb-b18f-e9009e181b20.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjk0ODAyNDUsIm5iZiI6MTcyOTQ3OTk0NSwicGF0aCI6Ii8xNTcxNzQ0OTYvMzc2MDAxNTM0LWI1NWYyNmRkLWI5ZjUtNDhiYi1iMThmLWU5MDA5ZTE4MWIyMC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDIxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAyMVQwMzA1NDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mNWNkNGQyZGFhMzkzYWZjMzIyNmVlNGNmZTdkMmQ0OWNkMGY2N2RmODViYWQ0OTZkOTM3YjZkZTIyMDI0MGFjJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.gyBLboF6zwjYSLkDe8NDgt_F30Vky31ipb_q3QDCQlc)

### Diagram Explanation:

This diagram shows the process of logging in to Mister Ed. The process begins at the homepage, and when the user clicks "login" the system enters the login page state is entered. If incorrect login info is entered, the state stays the same. If the user chooses to sign up an account, the system switches to a sign-up screen after which the user is logged in with the new account, and if the user correctly enters login info the site grants access for the user.

<br><br>
## Add Facility State Machine Diagram

![](https://private-user-images.githubusercontent.com/157174496/376002013-a2ba8221-75ad-4e6a-81e4-da8f04b4fb8c.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjk0ODAyNDUsIm5iZiI6MTcyOTQ3OTk0NSwicGF0aCI6Ii8xNTcxNzQ0OTYvMzc2MDAyMDEzLWEyYmE4MjIxLTc1YWQtNGU2YS04MWU0LWRhOGYwNGI0ZmI4Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDIxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAyMVQwMzA1NDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03Y2Y4OTc5NmJlZDIwZjgxZDdhNzEwNzkyZDQ0NTNmZDA0NTI3MjZlNjFkMjg3NzA1MjQzZTQ0ODJkODY5YWUxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.kyE1zKu3wjkc8AG3bGCPyeeHun-9AGp_ynyrIOrTWvg)

### Diagram Explanation:

This diagram shows the process of adding a new facility to the Mister Ed database. This is a linear process in which the system can move through the steps of adding a new facility (shown left-to-right), or cancel actions to return to a previous state (shown right-to-left).