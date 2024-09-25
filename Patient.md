# Use Case Diagram
![image](https://www.plantuml.com/plantuml/png/RT71IiD040RW-px5q9CULh1DSX2HelQeX4eVODXCqw79RjYT58luxcut2x7Gsy__Vu49kmw2NiQ-Kntj1SI1v_OWqB0d8-oiGYFEGut2P0KmGAq6D4Ti2HOV78GyRDuNyAF6G0O3mTqNjrQFm_q5xzuUvs5d6_AjWnDx6R43yOmjPRUStPQCwtko3JWva0TCbsItkkLE75XWiysccCshSqV0ON1i9LB9efp5fnFUd_yRy8JDESjA_QeQz4lwbHXIMiRqhBLEzwIOSf60daoPXscgLFmA7Yx32fw0lYNU7UQok2gBgIolod8ggrYoDTtOK53hkCNN-mC0)

<br><br>

# Use Case Descriptions
| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.1.Sign_Up <br> **history** created 18/09/2024 Jett Lam |
| Description               | Patients must sign-up with Mister Ed before accessing its features |
| Actors                    | Patient |
| Assumptions               | Patient has not used Mister Ed before |
| Steps                     | 1. Patient accesses Mister Ed and is met with a login screen <br> 2. Patient chooses the "Sign-up" option <br> 3. Patient creates account: <br> &nbsp;&nbsp;&nbsp;&nbsp;3.1. Patient chooses a unqiue username <br> &nbsp;&nbsp;&nbsp;&nbsp;3.2. Patient enters their full name <br> &nbsp;&nbsp;&nbsp;&nbsp;3.3. Patient chooses a password |
| Variations     (optional) | N/A |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |

<br>

| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.2.Undergo_Virtual_Triage <br> **history** created 18/09/2024 Jett Lam, modified 25/09/2024 |
| Description               | Patient undergoes a virtual assessment of their condition |
| Actors                    | Patient |
| Assumptions               | Patient is already signed into Mister Ed |
| Steps                     | 1. Patient selects the "Virtual Triage" feature <br> 2. Mister Ed asks the patient for information in order to diagnose their condition: <br> &nbsp;&nbsp;&nbsp;&nbsp;2.1. A description of what they are feeling <br> &nbsp;&nbsp;&nbsp;&nbsp;2.2. A series of yes/no questions reagrding symptoms <br> 3. Mister Ed recommends next action based on assessment |
| Variations     (optional) | N/A |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |

<br>

| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.3.Other_Action <br> **history** created 18/09/2024 Jett Lam, modified 25/09/2024 |
| Description               | Mister Ed recommends a course of action other than visiting the ED |
| Actors                    | Patient |
| Assumptions               | Patient has already undergone virtual triage |
| Steps                     | 1. Mister Ed tells patient what they should do instead of visiting the ED: <br> &nbsp;&nbsp;&nbsp;&nbsp;1.1. Visit walk-in clinic <br> &nbsp;&nbsp;&nbsp;&nbsp;1.2. See family doctor <br> &nbsp;&nbsp;&nbsp;&nbsp;1.3. Treat with OTC medication <br> &nbsp;&nbsp;&nbsp;&nbsp;1.4. etc. |
| Variations     (optional) | N/A |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |

<br>

| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.4.Visit_ED <br> **history** created 18/09/2024 Jett Lam, modified 25/09/2024 |
| Description               | Mister Ed recommends patient visit the ED to undergo treatment |
| Actors                    | Patient |
| Assumptions               | Patient has already undergone virtual triage |
| Steps                     | 1. Mister Ed recommends patient visit the ED immediately <br> 2. Mister Ed informs patient about location of nearest ED and expected wait time <br> 3. Patient leaves immediately for the provided ED |
| Variations     (optional) | **#2** Patient may also choose to book an appointment and receive a notification when they can visit |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |

<br>

| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.5.Book_Appointment <br> **history** created 25/09/2024 Jett Lam, modified 25/09/2024 |
| Description               | Patient books appointment with ED instead of waiting in-person |
| Actors                    | Patient |
| Assumptions               | Patient received recommendation to visit ED from Mister Ed |
| Steps                     | 1. Patient |
| Variations     (optional) | N/A |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |

<br>

| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 1.6.Notify_Appointment_Ready <br> **history** created 18/09/2024 Jett Lam |
| Description               |  |
| Actors                    |  |
| Assumptions               |  |
| Steps                     |  |
| Variations     (optional) | N/A |
| Non-Functional (optional) | N/A |
| Issues                    | N/A |