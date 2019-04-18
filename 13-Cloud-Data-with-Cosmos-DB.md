In this section we will look at saving data from a mobile app in the cloud using Azure Cosmos DB. We will first look at creating the instance in the portal, and then use the SDK to add data to the instance.

> You can view the [code][code] and the [diff][diff] for this step on GitHub.

## Creating an Azure Cosmos DB instance

Azure Cosmos DB is a globally distributed, multi-model database service that supports document, key-value, wide-column, and graph databases. It enables us to build highly responsive and highly available applications worldwide by transparently replicating our data wherever our users are. This means that our users will interact with a replica of the data that is closest to them, providing low latency access and high availability.

> You can [read more about Azure Cosmos DB][cosmos-db] in the docs.

The first thing we want to do is to create an instance of Azure Cosmos DB that we are going to use for our game. This is just a few steps in the Azure portal:

 1. Select `Create a resource` | `Azure Cosmos DB`
 1. On the `Basics` tab, create or select an existing resource group
 1. Enter the desired account name (`tictactoe-workshops`)
 1. Select the nearest or preferred location
 1. Click `Review + create`
 1. Wait for the resources to be created

<p align="center">
<img src="images/13-azure-portal.gif" />
</p>

## Creating the database and collection

Unlike a relational database, Azure Cosmos DB does not use tables and relationships to structure data. In fact, is does not even have any schemas, relationships or indexes. All added data is indexed in order to serve queries quickly.

A typical Azure Cosmos DB will have one or more databases. A database is analogous to a namespace or a group of containers/collections.

Each database will have one or more containers. A container is  the unit of scalability for both provisioned throughput and storage. Because we are using the Core SQL API, our containers are called collections.

Each collection will have any number of items. An item represents a single entity, such as a table row or a collection document. Because we are using the Core SQL API, our items are called documents.

> You can [read more about Azure Cosmos DB databases, containers and items][items] in the docs.

Items are partitioned in containers to scale individual containers in a database to meet the performance needs of our application. We should select a partition that spreads the data out evenly.

We are going to store the state of a completed game which will include the board layout, the winner and the timestamp of the game. Based on this, the best selection for a partition will be the board layout as it has a fairly wide set of values.

> You can [read more about partitioning][partitioning] in the docs.

Although we can create databases and containers using an SDK, for our game, we are just going to create them in the Azure portal.

Because we need to specify a partition for the data, we should have an idea as to what the data will look like so we can enter the correct value. We are going to use data that will look like this:

```json
{
    "Id": "d2457f46-4b78-4be3-a566-a0eda713e724",
    "Board": "XXOOXOXOX",
    "Winner": "X",
    "Timestamp": "2019-04-06T22:28:57.509633+00:00",
}
```

In order to use the board as the partition, we will specify the "path" to that property, which will be:

```
/Board
```

To actually create the database and collection, we can just follow a few steps in the azure portal:

 1. On the `Overview` page, click `Add Collection`
 1. In the pane that appears, enter the database name (`games`) and collection name (`completed-games`)
 1. Enter the desired partition (`/Board`)
 1. Click `OK`

<p align="center">
<img src="images/13-azure-collections.gif" />
</p>

## Using the Azure Cosmos DB SDK

Now that we have an account, database and collection, we can start writing code to add and read data in the collection.

The first thing we need to do is install the Azure Cosmos DB SDK NuGet package:

 * [Microsoft.Azure.DocumentDB.Core][docdb-nuget]

> In order communicate with the servers, we must make sure the app can connect to the internet. This means that Android has the `android.permission.INTERNET` and `android.permission.ACCESS_NETWORK_STATE` permissions in the manifest. The `Internet (Client)` capability also needs to be enabled for UWP. You can [read more about connectivity][connectivity] in the docs.

### Creating the data type

Once the NuGet is installed, we can start by creating a new class that we will use to represent the data in the cloud:

```csharp
public class CompletedGame
{
    public string Id { get; set; }

    public string Board { get; set; }

    public string Winner { get; set; }

    public DateTimeOffset Timestamp { get; set; }
}
```

