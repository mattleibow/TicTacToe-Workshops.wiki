In this section, we are going to look at adding analytics and crash reporting to mobile apps and games. We will then be able to track errors and what the users do to find ways in which to improve the experience.

## Adding the analytics SDK

The first thing we need to do is to add a couple of NuGet packages to all the projects in our game. We need to install the following packages into the .NET Standard library and the iOS, Android and Windows apps:

 * Microsoft.AppCenter.Analytics
 * Microsoft.AppCenter.Crashes

Once the packages are installed, we can add the startup logic for the SDK to start monitoring our game.

The first thing we do is we go to the `App.xaml.cs` file and in the `OnStart` method, we add the startup code:

```csharp
AppCenter.Start(
    "android=<android-app-secret>;" +
    "ios=<ios-app-secret>;" +
    "uwp=<uwp-app-secret>;",
    typeof(Analytics), typeof(Crashes));
```

The app secrets are located on the "Settings" page. You can then click the three vertical dots in the top right. In the menu that pops up, you can select "Copy app secret". Each app has a unique secret.

<p align="center">
<img src="images/12-copy-app-secrets.gif" />
</p>

That is it! We can now run our game and watch as the data reaches the analytics portal.

> You can [read more about the App Center SDK](https://docs.microsoft.com/en-us/appcenter/sdk) in the docs.

## Testing crash and error reporting

Now that our game is sending data to the App Center servers, we can do a little test. If we want to see what happens when an exception is thrown and we do not catch it, we can just throw an exception randomly.

For this test, we are going to throw an exception when we tap the "play" button on the launcher page. In the `OnPlayClicked` method of the `MainPage.xaml.cs` file, add an exception:

```csharp
throw new Exception("Testing! Testing! 1! 2! 3!");
```

When we run our game and tap the "play" button, the app will crash. If we go to the App Center portal, we can see our crash along with some details.

> Keep in mind that the app has to be re-launched in order to actually send the crash to the server. And, it may take a few minutes to appear.

We can also test error reporting. This is when we catch the exception and then log it on the server. To do this, we can wrap the exception in a try/catch block and send it to the server with `Crashes.TrackError` method:

```csharp
try
{
    throw new Exception("Testing! Testing! 1! 2! 3!");
}
catch (Exception ex)
{
    var properties = new Dictionary<string, string>
    {
        { "Comment", "This crash was expected." }
    };
    Crashes.TrackError(ex, properties);
}
```

> Most error and event tracking methods support up to twenty optional properties.

If we head to the portal, we can see our crash and our error that we sent.

<p align="center">
<img src="images/12-crash-error.gif" />
</p>

> Make sure to remove the exception from the code before continuing.

## Reporting events

<p align="center">
<img src="images/12-start-analytics.gif" />
</p>
