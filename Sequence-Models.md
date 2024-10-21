## Virtual Triage Sequence Diagram

![SequenceDiagram1](https://github.com/user-attachments/assets/70522b9d-b48b-4ba3-b5ff-33ede0617da3)

### Description
Sequence of actions:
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
   - From `Mister Ed` to `Patient`<br>
------------------------------------------------
Optional: [patient chooses to book appointment]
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