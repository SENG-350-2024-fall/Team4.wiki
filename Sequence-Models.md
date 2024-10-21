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

## Adding Facility Sequence Diagram

![](https://private-user-images.githubusercontent.com/157174496/376010826-334c39bd-8c37-4d7d-83d0-afc750a8ad01.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Mjk0Nzk5NzcsIm5iZiI6MTcyOTQ3OTY3NywicGF0aCI6Ii8xNTcxNzQ0OTYvMzc2MDEwODI2LTMzNGMzOWJkLThjMzctNGQ3ZC04M2QwLWFmYzc1MGE4YWQwMS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQxMDIxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MTAyMVQwMzAxMTdaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zYmJiNDdhZTJhNzBlM2FhNzI3MDcxZTg3OTYzNjViZjhiZmY2MjVhYTUwYWRiNTJjNGY2ZWZhMDVhZGMwOTAyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.cHR9As9Vfnk2C5Es6vo-Y3ioBY3C3sr1n4FLlGXFykY)

### Description
This diagram shows the sequence of actions taken by a system administrator to add a facility to the Mister Ed database, as well as the actions performed by frontend and backend software.