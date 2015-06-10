A feature in the game has three components
 - the Data
 - the Logic
 - the Events

In terms of ECS it means:
* the data => the components
* the logic => the system(s) and script(s)
* the events => the event(s)

Therefore, in order to implement a new feature, one must create a package with the following form  
**FeatureName/**
* Components/
* Entities/ (For the Factories)
* Systems/
* Scripts/
* Events/