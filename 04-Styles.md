In this section we are going to look at costomizing the appearance of the buttons and text. We will not only change colors and shapes, but also look at using different fonts. When creating apps, especially games, we should always try and have a visually pleasing experience. XAML makes this easy to do without having to write complex code.

## Styling the screen

If we were to run the game now, we can see that they are very different. iOS does not have a background color for buttons. Android has a gray default text color.

<p align="center">
<img width="220" src="images/04-initial-android.png" />
<img width="220" src="images/04-initial-ios.png" />
<img width="220" src="images/04-initial-windows.png" />
</p>

### Choosing colors

The first thing we are going to look at is making the buttons appear more beautiful. We need to do this as each platform actually renders them very differently.

This difference is great if we are going for a truly native look and feel. But, for our game, we want to have the buttons to be consistent so the user knows where to tap. Also, because we have so few elements, we are going to be using the buttons and text to add more color and variety to the screen as it is quite dull now.

Another thing that we might want to do is make sure we don't use pure black (#000000) or pure white (#FFFFFF) as those colors are very harsh and take away from the friendly atmosphere of the game. As a result, we want to pick an almost white and almost black for the text/backgrounds.

Based on this information, we can create our color palette:

 * "white" = `#FAFAFA`
 * "black" = `#212121`
 * "primary blue" = `#03A9F4`

Now that we have our colors, we can start styling the controls and page (non-color and non-style information removed):

```xaml
<ContentPage BackgroundColor="#FAFAFA">
    <Label TextColor="#212121" />
    <Button TextColor="#FAFAFA"
            BackgroundColor="#03A9F4"
            CornerRadius="6" />
    <Button TextColor="#FAFAFA"
            BackgroundColor="#03A9F4"
            CornerRadius="6" />
</ContentPage>
```

Running this side-by-side with the original, we can see a big difference:

<p align="center">
<img width="220" src="images/04-before-colors.png" />
<img width="220" src="images/04-after-colors.png" />
</p>

### Creating reusable styles

We have improved the visual aspect of the first page, but we have also added duplicate code.

For example, the buttons are visually the same with regards to `TextColor`, `BackgroundColor`, and `CornerRadius`. Even though these are just three properties for two buttons _now_, we are going to add more buttons later. And, we are also going to change the font. At this rate, every change will have to be made to every button and we will have to copy the style to new buttons.

There is a better way, and this way is using styles. We can create styles anywhere: at the application level, at the page level, at the layout level or for a specific control.

> You can [read more about styles](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/styles/xaml/introduction) in the docs.

Because we are going to have multiple pages, and these button styles are implicit styles, we are going to add them to the `App.xaml` file.

Currently, our `App.Xaml` file is basically empty:

```xaml
<Application xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="TicTacToe.App">
</Application>
```

In order to create a style, we use the `<Style>` and the `<ResourceDictionary>` elements. To set resources for a control or app, we make use of the `Resources` property on that element.

So, to create an empty resource dictionary for the app, we would do this:

```xaml
<Application>
    <Application.Resources>

        <ResourceDictionary>
            <!-- empty dictionary -->
        </ResourceDictionary>

    </Application.Resources>
</Application>
```

> Here, we are using a property element for the `Resources` property of the `<Application>` element.

#### Implicit styles

In this example, we want a implicit style, and this means that it will style _all_ `Button` elements (but not elements that derive from the `Button` type). This is what we want because we don't want to have to tell every button that it needs to use this style.

Because we are going to style our button, we need to have a look at what styles we want to move. Given that we added these properties to the button:

```xaml
<Button TextColor="#FAFAFA"
        BackgroundColor="#03A9F4"
        CornerRadius="6" />
```

We know that we need to recreate these properties in a new `<Style>` (which is a child of `<ResourceDictionary>`):

```xaml
<Style TargetType="Button">
    <Setter Property="TextColor" Value="#FAFAFA" />
    <Setter Property="BackgroundColor" Value="#03A9F4" />
    <Setter Property="CornerRadius" Value="6" />
</Style>
```

All styles need to indicate what type of element they will be used for, and in this case we are styling buttons, so we set the `TargetType` property to `Button` (the element type name).

The actual XAML we write is similar in the sense that we have three "setters", one for each property we want to set, but different in that we do not actually use the value, but rather "store" it in the style.

Now that we have created our button styles, we also want to override the default values for text color size:

```xaml
<Style TargetType="Label">
    <Setter Property="TextColor" Value="#212121" />
    <Setter Property="FontSize" Value="12" />
</Style>
```

That was pretty simple and we now also remove the style properties from the title.

For the page background, we also want to override the default color. We could continue with what we are doing here and create a style for `ContentPage`. This would work, but then we might have to duplicate the style for other page types. For example, we are going to be using a `NavigationPage` or a `TabbedPage` for other screens. To create a style that will style all elements _and_ derived elements, we can set the `ApplyToDerivedTypes` property of the style:

```xaml
<Style TargetType="Page" ApplyToDerivedTypes="True">
    <Setter Property="BackgroundColor" Value="#FAFAFA" />
</Style>
```

This will set the style for our launcher page, and any other pages, regardless of the page type.
