# What is a State?
A `State` is a wrapper that wraps an object of a given type and provides various utilities for observing and updating the State.

## Immutability
A State's `CurrentState` property, and the values therein are immutable by design.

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

# Accessing State Values
State values are accessible under the immutable `CurrentState` property.
```c#
var currentFirstName = state.CurrentState.FirstName;
```

# Observing State Changes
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

# Updating State Values
When updating state values, you can either update individual properties, or update multiple properties at once.

## Individual Properties
When updating an individual property, the first parameter should specify the parameter to update, the second parameter should specify the new value. This will trigger a state rebuild which will notify all observers of state changes. 
```c#
state.UpdateAsync(state => state.FirstName, "Milton");
```

## Multiple Properties
When updating multiple properties, a `IStateUpdateBuilder` is provided to update multiple properties. This will trigger a state rebuild which will notify all observers of state changes.
```c#
state.UpdateAsync(builder => 
{
  builder.Update(state => state.FirstName, "Milton");
  builder.Update(state => state.Enabled, true);
}); 
```