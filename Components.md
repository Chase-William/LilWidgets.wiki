# Components
This page contains the documentation for all the components that are used internally by the library. Lil Widgets is built primarily using a component model to reduce dependencies and code base complexity.


<a name="ViewRect"></a>
## ViewRect
The ViewRect’s main functionality is to provide information about the relationship between the width and height given. 

### Public Properties

- LimitingSpan: Indicates whether the width and height are equal in length or which is the smaller of the two.
- LimitingSpanLength: Length of the limiting span given in the *Update* method parameters.

### Public Constructors

- ViewRect(): Default
- ViewRect(width, height): This constructor will call the *Update* method and pass in the given values.

### Public Functions

- Update(width, height): This function takes the width and height as parameters to update the encapsulating classes properties.

Note: It is recommended that this function be called in *OnSizeAllocated* or *SizeChanged*.

### Example Use Case
For example, you are drawing a circle inside a rectangle. You need the circle to only be as big as the smallest span (width, height). This is necessary so your circle does not clip off the view. Overriding the OnSizeAllocated method (assuming you are working inside a visual element) will allow you to be notified when the size of the view you are drawing in changes. So, inside OnSizeAllocated forward the width and height to the Update method (Inside next to base. OnSizeAllocated). Now inside your render function that invalidates when changes to the UI are made; You can use the `ViewRect` to easily get the smaller of the two sides. Simply use the LimitingSpanLength property to get the smaller of the two spans for your calculations.

Break Down:
1. Create a `ViewRect` variable and initialize it.
1. Call its Update method and provide the width and height of the view you are drawing in.
1. Use the value stored in `ViewRect`’s LimitingSpanLength property to get the smaller span (limiting span).

If you are using SkiaSharp or some other similar graphics API you might have noticed a possible issue. Xamarin’s OnSizeAllocated provides the width and height in density independent-pixels and your render method might be pixel based. To resolve this, convert the DPI based width and height to pixels before passing it to the update method. Therefore, that calculation is only done when absolutely needed.

Rule(s): This class is independent from any unit of measurement. 
