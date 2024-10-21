## Virtual Triage Sequence Diagram

![SequenceDiagram1](https://github.com/user-attachments/assets/70522b9d-b48b-4ba3-b5ff-33ede0617da3)

### Description
#### Sequence of actions:
1. **login(username, password)**
   - From `Patient` to `Mister Ed`
2. **verifyCredentials(username, password)**
   - From `Mister Ed` to `UserDatabase`
3. **credentialsAccepted**
   - From `UserDatabase` to `Mister Ed`
4. **displayHomepage**
   - From `Mister Ed` to `Patient`
5. **beginVirtualTriage**
   - From `Patient` to `Mister Ed`
6. **recommendVisitER**
   - From `Mister Ed` to `Patient

#### Optional:
[patient chooses to book appointment]<br>
7. **bookAppointment**
   - From `Patient` to `Mister Ed`
8. **confirmBooking**
   - From `Mister Ed` to `Hospital`
9. **bookingConfirmed**
   - From `Hospital` to `Mister Ed`
10. **notifyBookingConfirmed**
   - From `Mister Ed` to `Patient`
11. **notifyAppointmentReady**
   - From `Mister Ed` to `Patient`


## View Patient History Sequence Diagram

![Patient_History drawio](https://github.com/user-attachments/assets/8fe0f50d-8b85-4326-8efc-907b75363a34)

### Description
#### Sequence of actions:
1. **viewPatientHistory**
   - From `Doctor` to `HomePage`
2. **viewPatientHistory(Patient)**
   - From `HomePage` to `PatientProfile`
3. **getPatientHistory(Patient)**
   - From `PatientProfile` to `UserDatabase`
4. **patientHistoryReturned**
   - From `UserDatabase` to `Doctor`

## Adjust Triage Priority Sequence Diagram

![Triage drawio](https://github.com/user-attachments/assets/3a22cfc0-ddad-4154-b7f5-1e4e4de8c1ed)

### Description
#### Sequence of actions:
1. **adjustTriagePriority**
   - From `Doctor` to `HomePage`
2. **adjustTriagePriority(Patient, Priority)**
   - From `HomePage` to `TriageSection`
3. **updateTriagePriority(Patient, Priority)**
   - From `TriageSection` to `UserDatabase`
4. **priorityAdjusted**
   - From `UserDatabase` to `Doctor`