We want to save the `Board` and `Winner` as strings, but they exist in our app as the `Player` type. To help us create a correct instance, we can add some helper methods to the class:

```csharp
public static CompletedGame Create(Player[] board, Player winner) =>
    new CompletedGame
    {
        Id = Guid.NewGuid().ToString(),
        Board = string.Concat(board.Select(GetPlayerRepresentation)),
        Winner = GetPlayerRepresentation(winner),
        Timestamp = DateTimeOffset.UtcNow,
    };

private static string GetPlayerRepresentation(Player player) =>
    player.HasFlag(Player.X) ? "X" :
    player.HasFlag(Player.O) ? "O" :
    "-";
}
```

The `Create` method takes a board and a winner and creates a new instance of `CompletedGame`. It converts the `Player` into either an "X", "O" or "-" depending on the value. It also sets the ID and timestamp so we can use this data later on.

### Creating the API to talk to the SDK

The next step in integrating the Azure Cosmos DB SDK is to write some logic that will push data to the cloud.

When we are working with the SDK we will need the endpoint UEI and the API key. The URI is typically in the form `https://<account-name>.documents.azure.com:443/` We can find this on the `Overview` page or the `Keys` page. The API key is found on the `Keys` page.

<p align="center">
<img src="images/13-azure-keys.gif" />
</p>

Once we have copied the endpoint and key, we can create a new class that will serve as the interface between our app and the cloud. We can then create some constants to hold these values, along with two more to hold the name of the database and the collection.

```csharp
public class CloudDatabase
{
    private const string EndpointUri = "<entrypoint-uri>";
    private const string AuthKey = "<api-key>";

    private const string DatabaseName = "games";
    private const string CollectionName = "completed-games";
}
```

What we need to do next is initialize the client that will communicate with Azure. The initialization might take about two to three seconds, so we don't want to block the UI when we instantiate it. To avoid any negative user experiences, we can instantiate the `DocumentClient` on a background thread.

To run on a background thread, we can instantiate the client using `Task.Run` and capture the returned `Task`. Then, when we want to actually use the client, we can just await the task.

> A task supports being awaited multiple times. If it is still running, then all the awaiters will wait. If it is completed, then it returns immediately.

```csharp
private readonly Task initializedTask;

private DocumentClient client;
private Uri collection;

public CloudDatabase()
{
    initializedTask = Task.Run(() =>
    {
        client = new DocumentClient(new Uri(EndpointUri), AuthKey);
        collection = UriFactory.CreateDocumentCollectionUri(DatabaseName, CollectionName);
    });
}
```

#### Pushing data to the cloud

The first thing that we want to do is track all the completed games. This is very easy to do and we are going to create a new method on the database class to do it.

We are going to create a method that takes a `CompletedGame` object, and returns a `Task<bool>` to indicate if the operation was a success or not. We need to first await the initialization task, then upload the data and then return. If there are any exceptions, we need to catch them and log them to App Center:

```csharp
public async Task<bool> AddCompletedGameAsync(CompletedGame game)
{
    try
    {
        await initializedTask;

        await client.CreateDocumentAsync(collection, game);

        return true;
    }
    catch (Exception ex)
    {
        Crashes.TrackError(ex);

        return false;
    }
}
```

To make use of this new API, we go to the `App.xaml.cs` file and add a new static property. This property will hold the current database object so that view model can use it:

```csharp
public static CloudDatabase Database { get; } = new CloudDatabase();
```

> The constructor will trigger the initialization logic, and hopefully by the time the game is over, it is done and there are no delays when communicating with the server.

In the `OnMakeMove` method, when a game is over and after triggering all the property updates, we can then upload the game to the cloud:

```csharp
var game = CompletedGame.Create(Board, Winner);
await App.Database.AddCompletedGameAsync(game);
```

If we go back to the Azure portal, and navigate to our Azure Cosmos DB database, we will be able to see the games being added.

#### Requesting data from the cloud

Now that we have data in the cloud, we can request the information that we need. On the endgame screen, we will show the number of times a particular board was played around the world. For this to happen, we can just use `CreateDocumentQuery` and LINQ to request data. So, in the `CloudDatabase` type, we can add another method:

