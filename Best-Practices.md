# State Classes

* **Do** use properties instead of fields.
* * Fields are not supported.
* **Do** use init-only setters for properties.
* * Using init-only setters prevents accidental mutations.
* **Do** keep state classes concise feature focused.
* * Keeping state classes small and feature focused improves organization and efficiency.
* **Don't** use public setters.
* * Public setters allow state to be mutated.
* **Don't** use overly broad state classes.
* * Overly broad state classes will result in less efficient rebuilds due to their size and number of observers.