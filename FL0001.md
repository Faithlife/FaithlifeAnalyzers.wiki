# AsyncWorkItem.Current must only be used in methods that return IEnumerable<AsyncAction>.

The only safe location from which to access `AsyncWorkItem.Current` is from within a method that returns an `IEnumerable<AsyncAction>`.
This analyzer flags any usages outside of that context.

#### Suggested Fixes

* If the method in which `AsyncWorkItem.Current` takes a parameter of type `IWorkState`, this parameter will be suggested.
* A new parameter of type `IWorkState` on the method in which `AsyncWorkItem.Current` will always be suggested.

#### Limitations

Currently, this analyzer only makes suggestions when `AsyncWorkItem.Current` is passed as a parameter to another method.
If `AsyncWorkItem.Current` is used as the target of an assignment or in some other context, no suggestions will be provided.
