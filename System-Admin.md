# Use Case Diagram
![](https://www.plantuml.com/plantuml/png/TOzDQiCm44RtEiM7zuNc9ziIjwIqqAnC3p18OsUeB1Lfl32bTs-GjJ0fsRsFznYOOrPAEetUUEuL6f5ak2YS9BOgCHYo6XEQRixA8retIcX06Qtv9lj50wCvozKbd5o37mDCcIrbHlCH1xmlzUVBuzgqpk6Lh7ZHkVhDsf-Zatw-JRQt9zwOl5ui9KQdrFUrs_q_TI_ThzEJ4qKdodYc43ZLvc1-JOk7f_B45Gfj2XNS5bnuLxYE_JBgEfWZ1pUD_Wy0)

TODO: add UML diagram

Base diagram I'll build off (WIP - copy/paste into PlantUML to work on it further):
@startuml
left to right direction
actor "System Admin" as A
package "Mister Ed" {
  usecase "Log In" as UC0
  usecase "Add Facility" as UC1
  usecase "Modify Facility" as UC2
  usecase "Add Healthcare Staff" as UC3
  usecase "Modify Healthcare Staff" as UC4
  usecase "Edit Site Banner" as UC5
}
A -> UC0
A --> UC1
A ---> UC2
A ----> UC3
A -----> UC4
A ------> UC5
@enduml



# Use Case Descriptions
| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 4.1.Add_Facility - created 25/09/2024 Marcus Grainger |
| Description               | Add new healthcare facility to site database |
| Actors                    | System Admin |
| Assumptions               | Facility is not already stored in database |
| Steps                     | 1. Admin logs in to Mister Ed <br> 2. Admin selects "Add Facility" <br> 3. Admin enters facility location and contact information <br> 4. Admin confirms information <br> 5. Facility is added to Mister Ed internal database |
| Variations     (optional) | 5. If matching facility is already in database, do not update database and instead present admin with an error message |
| Non-Functional (optional) | 1. Only administrators may perform the above actions |
| Issues                    | N/A |



| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 4.2.Manage_Facility - created 25/09/2024 Marcus Grainger |
| Description               | Modify information for existing facility |
| Actors                    | System Admin |
| Assumptions               | None |
| Steps                     | 1. Admin logs in to Mister Ed <br> 2. Admin selects "Modify facility details" <br> 3. Admin selects the appropriate facility <br> 4. Admin enters updated data for the facility <br> 5. Admin confirms information <br> 6. Facility information is updated in Mister Ed internal database |
| Variations     (optional) | N/A |
| Non-Functional (optional) | 1. Only administrators may perform the above actions |
| Issues                    | N/A |



| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 4.3.Add_Staff - created 25/09/2024 Marcus Grainger |
| Description               | Add user with healthcare staff role |
| Actors                    | System Admin, healthcare staff member |
| Assumptions               | Healthcare staff member is not already stored in database |
| Steps                     | 1. Healthcare staff sends admin workplace and contact information via external channels <br> 2. Admin logs in to Mister Ed <br> 3. Admin selects "Add Healthcare Staff" <br> 4. Admin enters staff workplace location and contact information <br> 5. Admin confirms information <br> 6. Staff member is added to Mister Ed internal database <br> 7. Healthcare staff is notified of account creation |
| Variations     (optional) | 6. If matching staff member is already in database, do not update database and instead present admin with an error message |
| Non-Functional (optional) | 1. Only administrators may perform the above actions |
| Issues                    | N/A |



| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 4.4.Manage_Staff - created 25/09/2024 Marcus Grainger |
| Description               | Modify user information for existing healthcare staff |
| Actors                    | System Admin, healthcare staff member |
| Assumptions               | None |
| Steps                     | 1. Healthcare staff sends admin updated data regarding workplace, contact information, or retirement status <br> 2. Admin logs in to Mister Ed <br> 3. Admin selects "Edit Healthcare Staff Data" <br> 4. Admin selects the appropriate user account <br> 5. Admin enters updated information <br> 6. Admin confirms information <br> 7. Staff member information is updated within database <br> 8. Account owner is notified of updated information |
| Variations     (optional) | N/A |
| Non-Functional (optional) | 1. Only administrators may perform the above actions |
| Issues                    | N/A |



| Item                      | Description |
|---------------------------|-------------|
| Use Case                  | 4.5.Manage_Banner - created 25/09/2024 Marcus Grainger |
| Description               | Modify global banner for Mister Ed |
| Actors                    | System Admin |
| Assumptions               | None |
| Steps                     | 1. Admin logs in to Mister Ed <br> 2. Admin selects "Edit Site Banner" <br> 3. Admin enters a banner message to display to all Mister Ed users <br> 4. Admin confirms information <br> 5. Banner is updated in Mister Ed layout seen by users upon accessing the server |
| Variations     (optional) | N/A |
| Non-Functional (optional) | 1. Only administrators may perform the above actions <br> 2. Action must be reliable even when other Mister Ed services are inaccessible or under considerable strain |
| Issues                    | N/A |