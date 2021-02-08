
Progress Widget Example Page | Progress Widget Test Page
-------------------------|-------------------------
![Progress Widget Example Page](https://raw.githubusercontent.com/ChaseRoth/LilWidgets/main/Resources/Sceenshots/ProgressWidget/screenshot_example1.png)  |  ![Progress Widget Testing Page](https://raw.githubusercontent.com/ChaseRoth/LilWidgets/main/Resources/Sceenshots/ProgressWidget/screenshot_test1.png)

The *Progress Widget* is designed to show a percentage of a goal or objective. This can be anything from a quiz score where the user attained a 90%, or even a loading bar where the loading process’s progress can be given.


## How to Implement

A simple example of implementing the Progress Widget into your xaml is as follows:
```xaml
<lilWidget:ProgressWidget PercentProgressValue="0.65"                                                    
                          TextColor="#323031"
                          BackArcColor="#FFC857"
                          ProgressArcColor="#DB3A34"/>
```

Here we are providing a percent value to be displayed while also overriding the default colors for the text and arcs.

A more customized implementation would look as follows:
```xaml
<lilWidget:ProgressWidget HorizontalOptions="FillAndExpand"
                          VerticalOptions="FillAndExpand"
                          PercentProgressValue="0.65"
                          StrokeWidth="20"
                          TextMargin="70"             
                          Margin="40"                                                                    
                          TextColor="#323031"
                          BackArcColor="#FFC857"
                          ProgressArcColor="#DB3A34"/>
```

## Main Properties

- <a href="#ppv">PercentProgressValue<a/>
- <a href="#pac">ProgressArcColor</a>
- <a href="#bac">BackArcColor</a>
- <a href="#sc">ShadowColor</a>
- <a href="#itv">IsTextVisible</a>
- <a href="#d">Duration</a>
- <a href="#sw">StrokeWidth</a>
- <a href="#tc">TextColor</a>
- <a href="#tm">TextMargin</a>

<a name="ppv"></a>
### PercentProgressValue

The *PercentProgressValue* property is a bindable property that controls the percentage (1.0 to 0.0) that is displayed. Changing this property will trigger the animation to start.
```cs
public static readonly BindableProperty PercentProgressValueProperty = BindableProperty.Create(nameof(PercentProgressValue), typeof(double), typeof(ProgressWidget), 0d, BindingMode.OneWay, ValidatePercentage, PercentValuePropertyChanged);

public double PercentProgressValue
{
	get => (double)GetValue(PercentProgressValueProperty);
	set => SetValue(PercentProgressValueProperty, value);
}
```
<a name="pac"></a>
### ProgressArcColor

The *ProgressArcColor* property is a bindable property that controls the color of the arc that is displaying the *PercentProgressValue's* value.

```cs
public static readonly BindableProperty ProgressArcColorProperty = BindableProperty.Create(nameof(ProgressArcColor), typeof(Color), typeof(ProgressWidget), Color.White, BindingMode.OneWay, null, ProgressRingColorPropertyChanged);

public Color ProgressArcColor
{
	get => (Color)GetValue(ProgressArcColorProperty);
	set => SetValue(ProgressArcColorProperty, value);
}
```

<a name="bac"></a>
### BackArcColor

The *BackArcColor* property is a bindable property that controls the color of the backing arc. The backing arc is the arc that is positioned directly behind the progress arc.

```cs
public static readonly BindableProperty BackArcColorProperty = BindableProperty.Create(nameof(BackArcColor), typeof(Color), typeof(ProgressWidget), Color.Black, BindingMode.OneWay, null, BackgroundRingColorPropertyChanged);

public Color BackArcColor

{
	get => (Color)GetValue(BackArcColorProperty);
	set => SetValue(BackArcColorProperty, value);
}
```

<a name="sc"></a>
### ShadowColor

The *ShadowColor* property is a bindable property that controls that color of the shadow used around the arcs.

```cs
public static readonly BindableProperty ShadowColorProperty = BindableProperty.Create(nameof(ShadowColor), typeof(Color), typeof(ProgressWidget), defaultShadowColor, BindingMode.OneWay, null, ShadowColorPropertyChanged);

public Color ShadowColor
{
	get => (Color)GetValue(ShadowColorProperty);
	set => SetValue(ShadowColorProperty, value);
}
```

<a name="itv"></a>
### IsTextVisible

The *IsTextVisible* property is a bindable property that controls the visibility of the percentage text in the center of the widget.

```cs
public static readonly BindableProperty IsTextVisibleProperty = BindableProperty.Create(nameof(IsTextVisible), typeof(bool), typeof(ProgressWidget), true, BindingMode.OneWay, null, IsTextVisiblePropertyChanged);

public bool IsTextVisible
{
	get => (bool)GetValue(IsTextVisibleProperty);
	set => SetValue(IsTextVisibleProperty, value);
}
```

<a name="d"></a>
### Duration

The *Duration* property is a bindable property that controls the time it takes in milliseconds for the animation to go from 0% to 100%. This means that if the duration is set to 2000 milliseconds and the *PercentProgressValue* changes by 50%; It will only take 1000 milliseconds to complete the animation.

```cs
public static readonly BindableProperty DurationProperty = BindableProperty.Create(nameof(Duration), typeof(float), typeof(ProgressWidget), DEFAULT_ANIMATION_DURATION);

public float Duration
{
	get => (float)GetValue(DurationProperty);
	set => SetValue(DurationProperty, value);
}
```

<a name="sw"></a>
### StrokeWidth

The *StrokeWidth* property is a bindable property that controls the width of the arcs. 

When resizing the widget the actual strokewidth being used behind the scene will change. A ratio/percentage of the provided strokewidth and the widgets total width is taken when the property is set. Therefore when resizing the actual strokewidth value being used can be changed to help keep the desired look.

```cs
public static readonly BindableProperty StrokeWidthProperty = BindableProperty.Create(nameof(StrokeWidth), typeof(float), typeof(ProgressWidget), DEFAULT_STROKE_WIDTH, BindingMode.OneWay, null, StokeWidthPropertyChanged);

public float StrokeWidth
{
	get => (float)GetValue(StrokeWidthProperty);
	set => SetValue(StrokeWidthProperty, value);
}
```

<a name="tc"></a>
### TextColor

The *TextColor* property is a bindable property that controls the color of the percentage text displayed in the center of the widget.

```cs
public static readonly BindableProperty TextColorProperty = BindableProperty.Create(nameof(TextColor), typeof(Color), typeof(ProgressWidget), defaultTextColor, BindingMode.OneWay, null, TextColorPropertyChanged);

public Color TextColor
{
	get => (Color)GetValue(TextColorProperty);
	set => SetValue(TextColorProperty, value);
}
```

<a name="tm"></a>
### TextMargin

The *TextMargin* property is a bindable property that controls the margin/spacing used on the left and right sides of the percentage text. This property takes a `float` instead of the `Thickness` type because the top and bottom cannot be defined and the left and right margins will always be the same value.

```cs
public static readonly BindableProperty TextMarginProperty = BindableProperty.Create(nameof(TextMargin), typeof(float), typeof(ProgressWidget), DEFAULT_ARC_TO_TEXT_SPACING, BindingMode.OneWay, null, ArcToTextSpacingPropertyChanged);

public float TextMargin
{
	get => (float)GetValue(TextMarginProperty);
	set => SetValue(TextMarginProperty, value);
}
```

## A Visual Aid

<p align="center">
    <img src="https://github.com/ChaseRoth/LilWidgets/blob/main/Resources/Sceenshots/ProgressWidget/screenshot_breakdown1.png" alt="Lil Widgets Properties Breakdown" width="50%"/>

I am testing to see how this text is positioned and also how it changes in respect to the viewport width.

</p>

