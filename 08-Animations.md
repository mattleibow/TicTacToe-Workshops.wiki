In this section we are going to have a look at adding a little bit of animation to the game to make things more fluid. In the physical world, nothing moves instantly and always has some form of a transition. In the same way, we can add animations to our apps to help with the way it "feels".

> You can view the [code][code] and the [diff][diff] for this step on GitHub.

## Creating the game controls

At this point, we have a launcher page that will take us to an almost-blank game page. Somewhere, there is a tic-tac-toe board that is just waiting to come alive.

To start making the game page, we can just use a simple `<Grid>`. We are not going to have any real rows or columns, but the grid layout has some nice features that we can use.

> We can just delete the back button that we have right now because we are going to add a new one after we added the game board.

### Adding the game board

In that grid, we can add the game board just like any other control. One thing that is different is the namespace. Because our custom control is not in the default Xamarin.Forms namespace, we have to let the XAML engine know. To do this, we add a new XAML namespace in the page declaration:

```xaml
<ContentPage xmlns:local="clr-namespace:TicTacToe">
```

Now, we can use this namespace to add our board to the grid (with a little padding), making sure we give it a name so we can access it from the animation code later:

```xaml
<Grid Padding="20">
    <local:BoardView x:Name="boardView"
                     HorizontalOptions="Center"
                     VerticalOptions="Center" />
</Grid>
```

Because we are going to animate this board in using a zoom animation, we want to set the width and height fo be zero. However, this will hide it from the previewer and we do still want to see it. We can work around this by setting the properties as we want, and then add design-time properties to undo it:

```xaml
<local:BoardView x:Name="boardView"
                 WidthRequest="0" d:WidthRequest="200"
                 HeightRequest="0" d:HeightRequest="200"
                 HorizontalOptions="Center"
                 VerticalOptions="Center" />
```

In order for the design-time properties to work, we must make sure we have added the correct namespaces to the page:

```xaml
<ContentPage xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://xamarin.com/schemas/2014/forms/design"
             mc:Ignorable="d">
```

> We should be able to see the board in the previewer, but if we run the game, we won't see anything because it with have a width and height of zero.

### Adding the other controls

Now that our board is in place, we can add the back button back in. Previously, we had this button floating in the middle of the page. What we actually want is this button to float in the top left.

And, because we are going to animate this in with a bounce from the top, we want to make sure that it starts off the screen. To do this, we can use the `TranslateY` property and use a value that will guarantee it starts off the screen. But, then we run into the same issue with the game board, we can't see it in the previewer. We can fix it the same way, just add design-time properties to undo it.

```xaml
<Button x:Name="backButton"
        Text="GIVE UP" Clicked="OnBackClicked"
        TranslationY="-100" d:TranslationY="0"
        WidthRequest="100" HeightRequest="40"
        HorizontalOptions="Start"
        VerticalOptions="Start" />
```

Just like the button, we can add other controls to the grid. We also want to show which player needs to go next. In this case, we want a stack layout at the bottom of the screen. This layout is also going to start off the screen, so we are going to do the same thing with the `TranslateY` property:

```xaml
<StackLayout x:Name="currentPlayerLayout"
             HorizontalOptions="Center"
             VerticalOptions="End"
             TranslationY="100" d:TranslationY="0">
    <Label Text="Current Player"
           HorizontalOptions="Center" />
    <Label Text="X"
           Style="{StaticResource FancyFontLabelStyle}"
           FontSize="20"
           HorizontalOptions="Center" />
</StackLayout>
```

> Again, we will see the button and text in the previewer, but nothing when we run the game.

## Animating the game controls in

Because we want to animate the controls when the page appears on the screen, we can just override the `OnAppearing` method of the page (`GamePage.xaml.cs`) as work there.

Starting with the back button, we can just add a single line of animation code:

```csharp
protected override void OnAppearing()
{
    base.OnAppearing();

    backButton.TranslateTo(0, 0, 500, Easing.BounceOut);
}
```

This is a very simple way to do animations, and it starts from the current translation in the XAML (0, -100) and animates it (for 500ms) using an easing (a nice bounce) to the desired translation (0, 0).

> You can [read more about easings][easings] in the docs.

> We translate to a Y value of 0 because we have applied a negative translation of -100 in the XAML. Effectively, we undo the translation we applied in the XAML.

We can do the exact same thing for the status at the bottom of the screen:

```csharp
currentPlayerLayout.TranslateTo(0, 0, 500, Easing.BounceOut);
```

