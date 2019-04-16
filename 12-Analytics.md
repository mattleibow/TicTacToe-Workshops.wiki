In this section, we are going to look at adding analytics and crash reporting to mobile apps and games. We will then be able to track errors and what the users do to find ways in which to improve the experience.

> You can view the [code][code] and the [diff][diff] for this step on GitHub.

## Adding the analytics SDK

The first thing we need to do is to add a couple of NuGet packages to all the projects in our game. We need to install the following packages into the .NET Standard library and the iOS, Android and Windows apps:

 * [Microsoft.AppCenter.Analytics][analytics-nuget]
 * [Microsoft.AppCenter.Crashes][crashes-nuget]

Once the packages are installed, we can add the startup logic for the SDK to start monitoring our game.

The first thing we do is we go to the `App.xaml.cs` file and in the `OnStart` method, we add the startup code:

```csharp
AppCenter.Start(
    "android=<android-app-secret>;" +
    "ios=<ios-app-secret>;" +
    "uwp=<uwp-app-secret>;",
    typeof(Analytics), typeof(Crashes));
```

We can also do something to help when debugging what is sent and when: we can increase the logging of App Center by setting the `LogLevel` property. This just takes one line of code to do, but we should make sure we only do it for debug builds. And, this should be done before calling the `Start` method:

```csharp
#if DEBUG
AppCenter.LogLevel = LogLevel.Verbose;
#endif
```

> In order for anything to reach the servers, we must make sure the app can connect to the internet. This means that Android has the `android.permission.INTERNET` and `android.permission.ACCESS_NETWORK_STATE` permissions in the manifest. The `Internet (Client)` capability also needs to be enabled for UWP. You can [read more about connectivity][connectivity] in the docs.

The app secrets are located on the `Settings` page. You can then click the three vertical dots in the top right. In the menu that pops up, you can select `Copy app secret`.

> Each app has a unique secret, so be sure to copy them from each app.

<p align="center">
<img src="images/12-copy-app-secrets.gif" />
</p>

That is it! We can now run our game and watch as the data reaches the analytics portal.

<p align="center">
<img src="images/12-start-analytics.gif" />
</p>

> You can [read more about the App Center SDK][appcenter-sdk] in the docs.

## Testing crash and error reporting

Now that our game is sending data to the App Center servers, we can do a little test. If we want to see what happens when an exception is thrown and we do not catch it, we can just throw an exception randomly.

For this test, we are going to throw an exception when we tap the "play" button on the launcher page. In the `OnPlayClicked` method of the `MainPage.xaml.cs` file, add an exception:

```csharp
throw new Exception("Testing! Testing! 1! 2! 3!");
```

When we run our game and tap the "play" button, the game will crash. If we go to the App Center portal, we can see our crash along with some details.

> Keep in mind that the game has to be re-launched in order to actually send the crash to the server. And, it may take a few minutes to appear.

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

> At this point in the game, we don't have anything that should throw any errors. If there is a crash, the automatic crash handling will catch it.

<p align="center">
<img src="images/12-crash-error.gif" />
</p>

> Make sure to remove the exception from the code before continuing.

> You can [read more about crash and error reporting][crashes] in the docs.

## Reporting events

We can also track events that we are interested in. These events can be used to provide information on how the game is actually used so we can improve the game.

We don't have that many events right now, but we will be adding more later. However, we can add two important metrics:

 * How many times the player starts a new game
 * How many times the player leaves a game, and the state of the game that was left

Although the first metric is not as important, it will let us know if there are fewer users starting a new game over time. The second metric is quite important as we will see why players are leaving the game. If a player leaves the game before it starts, it might be because they made a mistake or aren't sure how to play. If they leave when the game is in progress, it might be because they aren't finding the game interesting enough to complete. And if they leave when the game is over, it is because they might want to start again.

Tracking events is actually quite easy, and involves just a single line of code. So, to track a navigation to the game page, we add the `TrackEvent` method to the `OnPlayMethod` of the launcher page

```csharp
Analytics.TrackEvent("Navigate to game page");
```

On the other side, we want to add an event when the player goes back. But, we also want to track the state of the game. We can do this by passing a dictionary to the method. To track this event, we can add it to the `DoGoBack` method of the game page:

```csharp
var properties = new Dictionary<string, string>
{
    { "Game state", ViewModel.State.ToString() },
};
Analytics.TrackEvent("Go back to launcher page", properties);
```

We can now run the game a few times and play a few games. If we leave the game page a couple of times when the game hasn't started or finished, we can see these different events in the portal.

<p align="center">
<img src="images/12-events.gif" />
</p>

> You can [read more about analytics and event tracking](https://docs.microsoft.com/en-us/appcenter/sdk/analytics/xamarin) in the docs.

[analytics-nuget]: https://www.nuget.org/packages/Microsoft.AppCenter.Analytics
[crashes-nuget]: https://www.nuget.org/packages/Microsoft.AppCenter.Crashes
[connectivity]: https://docs.microsoft.com/en-us/xamarin/essentials/connectivity
[appcenter-sdk]: https://docs.microsoft.com/en-us/appcenter/sdk
[crashes]: https://docs.microsoft.com/en-us/appcenter/sdk/crashes/xamarin
[code]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/12-analytics
[diff]: https://github.com/mattleibow/TicTacToe-Workshops/compare/steps/11-completing-the-game...steps/12-analytics
