# What is a State?
A State is a wrapper that wraps a state of a given type and provides various utilities for observing and updating the State.

# Creating a State
To create a state, simply instantiate a State<T> where T is the desired state class. 
```c#
var state = new State<User>();
```