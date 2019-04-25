In this section we will investigate one way in which to use the cloud for our data store, but still have an excellent experience if the app is unavailable to connect to the cloud. This may be the case where there is no connection, the connection drops or there is some other problem that occurs to prevent internet access.

> You can view the [code][code] and the [diff][diff] for this step on GitHub.

## Creating a local cache database

Because all the data is going to live in the cloud, we don't actually need to have _all_ the data stored locally. In fact, all we need to store is the games that were played while the internet was down.

This means that when games are played, we can add it to the local database, and as soon as they are uploaded, we can remove it from the local database. We also do not want to download all the games from the cloud as this may be a very large amount of data.

> SQLite can handle very large databases, but it is not necessary since we are not actually using the individual items. Also, large databases will be slower to search and take time to sync.

In order to create this local cache database, we are actually going to use the local database that we just created, and make a few small changes to the way it works.

### Adding a cache for the statistics

But, because we are changing the database, it will affect the logic for counting the number of games played per board. We will no longer have access to all the games after the upload is complete, so we can't do a simple count on the records.

As a result, we will add a new table to our local database that will cache the results from the cloud query and completed games. The first thing we need to do is create a new table that will hold this cache:

```csharp
public class GameStatistic
{
    [PrimaryKey]
    public string Board { get; set; }

    public int PlayCount { get; set; }
}
```

Then, we need to make sure this table is also created in the local database constructor after the creation of the `CompletedGame` table:

```csharp
await connection.CreateTableAsync<GameStatistic>();
```

### Using cached statistics

We now have a table that allows us to cache the number of times a particular board was played. So, every time we play a game, we should increment this number. To do this, we can add a few lines of code in the `AddCompletedGameAsync` method of the local database (after we have inserted the game into the `CompletedGame` table):

```csharp
var stats = await connection.FindAsync<GameStatistic>(game.Board);

stats = stats ?? new GameStatistic { Board = game.Board };
stats.PlayCount++;

await connection.InsertOrReplaceAsync(stats);
```

In the above code, we first try and find the record that represents the current board using the `FindAsync` method. This method searches the table's primary key column using the value passed in. If we find a match, we update the value in the object and push it to the table. If we don't find a match, we create a new record and insert it into the table.

One last change to make, before adding more methods, is to update the `GetGamePlayCountAsync` method to no longer count the records, but just read the cached value. To do this, we replace the LINQ with `FindAsync`:

```csharp
var result = await connection.FindAsync<GameStatistic>(board);

return result?.PlayCount ?? 0;
```

### Adding features to support the cache

Now that our game can use the local database as a cache, we have to add support for removing items from the cache. This really is just a single call to the `DeleteAsync` method of the connection:

```csharp
public async Task<bool> RemoveCompletedGameAsync(string id)
{
    try
    {
        await initializedTask;

        await connection.DeleteAsync<CompletedGame>(id);

        return true;
    }
    catch (Exception ex)
    {
        Crashes.TrackError(ex);

        return false;
    }
}
```

> When we create our hybrid, connection-aware database, we will use this method.

The next method we want to add is one to read all the items from the cache so that they can be uploaded. This is just a query to return all items from the `CompletedGame` table:

```csharp
public async Task<CompletedGame[]> GetCompletedGamesAsync()
{
    try
    {
        await initializedTask;

        return await connection.Table<CompletedGame>().ToArrayAsync();
    }
    catch (Exception ex)
    {
        Crashes.TrackError(ex);

        return new CompletedGame[0];
    }
}
```

Finally, the last method we want to add is the ability for the hybrid database to update the stats with the data from the cloud. We have already done something like this before when we updated the stats from the `AddCompletedGameAsync`. But, in this case, we just take the stats from the server and overwrite what we have in the database:

```csharp
public async Task<bool> UpdateGameStatsAsync(GameStatistic stats)
{
    try
    {
        await initializedTask;

        await connection.UpdateAsync(stats);

        return true;
    }
    catch (Exception ex)
    {
        Crashes.TrackError(ex);

        return false;
    }
}
```

## Creating a hybrid, connection-aware database

After all the changes to the local database to support our hybrid database, we can now start with the implementation of that database. It is not a new type of data storage, but rather combines the cloud and local databases.

The first thing we will need is to make sure some NuGets are installed:

 * [Xamarin.Essentials][essentials]

> Xamarin.Essentials typically comes included in the new Xamarin.Forms project templates, but some older versions of Visual Studio do not include it.

Then, we want to create the base structure of this hybrid database. It will instantiate both the cloud and local databases as well as expose the same public APIs as the other databases:

```csharp
public class HybridDatabase
{
    private readonly LocalDatabase localDatabase;
    private readonly CloudDatabase cloudDatabase;

    public HybridDatabase()
    {
        localDatabase = new LocalDatabase();
        cloudDatabase = new CloudDatabase();
    }

    public async Task<bool> AddCompletedGameAsync(CompletedGame game)
    {
        // TODO: add the completed game
    }

    public async Task<int> GetGamePlayCountAsync(string board)
    {
        // TODO: get the game stats
    }
}
```

We can also update the `App.xaml.cs` to use this new hybrid database:

```csharp
// public static LocalDatabase Database { get; } = new LocalDatabase();
public static HybridDatabase Database { get; } = new HybridDatabase();
```

Now that we have the base structure of this hybrid database, we can start implementing the methods. The first thing we want to do is be aware of any changes to the network state. TO do this, we are going to use the `Connectivity` API from Xamarin.Essentials. This involves subscribing to the `ConnectivityChanged` event in the constructor:

```csharp
Connectivity.ConnectivityChanged += OnConnectivityChanged;
```


[essentials]: https://www.nuget.org/packages/Xamarin.Essentials

[code]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/15-offline-sync
[diff]: https://github.com/mattleibow/TicTacToe-Workshops/compare/steps/14-local-data...steps/15-offline-sync
