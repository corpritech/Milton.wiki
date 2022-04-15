# Using Microsoft.Extensions.DependencyInjection
Under normal circumstances, Milton is added to the service collection during application startup. Afterwards scoped `State` instances can be injected using the `IState` interface.

## Step 1 - Add Milton to the Service Collection

Adding Milton to the service collection allows [`State`](State) instances to be injected at runtime. 

1. Install the `CorpriTech.Milton.Extensions.Microsoft.DependencyInjection` nuget package.
   ```
   dotnet add package CorpriTech.Milton.Extensions.Microsoft.DependencyInjection
   ```
2. Add Milton to the service collection in Startup.cs or Program.cs (depending on your project architecture)
   ```c#
   builder.Services.AddMilton();
   ```

### State Lifetime

By default, Milton will add `IState` instances to the service collection using the `ServiceLifetime.Scoped` service lifetime. Using the scoped lifetime is recommended as it has the least side-affects when used with pre-rendering. Using a singleton lifetime for `IState` instances may cause undesired side-affects such as leaking data between simultaneous pre-renders for different users, or failing to automatically re-render components when utilizing component extensions.

In the event that you need to adjust `IState` service lifetime, you can simply pass in a `ServiceLifetime` to the `AddMilton` call on the service collection.

```c#
builder.Services.AddMilton(ServiceLifetime.Singleton);
```

## Step 2 - Build a Cool State Class

The state class will hold all of the values for a specific state. It should be designed with [best practices](Best-Practices) in mind.

```c#
public class CurrentUserState
{
    public int Id {get; init;}
    public string UserName {get; init;} = "Unknown";
}
```

## Step 3 - Inject the State where Needed

Milton will construct a singleton State wrapping the custom state class.

```c#
public class UserService
{
    private readonly IState<CurrentUserState> _currentUserState;

    public UserService(IState<CurrentUserState> currentUserState)
    {
        _currentUserState = currentUserState;
    }
}
```

### Accessing State from Singleton Instances

Because Milton uses scoped `IState` instances by default, accessing a state within a singleton service can be difficult. To make this easy, we have created a singleton `IStateAccessor` instance which can be injected at runtime into singleton services.

```c#
public class MySingletonService
{
    private readonly IStateAccessor<CurrentUserState> _currentUserStateAccessor;

    public MySingletonService(IStateAccessor<CurrentUserState> currentUserStateAccessor)
    {
        _currentUserStateAccessor = currentUserStateAccessor;
    }

    public void DoSomething()
    {
        var currentUserUserName = _currentUserStateAccessor.State?.CurrentState.UserName ?? string.Empty;
    }
}
```

## Conclusion

This concludes the steps for installing Milton into an existing .NET application. To add additional state types, simply repeat steps 2 and 3 as needed.