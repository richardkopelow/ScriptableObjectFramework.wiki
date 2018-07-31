# Events - Extending
Extending the event system to make events that pass around any datatype is simple, you need only extend four classes.

## Event Backing
1. Inherit from `BaseEventBacking<T>` with `T` being the type you want to be the event argument.
2. Give it a `CreateAssetMenu` attribute.
```
[CreateAssetMenu(fileName = "NewByteEvent", menuName = "Scriptable Objects/Events/Byte")]
public class ByteEvent : BaseEventHandler<byte> {}
```

## Unity Event
1. Inherit from `UnityEvent<T>` with `T` being the type you want.
```
public class ByteUnityEvent : UnityEvent<byte> {}
``` 

## Event Handler
1. Inherit from `BaseEventHandler<T, Y, Z>` with `T` being the argument type, `Y` being the Event Backing, and `Z` being the Unity Event.
```
public class ByteEventHandler : BaseEventHandler<byte, ByteEventBacking, ByteUnityEvent>
```

## Event Field
1. Inherit from `BaseEvent<T, Y, Z>` with `T` being the argument type, `Y` being the Event Backing, and `Z` being the Event Handler.
2. Give it the `Serializable` attribute.
```
[Serializable]
public class ByteEvent : BaseEvent<byte, ByteEventBacking, ByteEventHandler> { }
```