If we take a closer look at the `TranslateTo` method, we can see that it returns a `Task<bool>`. This is because we may want to wait for the animation to end. In our case, we to _not_ want to chain the animations, but have them all run at the same time. Thus, we do _not_ await the result.

To see the difference between not awaiting the animations and awaiting the animations have a look below. The first is _without_ `await`, the second is _with_ `await`:

<p align="center">
<img width="220" src="images/08-hud-simultaneous.gif" />
<img width="220" src="images/08-hud-consecutive.gif" />
</p>

> You can [read more about animations][animations] in the docs.

## Animating the game board in

Now that the controls are animating, we can animate the board in. This is almost the same, except that we want to process the animation ourselves.

Because we want to zoom the board in, we might be tempted to use a scale animation. However, this is not what we actually want because we don't want to _scale_ the board, we want to _resize_ it.

And, the code to do this is just as easy to do. We use the `Animate` method that takes a callback that will fire multiple times as the animation progresses. We can also use timing and easing:

```csharp
var minSize = Math.Min(Width, Height) * 0.75;
boardView.Animate("resize", resize, length: 500, easing: Easing.SpringOut);

void resize(double f)
{
    var deltaSize = minSize * f;
    boardView.WidthRequest = deltaSize;
    boardView.HeightRequest = deltaSize;
}
```

> Because the `resize` method is so small and is very specific, we make this a nested or local method. This will keep the main API surface clean. You can read [more about local methods][local-functions] in the docs.

To do this animation, we first get the size of the board we want. In our app, we want the board to be 75% of the shortest length of the app (width in portrait and height in landscape).

Once we have the final size, we run an animation and pass it our callback. In this case, the value animates from 0..1, with 0 being no progress and 1 being complete.

> Because we have specified an easing that overshoots the final size, the values may go beyond 1. And, in this particular case, it goes from 0 to 1.1 and then to 1.

If we are to run this, we can see that our page animates quite nicely:

<p align="center">
<img width="220" src="images/08-complete-animation.gif" />
</p>

## Responding to page size changes

One last this to make this screen awesome is to make sure that we keep the board size at 75% of the screen size. This is important for devices that support multiple windows or resizing windows.

This is also fairly simple to o as the page has a `SizeChanged` event that we can just use. In our XAML, we can attach a handler:

```xaml
<ContentPage SizeChanged="OnPageSizeChanged">
```

And then in our code behind, we can make sure that every time the page resizes, we update the dimensions of the board:

```csharp
private void OnPageSizeChanged(object sender, EventArgs e)
{
    var minSize = Math.Min(Width, Height) * 0.75;
    boardView.WidthRequest = minSize;
    boardView.HeightRequest = minSize;
}
```

## Adding polish to the game page

For the most part, our game looks pretty nice on Android, but for iOS, a few things need tweaking. This is because the iOS system does things a little differently and has a different UI structure.

The two things we will be fixing is the "safe areas" on iOS and the intro animation.

### iOS safe areas

If we navigate to our game page on an iPhone X, then we will see that the "back" button is under the status bar and the "current player" label is under the "home button".

We can fix this by using iOS platform specifics. Platform specifics are ways in which we can customize our apps and games for a specific platform. In this case, only iOS has the need to adjust the layout of controls, so we use the iOS platform-specific to set a property that only iOS will look at.

In order to use this property, we will need a new XML namespace in our game page:

```xaml
<ContentPage xmlns:ios="clr-namespace:Xamarin.Forms.PlatformConfiguration.iOSSpecific;assembly=Xamarin.Forms.Core">
```

Once we have the namespace, we can use the `Page.UseSafeArea` attached property to let iOS know that it needs to move the controls:

```xaml
<ContentPage ios:Page.UseSafeArea="true" />
```

<p align="center">
<img width="220" src="images/08-ios-before-safe.png" />
<img width="220" src="images/08-ios-after-safe.png" />
</p>

> You can [read more about safe areas][safe-areas] and [platform specifics][platform-specifics] in the docs.

<!-- TODO: add a bit that prevents the `OnPageSizeChanged` logic from running until after the zoom animation is complete -->

[easings]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/animation/easing
[animations]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/animation/simple
[local-functions]: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/local-functions
[safe-areas]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/platform/ios/page-safe-area-layout
[platform-specifics]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/platform/platform-specifics
[code]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/08-animations
[diff]: https://github.com/mattleibow/TicTacToe-Workshops/compare/steps/07-navigation...steps/08-animations
