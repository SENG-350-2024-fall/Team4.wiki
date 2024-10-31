### State
State is a design pattern where the actions available to the system can only be performed conditional to some current program state. In Mister Ed, this will manifest in how different user groups are handled. Actions performable by the system will need to check whether the current user group (not logged in, standard user, medical staff, and admin) is permitted to perform the action, and then execute the action only if permissions are available.

### Singleton
The singleton design pattern ensures that only one instance of a class is available at any given time. This allows for strict control over shared resources such as a database. In the case of the Mister Ed system, only a single instance of the VirtualTriage class should exist for each user. Since this class will be accessing the illness database to perform assessments, a singleton design pattern is ideal.

### Further ideas for design patterns to describe in here
* Abstraction (I think that's the term used in the slides) - applies to JSON database?
* Inheritance - could be used for applying sidebar to different pages, or have the different user-type sidebars inherit from each other?
* 1-2 more...