```csharp
public async Task<int> GetGamePlayCountAsync(string board)
{
    try
    {
        await initializedTask;

        var result = await client.CreateDocumentQuery<CompletedGame>(collection)
            .Where(g => g.Board == board)
            .CountAsync();

        return result;
    }
    catch (Exception ex)
    {
        Crashes.TrackError(ex);

        return -1;
    }
}
```

Just like with the `AddCompletedGameAsync` method, we first await the result of the initialization task and then request the data - making sure to report any errors.

In order to use this in our view model, we will first add a new property, named `BoardPlayCount`, that will hold this value:

```csharp
private int boardPlayCount;

public int BoardPlayCount
{
    get { return boardPlayCount; }
    set
    {
        boardPlayCount = value;
        OnPropertyChanged();
    }
}
```

Then, just after we push our data to the cloud, we can use our new method to request the data and store it in our view model:

```csharp
BoardPlayCount = await App.Database.GetGamePlayCountAsync(game.Board);
```

So, after all this, our `OnMakeMove` method in the view model should be something like this:

```csharp
private async void OnMakeMove(string indexString)
{
    // ... various checks ...

    // ... update board ...

    var possible = DetectGameOver();
    if (possible != null)
    {
        // ... update winner and board properties ...

        var game = CompletedGame.Create(Board, Winner);

        await App.Database.AddCompletedGameAsync(game);

        BoardPlayCount = await App.Database.GetGamePlayCountAsync(game.Board);
    }
    else
    {
        // ... continue ...
    }
}
```

If we are to run the game now, we will see that the games are being uploaded to the cloud, but there will be no indication of this from the app. This is because we have not yet created the final endgame popover.

### Creating the endgame popover

Creating the popover screen is fairly straight forward as we just add a new XAML element that is initially hidden and fade it in when the game is over.

#### Creating the popover XAML

We can make a more complex animation that fades in a white background, and then uses a zoom/scale animation to bring in the content. Because the `BoardPlayCount` value only comes in later, we must make sure that we do not show that text until the value has been retrieved from the cloud.

The first thing we need to do is create the popover in the XAML. This popover will go at the end of the page, after the board, buttons and "current player" label, but inside the `<Grid>` element:

```XAML
<Grid x:Name="endgamePopup"
      IsVisible="False" d:IsVisible="True">

    <Grid x:Name="endgamePopupBackground"
          BackgroundColor="{StaticResource AlmostWhite}"
          Opacity="0" d:Opacity="0.95" />

    <StackLayout x:Name="endgamePopupContents"
                 Padding="0" Spacing="20"
                 Scale="0" d:Scale="1"
                 HorizontalOptions="Center"
                 VerticalOptions="Center">

        <Label Text="Game Over!" FontSize="20"
               HorizontalTextAlignment="Center" />
        <Label d:Text="Nobody" FontSize="80"
               TextColor="{StaticResource DefaultRed}"
               Text="{Binding Winner}"
               Style="{StaticResource FancyFontLabelStyle}"
               HorizontalTextAlignment="Center" />
        <Label Text="Won!" FontSize="60"
               Style="{StaticResource FancyFontLabelStyle}"
               Margin="0,-30,0,0"
               HorizontalTextAlignment="Center" />

        <Label x:Name="endgamePopupStats"
               Opacity="0" d:Opacity="1"
               Text="{Binding BoardPlayCount, StringFormat='This board has been played {0} times around the world!'}"
               d:Text="This board has been played 0 times around the world!"
               FontSize="20" Margin="20,0"
               HorizontalTextAlignment="Center" />

        <Button Text="PLAY AGAIN" Clicked="OnPlayAgainClicked"
                WidthRequest="120" HeightRequest="40"
                HorizontalOptions="Center" />
        <Button Text="BACK" Clicked="OnBackClicked"
                WidthRequest="120" HeightRequest="40"
                HorizontalOptions="Center" />

    </StackLayout>
</Grid>
```

