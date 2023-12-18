# Fasten Up

Fasten Up is the minimalist UI data binding framework for <a href="https://unity.com/">Unity</a>.

## Work in progress! 👷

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