# Events - Getting Started
## Defining Events
1. Right click in the project explorer or go to the Asset menu.
2. Click on Create -> Scriptable Objects -> Events -> _Event Type_.  
[[/Images/CreateEvent.png|width=500px|alt=CreateEvent]]

## Handling Events
### In Scene
1. Place a handler of the appropriate type on the listening GameObject.
2. Link handler code through the Unity event in the Handler script.
[[/Images/HandleEvent.PNG|width=500px|alt=CreateEvent]]  
### In Project
1. Link handler code directly in the Event  
[[/Images/LinkingEventCode.PNG|width=500px|alt=CreateEvent]]

## Referencing Events
1. Define a public Event of the type you want.
```C#
public FloatEvent DamageDealt;
```
[[/Images/EventLink.png|width=500px|alt=EventLink]]  
2. Click the arrow icon to the left of the field to set it to either an SO for the event or an event handler.
3. In the editor, link the field to the target.

## Firing Events
1. Reference the event in the firing script.
2. Call the `Fire` function.

## Manually firing events
1. Click on the event object in the project.
2. Give a value to pass to the event when fired.
3. Click the Fire button.  
[[/Images/|width=500px|FireEvent]]