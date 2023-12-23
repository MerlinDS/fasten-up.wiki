The package contains a set of standard binders for Unity components.
You can use them to bind your `Bindable` properties to the Unity components.

# Name field

All binders have the `Name` field used to identify the bindable property in the `Mediator`.
This field is required to be set, otherwise `Binder` will be ignored and error message will be logged during the
runtime.

If you need the `Binder` to be ignored but do not want to log an error message, you can set the `Name` field to start with
a `#` character.

# OneWay binders

These binders use the `OneWay` binding and bind a `Bindable<T>` to the Unity component.

## Text

The `TextBinder` binds a `Bindable<T>` to the `text` property of the `TMP_Text` component.

Supported types:

- `string`
- `int`
- `float`

**Binding Example**:

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
     private Bindable<string> Text { get; } = new(){ Value = "Hello World!" };
}
```

## Color

The `ColorBinder` binds a `Bindable<T>` to the `color` property of the `Graphic` component, such as `Image` or `Text`.

Supported types:

- `Color`

**Binding Example**:

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
     private Bindable<Color> Color { get; } = new(){ Value = Color.red };
}
```

## Sprite

The `SpriteBinder` binds a `Bindable<T>` to the `sprite` property of the `Image` component.

Supported types:

- `Sprite`
- `string` - path to the sprite asset in the `Resources` folder.

**Binding Example**:

This example shows how to set the `Sprite` by using the path to the sprite asset in the `Resources` folder.

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
     private Bindable<string> Sprite { get; } = new(){ Value = "Sprites/MySprite" };
}
```

# TwoWay binders

These binders use the `TwoWay` binding and bind a `Bindable<T>` to the Unity component.

The `OnValueChanged` event of the `Bindable<T>` will be invoked when the value of the Unity component is changed.

## Visibility

The `VisibilityBinder` controls UI element visibility: enables or disables the `ICanvasElement` (`Image`, `Text`, etc.),
`ILayoutElement` (`LayoutGroup`, `LayoutElement`, etc.), or `Canvas` components.

`OnValueChanged` will be invoked when the visibility of the UI element is changed.

> **Note:** Only one `VisibilityBinder` can be used per `GameObject`.

> **Note:** The `VisibilityBinder` does not controls the `GameObject` active state.

> **Best practice:** Use the `VisibilityBinder` with `Canvas` components to avoid traversing over all child components.

Supported types:

- `bool`

**Binding Example**:

```csharp

public partial class MyMediator : MonoBehaviour, IMediator
{
    private Bindable<bool> IsVisible { get; } = new(){ Value = true };
}
```

## InputField

The `InputFieldBinder` binds a `Bindable<T>` to the `text` property of the `TMP_InputField` component.

`OnValueChanged` will be invoked when the value of the `TMP_InputField` is changed.

Supported types:

- `string`

**Binding Example**:

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
     private Bindable<string> InputText { get; } = new();

     private void Awake()
     {
         InputText.OnValueChanged += OnInputTextChanged;
     }
     
     private void OnInputTextChanged(string text)
     {
         // Do something with the text.
     }
    
     private void OnDestroy()
     {
         InputText.OnValueChanged -= OnInputTextChanged;
     }
}
```

> **Note:** Do not forget to unsubscribe from the `OnValueChanged` event when it is no longer needed.

## Slider

The `SliderBinder` binds a `Bindable<T>` to the `value` property of the `Slider` component.

`OnValueChanged` will be invoked when the value of the `Slider` is changed.

Supported types:

- `float`
- `int`

You can configure `Slider` by using `Bindable<T>` with the following types:

- `Vector2` - The `x` and `y` will be used as the `minValue` and `maxValue` of the `Slider`.
- `Vector2Int` - The `x` and `y` will be used as the `minValue` and `maxValue` of the `Slider`.
  Also the whole numbers are used as the step value of the slider.

> **Note:** By default, the `Slider` component uses the `float` type with the `minValue` and `maxValue` set to `0`
> and `1`.

**Binding Example**:

