This next section is getting to know some of the basics of Xamarin.Forms and creating an actual app that will run on a device that does something other than just sit there. It shows how to add controls, hook up events and do basic navigation.

### Creating the first page

For the very first page, we don't actually need to create it as there is already the default template page. But, we still need to customize it for the launch screen.

Just like with WPF and UWP, Xamarin.Forms uses XAML to construct screens. This is not required as screens can also be built using code, but it is faster and easier to use XAML. And, we get the ability to have a preview as we work.

For the first screen, we want to create a simple screen with a title and two buttons. One to start a game and the other to see stats and scores.

#### The empty page

To start off, delete all the elements in the file except the root element of `<ContentPage>`. It should look likde this:

```xaml
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:TicTacToe"
             x:Class="TicTacToe.MainPage">
</ContentPage>
```

There are 3 main parts to this:

 1. The `<ContentPage>` elements to indicate we want a new page that can host some kind of content
 2. The 3 `xmlns` attributes to let the XAML engine, which is an XML engine, understand the actual code
 3. The `x:Class` attribute to let the XAML know what C# type this XAML represents


#### The first few controls

Before we add any controls, we need to decide on some layout logic. There are a few, `Grid`, `StackLayout`, `FlexLayout` or `RelativeLayout`. You can [read more in the docs](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/controls/layouts).

For our app, the launch screen is very simple as we are basically going to have just three controls. These controls are going to be in a vertical stack, with a bit of padding between each control. As a result, the best option for this screen will be to use a `StackLayout` that is centered on the screen.


<details>
<summary>
Click the image to show code.<br />
<img width="250" max-width="40%" src="images/01-main-screen.png" />
</summary>
<p>

```xaml
<StackLayout Padding="20" Spacing="10"
             VerticalOptions="Center"
             HorizontalOptions="Center">

    <Label Text="Tic Tac Toe" FontSize="60"
           VerticalOptions="End"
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

</p>
</details>

