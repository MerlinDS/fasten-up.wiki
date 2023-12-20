# Mediator

The IMediator interface is used to identify the class that will be used as a target for the source generator.

The `partial` keyword must be used for the sake of the source generator. 

The source generator will generate the code that will bind the [Bindables](#bindables) to the [BindPoints](#bindpoint) of the Mediator.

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

# BindPoint

The BindPoint is a generic class that allows you to bind a value to components.

```csharp
BindPoint<string> Text = new ();
```

## Value property

The value of the BindPoint can be set and retrieved using the Value property.

```csharp
Text.Value = "Hello World!";
```

When bindable components are bound to the BindPoint, they are updated with the current value of the BindPoint.

## OnValueChanged event

You can subscribe to the OnValueChanged event to be notified when the value changes.

```csharp
Text.OnValueChanged += (value) => Debug.Log($"Text: {value}");
```

# BindAction

The BindAction is a class that allows you to bind
an [UnityActions](https://docs.unity3d.com/ScriptReference/Events.UnityAction.html) to components.

## AddListener

```csharp
BindAction OnClick = new ();
OnClick.AddListener(OnClickHandler);

void OnClickHandler() => Debug.Log("Clicked!");
```
Or generic version:
```csharp
BindAction<PointerEventData> OnMove = new ();
OnMove.AddListener(OnMoveHandler);

void OnMoveHandler(PointerEventData eventData) => Debug.Log($"Clicked: {eventData.position}");
```

## RemoveListener

To remove a listener, you must pass the same method that was passed to the AddListener method.

```csharp
OnClick.RemoveListener(OnClickHandler);
```

## HasListener

You can check if the BindAction has any listeners.

```csharp
if (OnClick.HasListener(OnClickHandler))
{
    Debug.Log("OnClick has listeners");
}
```

## Dispose

You can dispose of the BindAction to remove all listeners.

```csharp
OnClick.Dispose();
```

Use it before destroying of the Mediator to avoid memory leaks. 

In MonoBehaviour, you can use the OnDestroy method.

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private BindAction OnClick = new ();
    
    public void Awake()
    {
        OnClick.AddListener(OnClickHandler);
    }
    
    private void OnDestroy()
    {
        OnClick.Dispose();
    }
}
```

# Bindables

Bindable is a component that can be attached to GameObject.
It allows you to bind any [BindPoint](#bindpoint) or [BindAction](#bindaction) to the Unity component.

All Bindables must have a name that is used to identify them in the [Mediator](#mediator).

For example, you can bind a [BindPoint](#bindpoint) to a [Text](#text) component:

The name of the Bindable must be the same as the name of the BindPoint in the Mediator.

You can add multiple Bindables to the same GameObject.

```csharp
public partial class MyMediator : MonoBehaviour, IMediator
{
    private BindPoint<string> Label = new ();
    
    public void Awake()
    {
        Label.Value = "Hello World!";
    }
}
```

## Color

This component allows you to bind a [BindPoint](#bindpoint) to
the [Color](https://docs.unity3d.com/ScriptReference/Color.html) property of
the [Graphic](https://docs.unity3d.com/ScriptReference/UI.Graphic.html) component, or
the [SpriteRenderer](https://docs.unity3d.com/ScriptReference/SpriteRenderer.html) component.

```csharp
private BindPoint<Color> Color = new ();
Color.Value = Color.red;
```

## Text

This component allows you to bind a [BindPoint](#bindpoint) to the text property of
the [TextMeshPro - Text (UI)](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/api/TMPro.TextMeshProUGUI.html)
component.

```csharp
private BindPoint<string> Text = new ();
Text.Value = "Hello World!";
```

This bindable component can be bound to these types of [BindPoint](#bindpoint):

- BindPoint\<string\>
- BindPoint\<int\>
- BindPoint\<float\>

## Sprite

This component allows you to bind a [BindPoint](#bindpoint) to the sprite property of
the [Image](https://docs.unity3d.com/ScriptReference/UI.Image.html) component, or
the [SpriteRenderer](https://docs.unity3d.com/ScriptReference/SpriteRenderer.html) component.

```csharp
private BindPoint<Sprite> Sprite = new ();
Sprite.Value = Resources.Load<Sprite>("MySprite");
```

or

```csharp
private BindPoint<string> Sprite = new ();
Sprite.Value = "MySprite";
``` 

This bindable component can be bound to these types of [BindPoint](#bindpoint):

- BindPoint\<Sprite\>
- BindPoint\<string\> - The string must be the name of the sprite in the Resources folder.

## Toggle

This component allows you to bind a [BindPoint](#bindpoint) to the isOn property of
the [Toggle](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Toggle.html) component.

You can subscribe to the [OnValueChanged](#onvaluechanged-event) event of the [BindPoint](#bindpoint) to be notified when the
value changes.

```csharp
private BindPoint<bool> IsOn = new ();
IsOn.OnValueChanged += (value) => Debug.Log($"IsOn: {value}");
IsOn.Value = true;
```

## Input Field

This component allows you to bind a [BindPoint](#bindpoint) to the text property of
the [InputField](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/api/TMPro.TMP_InputField.html) component,
and subscribe to the [OnValueChanged](#onvaluechanged-event) event of the [BindPoint](#bindpoint) to be notified when the
input field value changes.

```csharp
private BindPoint<string> Text = new ();
Text.OnValueChanged += (value) => Debug.Log($"Text: {value}");
```

## Slider

This component allows you to bind a [BindPoint](#bindpoint) to the value property of
the [Slider](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Slider.html) component,
and subscribe to the [OnValueChanged](#onvaluechanged-event) event of the [BindPoint](#bindpoint) to be notified when the.

Also you can bind a [BindPoint](#bindpoint) to set the min and max values of the slider.

```csharp
private BindPoint<Vector2Int> SlideRange = new ();
private BindPoint<int> SlideValue = new ();

SliderValue.OnValueChanged += (value) => Debug.Log($"SliderValue: {value}");
SlideRange.Value = new Vector2Int(0, 100);// Set min and max values of the slider. The whole numbers are used as the step value of the slider.
SlideValue.Value = 50;
```
This bindable component can be bound to these types of [BindPoint](#bindpoint):

- `BindPoint<float>`
- `BindPoint<Vector2>` - The x and y values of the vector are used as the min and max values of the slider.
- `BindPoint<int>`
- `BindPoint<Vector2Int>` - The x and y values of the vector are used as the min and max values of the slider. 
Also the whole numbers are used as the step value of the slider.

## Dropdown

This component allows you to bind a [BindPoint](#bindpoint) to the value property of
the [TMP_Dropdown](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/api/TMPro.TMP_Dropdown.html?q=Dropdown) component,
and subscribe to the [OnValueChanged](#onvaluechanged-event) event of the [BindPoint](#bindpoint) to be notified when the.

Also you can bind a [BindPoint](#bindpoint) to set the options of the dropdown.

```csharp
private BindPoint<string[]> Options = new ();
private BindPoint<int> Value = new ();

Value.OnValueChanged += (value) => Debug.Log($"Value: {value}");
Options.Value = new string[] { "Option 1", "Option 2", "Option 3" };
Value.Value = 1;
```

This bindable component can be bound to these types of [BindPoint](#bindpoint):

- `BindPoint<int>` - The index of the option.
- `BindPoint<string>` - The value of the option.
- `BindPoint<string[]>` - The array of the strings that are used as the options.
- `BindPoint<List<OptionData>>` - The list of the options.

## Button

This component allows you to bind a [BindAction](#bindaction) to the onClick event of
the [Button](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/script-Button.html) component.

```csharp
private BindAction OnClick = new ();
OnClick.AddListener(OnClickHandler);

void OnClickHandler() => Debug.Log("Clicked!");
```

## Event handlers

You can bind a [BindAction](#bindaction) to the [event handlers](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/SupportedEvents.html) of the components.

- `BindAction` - bind to the event handlers that have no parameters.
- `BindAction<PointerEventData>` - bind to the event handlers that have the 
[PointerEventData](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/api/UnityEngine.EventSystems.PointerEventData.html) parameter.

You can bind multiple event handlers to the same game object.

### Pointer Click

This component allows you to bind a [BindAction](#bindaction) to the onClick event of `IPointerClickHandler`.

```csharp
private BindAction<PointerEventData> OnClick = new ();
OnClick.AddListener(OnClickHandler);

void OnClickHandler(PointerEventData eventData) => Debug.Log($"Clicked: {eventData.position}");
```

### Pointer Enter

This component allows you to bind a [BindAction](#bindaction) to the onPointerEnter event of `IPointerEnterHandler`.

```csharp
private BindAction<PointerEventData> OnEnter = new ();
OnEnter.AddListener(OnEnterHandler);

void OnEnterHandler(PointerEventData eventData) => Debug.Log($"Entered: {eventData.position}");
```

### Pointer Exit

This component allows you to bind a [BindAction](#bindaction) to the onPointerExit event of `IPointerExitHandler`.

```csharp
private BindAction<PointerEventData> OnExit = new ();
OnExit.AddListener(OnExitHandler);

void OnExitHandler(PointerEventData eventData) => Debug.Log($"Exited: {eventData.position}");
```

### Pointer Down

This component allows you to bind a [BindAction](#bindaction) to the onPointerDown event of `IPointerDownHandler`.

```csharp
private BindAction<PointerEventData> OnDown = new ();
OnDown.AddListener(OnDownHandler);

void OnDownHandler(PointerEventData eventData) => Debug.Log($"Down: {eventData.position}");
```

### Pointer Up

This component allows you to bind a [BindAction](#bindaction) to the onPointerUp event of `IPointerUpHandler`.

```csharp
private BindAction<PointerEventData> OnUp = new ();
OnUp.AddListener(OnUpHandler);

void OnUpHandler(PointerEventData eventData) => Debug.Log($"Up: {eventData.position}");
```

### Pointer Move

This component allows you to bind a [BindAction](#bindaction) to the onPointerMove event of `IPointerMoveHandler`.

```csharp
private BindAction<PointerEventData> OnMove = new ();
OnMove.AddListener(OnMoveHandler);

void OnMoveHandler(PointerEventData eventData) => Debug.Log($"Moved: {eventData.position}");
```