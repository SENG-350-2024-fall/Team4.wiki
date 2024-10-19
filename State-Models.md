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