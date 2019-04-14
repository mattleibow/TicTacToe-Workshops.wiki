In this section we are going to add a custom font to the game to make things look even better. In the last section we changed colors and shapes, now we are going to do the final step and add a new font.

> You can view the [code][code] and the [diff][diff] for this step on GitHub.

## Adding fonts to the project

Before we can write with a custom font, we need to find one. I found a nice chalk-looking font on [fontsquirrel.com called Eraser][font].

We have to add the font to each platform project (Android, iOS, Windows) because the .NET Standard project doesn't actually load the font at runtime, the apps do.

With my font named `EraserRegular.ttf`, I add it to each platform project:

 * **Android**  
   1. Add the file to the `Assets` folder.
   1. Set the build action to `AndroidAsset`
 * **iOS**  
   1. Add the file to the `Resources` folder.
   1. Set the build action to `BundleResource`
   1. Add the font to the `Info.plist` file under the `Fonts provided by application` key (`UIAppFonts`).
 * **Windows**  
   1. Add the file to the project, such as in a `Fonts` folder.
   1. Set the build action to `Content`

## Consuming the custom font

When setting the font family for a control, we will use a different value depending on the platform.

 * **Android**  
   Refer to the font by it's file name then font name:  
   `EraserRegular.ttf#Eraser`
 * **iOS**  
   Refer to the font by it's font name:  
   `Eraser`
 * **Windows**  
   Refer to the font by it's file name then font name:  
   `Assets\Fonts\EraserRegular.ttf#Eraser`

The Xamarin.Forms XAML can also handle this type of scenario. Typical XAML platforms, such as WPF and UWP, only run on a single platform, so they don't need this feature. Because we are going cross-platform, we can make use of different ways to achieve different values in XAML.

> You can [read more about custom fonts][custom-fonts] in the docs.

Regardless of the way in which we consume the font, we do have to keep in mind that different fonts have different sized characters - even if the font size is the same.

> For our game, I had to drop the font size a bit as well (to 48) as remove the bold. This font has larger characters than the default, and only supports "regular" text.

### Using the `<OnPlatform>` element

This is the most verbose form of selecting a different value, but is the most powerful.

```xaml
<OnPlatform x:TypeArguments="x:String">
    <On Platform="Android" Value="EraserRegular.ttf#Eraser" />
    <On Platform="iOS" Value="Eraser" />
    <On Platform="UWP" Value="Assets\Fonts\EraserRegular.ttf#Eraser" />
</OnPlatform>
```

We can use this as a single value to both control properties as well as style setters:

```xaml
<Style x:Key="FancyFontLabelStyle" TargetType="Label">
    <Setter Property="FontFamily">
        <Setter.Value>
            <OnPlatform x:TypeArguments="x:String">
                <On Platform="Android" Value="EraserRegular.ttf#Eraser" />
                <On Platform="iOS" Value="Eraser" />
                <On Platform="UWP" Value="Assets\Fonts\EraserRegular.ttf#Eraser" />
            </OnPlatform>
        </Setter.Value>
    </Setter>
</Style>
```

### Using the `OnPlatform` markup extension

There is also a markup extension that allows us to write this same logic, but as a single line. This is much less XAML, and is useful for simple values - such as a string for a font family or font size:

```xaml
<Setter Property="FontFamily" Value="{OnPlatform
    Android='EraserRegular.ttf#Eraser',
    iOS='Eraser',
    UWP='Assets\Fonts\EraserRegular.ttf#Eraser'}" />
```

### Using a separate resource

Although this is not technically a _new_ way to do something, it separates the "on platform" from the usage. This allows us to re-use the value without having to duplicate the whole string/element.

To do this, we create a new resource entry for the font family value, and then reference it whenever we need to access the font. For example, we are going to re-use the same font for both buttons and the title.

```xaml
<OnPlatform x:Key="FancyFontFamily" x:TypeArguments="x:String">
    <On Platform="Android" Value="EraserRegular.ttf#Eraser" />
    <On Platform="iOS" Value="Eraser" />
    <On Platform="UWP" Value="Assets\Fonts\EraserRegular.ttf#Eraser" />
</OnPlatform>

<Style TargetType="Button">
    <Setter Property="FontFamily"
            Value="{StaticResource FancyFontFamily}" />
</Style>

<Style x:Key="FancyFontLabelStyle" TargetType="Label">
    <Setter Property="FontFamily"
            Value="{StaticResource FancyFontFamily}" />
</Style>
```

<p align="center">
<img width="220" src="images/05-fonts-android.png" />
<img width="220" src="images/05-fonts-ios.png" />
<img width="220" src="images/05-fonts-windows.png" />
</p>

[font]: https://www.fontsquirrel.com/fonts/Eraser
[custom-fonts]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/text/fonts#use-a-custom-font
[code]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/05-custom-fonts
[diff]: https://github.com/mattleibow/TicTacToe-Workshops/compare/steps/04-styles...steps/05-custom-fonts