If we are to step through this XAML, we can see that we have a grid named `endgamePopup` which will host everything to do with the popover. It is named because we need to be able to animate it in at the end of a game. It is initially invisible as we only show it at the end of a game.

The first element of the grid is another grid named `endgamePopupBackground`. This child grid is is set to have no opacity, and white. It will form a background for the popover that fades in. We use a separate grid so that we can fade the background, but never the actual content.

The next child is named `endgamePopupContents` and forms the contents of the popover. It holds a few labels and buttons. The labels contain styled text, one of which is data bund to the `Winner` property of the view model. This particular label will be used to show the winner on the screen.

There is another label that is named `endgamePopupStats` which is data bound to `BoardPlayCount` and formated using the `StringFormat` property on the `Binding` markup extension. This property is initially has no opacity as we will fade it in once we have a value from the server.

Finally, we have two buttons, the first one starts a new game and has a new handler, `OnPlayAgainClicked`, for the `Clicked` event. The second will take us back to the launcher page by attaching the existing `OnBackClicked` handler to its `Clicked` event.

#### Handling the view model changes and page events

In order to respond to events from the view model in the page, we can subscribe to the `PropertyChanged` event of the view model in the XAML:

```xaml
<local:GameViewModel PropertyChanged="OnViewModelPropertyChanged" />
```

Then, in the codebehind, we can add the new `OnViewModelPropertyChanged` handler that process the `PropertyName` property of the incoming `PropertyChangedEventArgs`:

```csharp
private void OnViewModelPropertyChanged(object sender, PropertyChangedEventArgs e)
{
    if (e.PropertyName == nameof(GameViewModel.State))
    {
        // when the game is over, show the endgame popup
        if (ViewModel.State == GameState.GameOver)
        {
            endgamePopup.IsVisible = true;
            endgamePopupBackground.FadeTo(0.95);
            endgamePopupContents.ScaleTo(1);
        }
    }
    else if (e.PropertyName == nameof(GameViewModel.BoardPlayCount))
    {
        // when the stats are loaded, show the stats
        endgamePopupStats.FadeTo(1);
    }
}
```

> The single `OnViewModelPropertyChanged` event handler will process all the changes that the view model makes, so we need to first make sure that the event is from the expected property. This is done by checking the `PropertyName` property of the event args.

Finally, we create the new `OnPlayAgainClicked` event handler for the "play again" button. This method first logs an event that the user requested a new game, and then resets the animations. Once the animation is done, it will create a new instance of the `GameViewModel` and set it to the `BindingContext`.

```csharp
private async void OnPlayAgainClicked(object sender, EventArgs e)
{
    Analytics.TrackEvent("Play again");

    // first, fade out the entire popup
    await endgamePopup.FadeTo(0);

    // then, reset all the animations to their initial values
    endgamePopup.IsVisible = false;
    endgamePopup.Opacity = 1;
    endgamePopupBackground.Opacity = 0;
    endgamePopupContents.Scale = 0;
    endgamePopupStats.Opacity = 0;

    // finally, create a clean view model
    BindingContext = new GameViewModel();
    ViewModel.PropertyChanged += OnViewModelPropertyChanged;
}
```

> Instead of resetting all the state in the view model, we can just create a new instance.

If we are to run the game now, we will see that we can play a game, and the endgame popover will appear. After a couple of seconds, the stats label will appear with the number of times this board has appeared around the world:

<p align="center">
<img width="220" src="images/13-endgame-screen.gif" />
</p>

[cosmos-db]: https://docs.microsoft.com/en-us/azure/cosmos-db
[items]: https://docs.microsoft.com/en-us/azure/cosmos-db/databases-containers-items
[partitioning]: https://docs.microsoft.com/en-us/azure/cosmos-db/partitioning-overview
[docdb-nuget]: https://www.nuget.org/packages/Microsoft.Azure.DocumentDB.Core
[connectivity]: https://docs.microsoft.com/en-us/xamarin/essentials/connectivity
[code]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/13-cloud-data
[diff]: https://github.com/mattleibow/TicTacToe-Workshops/compare/steps/12-analytics...steps/13-cloud-data
