### Available Widgets

- <a href="https://github.com/ChaseRoth/LilWidgets/wiki/Progress-Widget">*Progress Widget*</a>
- <a href="https://github.com/ChaseRoth/LilWidgets/wiki/Loading-Widget">*Loading Widget*</a>

### Coming Soon:

- Pie Chart Widget

## Most Recent Addition - Loading Widget

The *Loading Widget* is designed to show an infinite loading cycle. This can be used when your app is making a web request and its unknown how long it will take for the targeted resources to return and be populated into the user interface.


Loading Widget Example Page | Loading Widget Test Page
-------------------------|-------------------------
![Progress Widget Example Page](https://raw.githubusercontent.com/ChaseRoth/LilWidgets/main/Resources/Sceenshots/LoadingWidget/screenshot_example1.png)  |  ![Progress Widget Testing Page](https://raw.githubusercontent.com/ChaseRoth/LilWidgets/main/Resources/Sceenshots/LoadingWidget/screenshot_test1.png)

## How to Implement

A simple example of implementing the Loading Widget into your xaml is as follows:
```xaml
<lilWidget:LoadingWidget VerticalOptions="CenterAndExpand"                        
                         ArcColor="#DB3A34"/>
```

Here we are providing a *ArcLength* value of 180° which will make our arc's length be half of a circle.

A more customized implementation would look as follows:
```xaml
 <lilWidget:LoadingWidget VerticalOptions="CenterAndExpand"
                          WidthRequest="100"
                          HeightRequest="100"
                          ArcLength="180"
                          ArcColor="#DB3A34"/>
```

Find out more on the <a href="https://github.com/ChaseRoth/LilWidgets/wiki/Loading-Widget">*Loading Widget*</a> wiki page.
