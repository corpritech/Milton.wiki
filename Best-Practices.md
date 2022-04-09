# State Classes

* **Do** use properties instead of fields.
  * Fields are not supported.
* **Do** use init-only setters for properties.
  * Using init-only setters prevents accidental mutations.
* **Do** keep state classes concise feature focused.
  * Keeping state classes small and feature focused improves organization and efficiency.
* **Do** use read-only value/enumerable types.
  * Using read-only types prevents state mutations.
* **Don't** use public setters.
  * Public setters allow state to be mutated.
* **Don't** use overly broad state classes.
  * Overly broad state classes will result in less efficient rebuilds due to their size and number of observers.

Good Example
```c#
public class CurrentUser
{
  public int Id { get; init; }
  public string FirstName { get; init; } = "Unknown";
  public IEnumerable<string> Permissions { get; init; } = new List();
}
```

Bad Example
```c#
public class GlobalState
{
  public int CurrentUserId { get; set; }
  public string CurrentUserFirstName { get; set; } = "Unknown";
  public List<string> Permissions { get; set; } = new();
}
```

# State Updates

* **Do** use bulk updates whenever more than one property needs to be updated.
  * In order to reduce the number of times observers are invoked.
* **Don't** update state from within an observer for the same state/property.
  * A state update from within an observer for the same state/property may create an infinite circular invocation loop.
* **Don't** assign properties with mutable values.
  * State values should be immutable.
