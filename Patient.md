# Use Case Diagram
![image](https://www.plantuml.com/plantuml/png/RT31IiGm40RWUvvYs9CU8hXjBoAoe7jKoie-m93CTWVRf2HJSH7VtMcjvk8XC4o-FpDabmMJJ4DlUZe9I8J4tLd0So8d78D19p51Yy8K1313QqPqRzWHR9uv2oNOFstWqqoP76Q2grVkWft6wnaV7s_BnJ5uIbs4TzQHs8CarcTMjotkG2uE0mMlChF0_h2QwZyJvKm9SDbsTNLnBr7uT04SnyX1D22G2FrbbOtvCYrO-x1i-bjjZHwucSiAxe0-H0VbqgnBKpFtrixmhweLLZ-mKSZ1zPEd8XkpqwJ--JS0)

<br><br>

# Use Case Descriptions
| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.1.Sign_Up <br> **history** created 18/09/2024 Jett Lam |
| Description               | Patients must sign-up with the system before accessing its features |
| Actors                    | Patient |
| Assumptions               | Patient has not used the service before |
| Steps                     | 1. Patient accesses the service and is met with a login screen <br> 2. Patient chooses the "Sign-up" option <br> 3. Patient creates account: <br> &nbsp;&nbsp;&nbsp;&nbsp;3.1. Patient chooses a unqiue username <br> &nbsp;&nbsp;&nbsp;&nbsp;3.2. Patient enters their full name <br> &nbsp;&nbsp;&nbsp;&nbsp;3.3. Patient chooses a password |
| Variations     (optional) | N/A |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |

<br><br>

| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.2.Undergo_Virtual_Triage <br> **history** created 18/09/2024 Jett Lam, modified 25/09/2024 |
| Description               | Patient undergoes a virtual assessment of their condition |
| Actors                    | Patient |
| Assumptions               | Patient is already signed into the application |
| Steps                     | 1. Patient selects the "Virtual Triage" feature <br> 2. The application asks the patient for information in order to diagnose their condition: <br> &nbsp;&nbsp;&nbsp;&nbsp;2.1. A description of what they are feeling <br> &nbsp;&nbsp;&nbsp;&nbsp;2.2. A series of yes/no questions reagrding symptoms <br> 3. Application recommends next action based on assessment |
| Variations     (optional) | N/A |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |

<br><br>

| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.3.Visit_ED <br> **history** created 18/09/2024 Jett Lam, modified 25/09/2024 |
| Description               | Mister Ed recommends patient visit the ED to undergo treatment |
| Actors                    | Patient |
| Assumptions               | Patient has already undergone virtual triage and received recommendation to visit ED |
| Steps                     | 1. Mister Ed informs patient about location of nearest ED and expected wait time <br> 2. Patient leaves immediately for the provided ED |
| Variations     (optional) | **#2** Patient may also choose to book their appointment virtually and receive a notification when they can visit |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |

<br><br>

| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.4.Other_Action <br> **history** created 18/09/2024 Jett Lam, modified 25/09/2024 |
| Description               |  |
| Actors                    |  |
| Assumptions               |  |
| Steps                     |  |
| Variations     (optional) | N/A |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |

<br><br>

| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.5.Notify_Appointment <br> **history** created 18/09/2024 Jett Lam |
| Description               |  |
| Actors                    |  |
| Assumptions               |  |
| Steps                     |  |
| Variations     (optional) | N/A |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |