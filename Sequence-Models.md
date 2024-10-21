## Virtual Triage Sequence Diagram

![SequenceDiagram1](https://github.com/user-attachments/assets/70522b9d-b48b-4ba3-b5ff-33ede0617da3)

### Description
Sequence of actions:
1. **login(username, password)**
   - From `Patient` to `Mister Ed`
2. `verifyCredentials(username, password)`
   - From **Mister Ed** to **UserDatabase**