#Useful Events
Most of the logic of the systems is event driven.
There are 2 types of events:
- _Normal_ Events: the event that occured
- Action Events: these represents the desire of an entity to commit an action

## Action vs _Normal_ events
Example: a player presses the Jump key.
In that case the player is triggering an Action event (JumpActionEvent).
Then the logic system verifies that the entity can jump and fires
a JumpEvent notifying the game that the player actually jumped.
