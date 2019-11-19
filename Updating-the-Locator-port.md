The following changes are only required if you use any version of the GDK for Unity that is below or equal to `0.3.0`.

Open your `WorkerConnector` classes, and make a change to all usages of the `LocatorFlow`.
For example, in the Blank Project, you will have to update `UnityClientConnector.cs`.

https://github.com/spatialos/gdk-for-unity-blank-project/blob/6e509ac/workers/unity/Assets/BlankProject/Scripts/Workers/UnityClientConnector.cs#L28
From:
```csharp
builder.SetConnectionFlow(new LocatorFlow(initializer));
```

To:
```csharp
var locator = new LocatorFlow(initializer);
locator.LocatorPort = 443;
builder.SetConnectionFlow(locator);
```

You will also have to replace all usage of `RuntimeConfigDefaults.LocatorPort` in your own code with `443`.
