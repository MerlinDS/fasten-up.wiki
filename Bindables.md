The `Bindable<T>` and `BindableEvent<T>` provide a way to bind properties between a `Mediator` (ViewModel) and UI
elements.

# Bindable\<T\>

The `Bindable<T>` is a property wrapper that binds property between a `Mediator` and UI elements.

Key features:

- Provides a `OnValueChanged` event that can be used to subscribe to value changes from the UI elements.
- The value will be automatically assigned to the UI elements when the `Mediator` is attached to the `View`.
- Provides cross notification between `Binders` - when the value is changed in one `Binder` it will be automatically
  updated in all other `Binders` that are bound to the same `Bindable`.

See [Binders](Binders.md) for more information about available binder types.

#### Simple property example

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private Bindable{string} Text { get; } = new("Hello World!");
}
```

#### Property with value change event example

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private Bindable{string} Text { get; } = new();

    private void Awake()
    {
        Text.OnValueChanged += OnTextChanged;
    }
    
    private void OnTextChanged(string text)
    {
        Debug.Log($"Text changed to: {text}");
    }
    
    private void OnDestroy()
    {
        Text.OnValueChanged -= OnTextChanged;
    }
}
```

# BindableEvent

The `BindableEvent` is a event wrapper that
binds [unity events](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html) between a `Mediator` and UI
elements.

The `BindableEvent` has two flavors:

- `BindableEvent` - binds to the `UnityEvent` with no arguments.
- `BindableEvent<T>` - binds to the `UnityEvent<T>` with one argument.

Key methods:

- `HasListener()` - returns `true` if the event has at least one listener.
- `AddListener()` - adds a listener to the event.
- `RemoveListener()` - removes a listener from the event.
- `Dispose()` - removes all listeners from the event.

See [EventBinder](Binders.md#eventbinders) for more information about available event binder types.

#### No arguments event example

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private BindableEvent OnClick { get; } = new();

    private void Awake()
    {
        OnClick.AddListener(OnClickHandler);
    }
    
    private void OnClickHandler()
    {
        Debug.Log("Clicked!");
    }
    
    private void OnDestroy()
    {
        OnClick.Dispose();
    }
}
```
> **Note:** Be sure to call `Dispose()` or `RemoveListener()` when the `Mediator` is destroyed to avoid memory leaks.

#### One argument event example

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private BindableEvent{PointerEventData} OnClick { get; } = new();

    private void Awake()
    {
        OnClick.AddListener(OnClickHandler);
    }
    
    private void OnClickHandler(PointerEventData data)
    {
        Debug.Log($"Clicked! Position: {data.position}");
    }
    
    private void OnDestroy()
    {
        OnClick.Dispose();
    }
}
```
> **Note:** Be sure to call `Dispose()` or `RemoveListener()` when the `Mediator` is destroyed to avoid memory leaks.