# Events - Getting Started
## Defining Events
1. Right click in the project explorer or go to the Asset menu.
2. Click on Create -> Scriptable Objects -> Events -> _Event Type_.
[[/Images/CreateEvent.png|width=500px|alt=CreateEvent]]

## Handling Events
1. Place a handler of the appropriate type on the listening GameObject.
2. Link handler code through the Unity event in the Handler script.
[[/Images/HandleEvent.png|width=500px|alt=CreateEvent]]

## Firing Events
1. Reference the event in the firing script.
2. Call the `Fire` function.