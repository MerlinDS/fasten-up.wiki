Fasten Up is the minimalist UI data binding framework for <a href="https://unity.com/">Unity</a>.

<span style="font-size: x-large; "> 👷 This package currently in development and not ready for use. </span>


## Usage example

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