The following example shows how to configure the `Slider` component to use the `int` type with the `minValue`
and `maxValue` set to `0` and `10`, and whole numbers as the step value.

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private Bindable<Vector2Int> Slider { get; } = new(Value = new Vector2Int(0, 10));
    private Bindable<int> SliderValue { get; } = new();
  
    private void Awake()
    {
        SliderValue.OnValueChanged += OnSliderValueChanged;
    }
    
    private void OnSliderValueChanged(int value)
    {
        // Do something with the value.
    }
    
    private void OnDestroy()
    {
        SliderValue.OnValueChanged -= OnSliderValueChanged;
    }
}
```

> **Note:** Do not forget to unsubscribe from the `OnValueChanged` event when it is no longer needed.

## Toggle

The `ToggleBinder` binds a `Bindable<T>` to the `isOn` property of the `Toggle` component.

`OnValueChanged` will be invoked when the value of the `Toggle` is changed.

Supported types:

- `bool`

**Binding Example**:

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private Bindable<bool> IsOn { get; } = new();
    
    private void Awake()
    {
        IsOn.OnValueChanged += OnToggleValueChanged;
    }
    
    private void OnToggleValueChanged(bool isOn)
    {
        // Do something with the isOn.
    }
    
    private void OnDestroy()
    {
        IsOn.OnValueChanged -= OnToggleValueChanged;
    }
}
```

> **Note:** Do not forget to unsubscribe from the `OnValueChanged` event when it is no longer needed.

## Dropdown

The `DropdownBinder` binds a `Bindable<T>` to the `value` property of the `TMP_Dropdown` component.

`OnValueChanged` will be invoked when the value of the `Dropdown` is changed.

Supported types:

- `int`

You can configure `Dropdown` by using `Bindable<T>` with the following types:

- `string[]` - The `string[]` will be used as the options of the `Dropdown`.
- `List<TMP_Dropdown.OptionData>` - The list of `Dropdown` options.

**Binding Example**:

The following example shows how to configure the `Dropdown` component to use the `string[]` as the options.

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private Bindable<string[]> Dropdown { get; } = new(Value = new[] { "Option 1", "Option 2", "Option 3" });
    private Bindable<int> DropdownValue { get; } = new();
  
    private void Awake()
    {
        DropdownValue.OnValueChanged += OnDropdownValueChanged;
    }
    
    private void OnDropdownValueChanged(int value)
    {
        // Do something with the value.
    }
    
    private void OnDestroy()
    {
        DropdownValue.OnValueChanged -= OnDropdownValueChanged;
    }
}
```

> **Note:** Do not forget to unsubscribe from the `OnValueChanged` event when it is no longer needed.

# EventBinders

The `EventBinder` provides a way to bind the Unity component events to the `BindableEvent`.

## Button

The `ButtonBinder` binds the `onClick` event of the `Button` component to the `BindableEvent`.

**Binding Example**:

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
        // Do something.
    }
    
    private void OnDestroy()
    {
        OnClick.Dispose();
    }
}
```

> **Note:** Do not forget to dispose the `BindableEvent` when it is no longer needed.

## Event system handlers

The `PointerBinder` binds events of the `IEventSystemHandler` to the `BindableEvent`.
(See: [SupportedEvents](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/SupportedEvents.html)).

**Supported types**:

- `no arguments`
- `BaseEventData` - Event payload associated with events of the `IEventSystemHandler` component.
  See: [BaseEventData](https://docs.unity3d.com/ScriptReference/EventSystems.BaseEventData.html)

Below you can find the list of the supported event handler binders.

### PointerClick

The `PointerClickBinder` binds events of the `IPointerClickHandler` to the `BindableEvent`

**Binding Example**:

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private BindableEvent<PointerEventData> OnPointerClick { get; } = new();
    
    private void Awake()
    {
        OnPointerClick.AddListener(OnPointerClickHandler);
    }
    
    private void OnPointerClickHandler(PointerEventData eventData)
    {
        // Do something.
    }
    
    private void OnDestroy()
    {
        OnPointerClick.Dispose();
    }
}
```

> **Note:** Do not forget to dispose the `BindableEvent` when it is no longer needed.

### PointerEnter

The `PointerEnterBinder` binds events of the `IPointerEnterHandler` to the `BindableEvent`.

**Binding Example**: See the `PointerClick` [example](#pointerClick).

### PointerExit

The `PointerExitBinder` binds events of the `IPointerExitHandler` to the `BindableEvent`.

**Binding Example**: See the `PointerClick` [example](#pointerClick).

### PointerDown

The `PointerDownBinder` binds events of the `IPointerDownHandler` to the `BindableEvent`.

**Binding Example**: See the `PointerClick` [example](#pointerClick).

### PointerUp

The `PointerUpBinder` binds events of the `IPointerUpHandler` to the `BindableEvent`.

**Binding Example**: See the `PointerClick` [example](#pointerClick).

> **Note:** The `PointerUpBinder` requires the `PointerDownBinder` to be used in pair, see
[documentation](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/api/UnityEngine.EventSystems.IPointerUpHandler.html).

### PointerMove

The `PointerMoveBinder` binds events of the `IPointerMoveHandler` to the `BindableEvent`.

**Binding Example**: See the `PointerClick` [example](#pointerClick).
