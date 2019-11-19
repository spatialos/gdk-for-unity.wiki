> **Note:** The following changes are only required if you are using a version of the GDK for Unity that is below or equal to `0.3.0`.

Open your `WorkerConnector` classes and change all instances of the `LocatorFlow` Class as shown below.

For example, in the Blank Project, you have to update [`UnityClientConnector.cs`](https://github.com/spatialos/gdk-for-unity-blank-project/blob/6e509ac/workers/unity/Assets/BlankProject/Scripts/Workers/UnityClientConnector.cs#L28) from:

```csharp
builder.SetConnectionFlow(new LocatorFlow(initializer));
```

to:
```csharp
var locator = new LocatorFlow(initializer);
locator.LocatorPort = 443;
builder.SetConnectionFlow(locator);
```

You also have to replace all usage of `RuntimeConfigDefaults.LocatorPort` in your own code with `443`.
