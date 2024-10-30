### State
State is a design pattern where the actions available to the system can only be performed conditional to some current program state. In Mister Ed, this will manifest in how different user groups are handled. Actions performable by the system will need to check whether the current user group (not logged in, standard user, medical staff, and admin) is permitted to perform the action, and then execute the action only if permissions are available.

### Further ideas for design patterns to describe in here
* Abstraction (I think that's the term used in the slides) - applies to JSON database?
* Inheritance - could be used for applying sidebar to different pages, or have the different user-type sidebars inherit from each other?
* 1-2 more...