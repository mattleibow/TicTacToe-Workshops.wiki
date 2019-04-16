In this section we will investigate one way in which to use the cloud for our data store, but still have an excellent experience if the app is unavailable to connect to the cloud. This may be the case where there is no connection, the connection drops or there is some other problem that occurs to prevent internet access.

## Creating a local cache database

Because all the data is going to live in the cloud, we don't actually need to have _all_ the data stored locally. In fact, all we need to store is the games that were played while the internet was down.

This means that when games are played, we can add it to the local database, and as soon as they are uploaded, we can remove it from the local database. We also do not want to download all the games from the cloud as this may be a very large amount of data.

> SQLite can handle very large databases, but it is not necessary since we are not actually using the individual items. Also, large databases will be slower to search and take time to sync.

In order to create this local cache database, we are actually going to use the local database that we just created, and make a few small changes to the way it works.

But, because we are changing the database, it will affect the logic for counting the number of games played per board. We will no longer have access to all the games, so we can't do a simple count on the records.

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

## Using the local cache

We now have a table that allows us to cache the number of times a particular board was played. So, every time we play a game, we should increment this number. To do this, we can add a few lines of code in the `AddCompletedGameAsync` method of the local database (after we have added the game to the `CompletedGame` table):

```csharp
var stats = await connection.FindAsync<GameStatistic>(game.Board);

stats = stats ?? new GameStatistic { Board = game.Board };
stats.PlayCount++;

await connection.InsertOrReplaceAsync(stats);
```

Here we first try and find the record that represents the current board using the `FindAsync` method. This method searches the table's primary key column using the value passed in. If we find a match, we update the value and if we don't find a match, we create a new record and update. Then, we update or insert the record.

One last change to make, before adding more methods, is to update the `GetGamePlayCountAsync` method to no longer count the records, but just read the cached value. To do this, we replace the LINQ with `FindAsync`:

```csharp
var result = await connection.FindAsync<GameStatistic>(board);

return result?.PlayCount ?? 0;
```

