This next section is getting to know some of the basics of Xamarin.Forms and creating an actual app that will run on a device that does something other than just sit there. It shows how to add controls, hook up events and do basic navigation.

> You can view the [code][code] and the [diff][diff] for this step on GitHub.

## Creating the first page

For the very first page, we don't actually need to create it as there is already the default template page. But, we still need to customize it for the launch page.

Just like with WPF and UWP, Xamarin.Forms uses XAML to construct pages. This is not required as pages can also be built using code, but it is faster and easier to use XAML. And, we get the ability to have a preview as we work.

For the first page, we want to create a simple page with a title and two buttons. One to start a game and the other to see stats and scores.

> You can [read more about creating UIs in the docs][ui-docs]. There is also [information about XAML][xaml-docs]. All the [documentation for Xamarin.Forms is can be found here][forms-docs].

### The empty page

XAML files are typically named `PageName.xaml` and the code behind for that file is named `PageName.xaml.cs`. So, in the case of our app, we want to open the `MainPage.xaml` file.

To start off, delete all the elements in the file except the root element of `<ContentPage>`. It should look like this:

```xaml
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:TicTacToe"
             x:Class="TicTacToe.MainPage">
</ContentPage>
```

There are 3 main parts to this:

 1. The `<ContentPage>` element indicates we want a new page that can host some kind of content
 2. The 3 `xmlns` attribute lets the XAML engine, which is an XML engine, understand the actual content of the file
 3. The `x:Class` attribute lets the XAML know what C# type this XAML represents

### The first few controls

Before we add any controls, we need to decide on some layout logic. There are a few, `Grid`, `StackLayout`, `FlexLayout` or `RelativeLayout`.

> You can [read more about layouts in the docs][layout-docs].

For our game, the launch page is very simple as we are basically going to have just three controls. These controls are going to be in a vertical stack, with a bit of padding between each control. As a result, the best option for this page will be to use a `StackLayout` that is centered on the page.

<p align="center">
<img width="220" src="images/02-main-page.png" />
</p>

```xaml
<StackLayout Padding="20" Spacing="10"
             VerticalOptions="Center"
             HorizontalOptions="Center">

    <Label Text="Tic Tac Toe" FontSize="60"
           HorizontalOptions="Center"
           Margin="0,0,0,10" />

    <Button Text="PLAY" FontSize="30"
            WidthRequest="160" HeightRequest="80"
            HorizontalOptions="Center" />

    <Button Text="SCORES" FontSize="20"
            WidthRequest="120" HeightRequest="60"
            HorizontalOptions="Center" />

</StackLayout>
```

Let's go through the code and break it down.

Just like with XAML elements, a UI is a hierarchical system. This means, that container views and child views are represented by nesting the XAML elements.

In this example, we have one container `<StackLayout>` element with three children: `<Label>`, `<Button>` and `<Button>`. So, let's go through all the everything.

The first element is the `<StackLayout>`. This tells the app to draw all the children in a list or stack. We have specified a `Padding` of 20, which means that we want the controls to have 20 pixels of space from the outside edges. The `Spacing` of 20 also works with spaces, but this is the space between each child control. Finally, the `VerticalOptions` and `HorizontalOptions` request that the entire set of controls be centered on the page both horizontally as well as vertically.

The next control is the `<Label>` which represents plain text on the page (which is set via the `Text` property). We have specified a `FontSize` of 60. This means that the text height will be 60 pixels. We have also used `HorizontalOptions` to request that the text be centered horizontally. The last property is the `Margin` which controls additional spacing between this control and the surrounding ones. A value of `0,0,0,10` means that we want to add additional spacing of 0 pixels to the left, 0 pixels to the top, 0 pixels to the right, but 10 pixels to the bottom. This effectively a bit more spacing between this label and the next button.

The last two controls are the `<Button>`s. They both have the same properties, but with slightly different values. The `Text` property describes the contents of the button, and uses the `FontSize` to control the size of the text. There is also the `HorizontalOptions` that centers the button. The `WidthRequest` property specifies the width of the button in pixels. This allows us to directly control the size of the button. Similarly, the `HeightRequest` property controls the height of the button.

And that is basically it for creating pages in XAML. For more complex pages, all we do is use more controls as well different layouts.

### Complex property values

In our simple page that we are building, we have only a few properties with a few simple values. Take, for example, the `<Label>` with the `Text` property:

```xaml
<Label Text="Tic Tac Toe" />
```

The value is a simple string and can be placed inline with the attribute. However, this may not always be the case. Some values are more complex and require their own attributes or even their own children. To do this, there is another way to set properties in XAML with an expanded notation called a property element:

```xaml
<Label>
    <Label.Text>
        Tic Tac Toe
    </Label.Text>
</Label>
```

These two chunks of XAML produce the exact same result. The reason we need this second way to set properties is because we will use them for templates, dictionaries, and other non-string values.

> You can [read more about this form of writing properties in the docs][props-docs].

[ui-docs]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface
[xaml-docs]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/
[forms-docs]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/
[layout-docs]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/controls/layouts
[props-docs]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/xaml/xaml-basics/essential-xaml-syntax
[code]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/02-first-page
[diff]: https://github.com/mattleibow/TicTacToe-Workshops/compare/steps/01-preparation...steps/02-first-page
