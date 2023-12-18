# BindPoint

```csharp
BindPoint<string> Text = new ();
Text.Value
```

# Bindable

```csharp
public class BindableTest : BaseBindable, IBindale<string>
{
}
```

# Mediator

## Usage example

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    public BindPoint<string> Text = new ();
    
    public void Awake()
    {
        Text.Value = "Hello World!";
    }
}
```