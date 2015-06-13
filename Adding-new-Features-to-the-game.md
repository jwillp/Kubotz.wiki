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



When certain parts of code are used by many features it is wise to place them in the **Common** Package which follows the same form as previously described.


Every time in new feature is implemented in must be done in a seperate branch named with the feature's name.
Once the feature is done it is merged in the dev branch.


