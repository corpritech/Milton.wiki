# What is a State?
A State is a wrapper that wraps a state of a given type and provides various utilities for observing and updating the State.

# Creating a State
A State can be instantiated two different ways.

## Automatic
With automatic instantiation, the provided type is instantiated automatically. In this case, the provided type _must_ have a public parameterless constructor.
```c#
var state = new State<User>();
```

## Manual
With manual instantiation, the provided type is passed into the constructor. In this case, the provided type _must_ either have a public parameterless constructor, or implement [IClonable](https://docs.microsoft.com/en-us/dotnet/api/system.icloneable?view=net-6.0).
```c#
var user = new User();
var state = new State(user);
```

# Observing a State
When observing a state, you can either be notified of changes to all properties, or to changes of specific properties.

## All Properties
When observing changes for all properties, the next state is provided to the observer.
```c#
state.OnChange(newState => 
{
   // ...
});
```

## Specific Properties
When observing changes for specific properties, the new value and old value are provided to the observer.
```c#
state.OnChange(state => state.FirstName, (newValue, oldValue) => 
{
   // ...
});
```
