# Fasten Up

<span style="font-size: x-large; "> 👷 This package currently in development and not ready for use. </span>

## Usage example

### Usage example

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    public BindPoint{string} Text = new ();
    
    public void Awake()
    {
        Text.Value = "Hello World!";
    }
}
```