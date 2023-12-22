The `IMediator` is a base interface for ViewModels.
It is a marker for Views that the class contains the [Bindable](Bindables.md) 
properties that can be bound to the UI components.

Here's an example of a simple Mediator:

```csharp
public partial class MyMediator : IMediator
{
    public Bindable<string> Text { get; } = new();
    
    public MyMediator()
    {
        Text.Value = "Hello World!";
    }
}

```

Or you can use the `MonoBehaviour` as a base class for your Mediator:

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    public Bindable<string> Text { get; } = new();
    
    public void Awake()
    {
        Text.Value = "Hello World!";
    }
}
```

> **Note:** The `partial` keyword must be used for the sake of the source generator.