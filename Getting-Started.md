# Using Microsoft.Extensions.DependencyInjection
Under normal circumstances, Milton is added to the service collection during application startup. Afterwards, `State` instances can be injected using the `IState` interface.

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

## Conclusion

This concludes the steps for installing Milton into an existing .NET application. To add additional state types, simply repeat steps 2 and 3 as needed.