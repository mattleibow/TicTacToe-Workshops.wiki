In this section we will put the finishing touches in the game. This involves making some adjustments to enable the view model to detect when the game is over and show a winner. In addition, we will make a few tweaks to make the experience a little better.

> You can view the [code][code] and the [diff][diff] for this step on GitHub.

## Adding endgame detection

The game of tic-tac-toe is really only fun when it is possible to win or loose. So far, we have been able to take turns playing, but that is about it.

To add the logic to detect when a game is over, we need to first create a method that will look at the board and detect a win or a tie. This is quite simple to do as there are only a few ways to win:

 1. Three possible vertical lines
 1. Three possible horizontal lines
 1. Two possible diagonal lines

And, if we write some "smart" code, we can reduce the horizontal and vertical lines into a single loop for each. We don't have to brute-force the checks.

Our method is going to be a simple one on the view model that returns a nullable `Player`. The result will either be `X` or `O` for a winner, `Nobody` for a tie, or `null` when the game is still in progress:

```csharp
private Player? DetectGameOver()
{
    return null;
}
```

> You can [read more about nullable types][nullable-docs] in the docs.

We are going to implement this method in a way such that it will return as soon as it finds a winner. This way, we can do a check and if it fails, then we automatically fall through to the next check. This will reduce nesting and more complex checks as we get further.

Because our checks are typically going to be checking a "line" on the board (either vertically, horizontally or diagonally), we can write a tiny little method to do this type of check:

```csharp
Player CheckLine(int a, int b, int c)
{
    if (Board[a] == Board[b] && Board[a] == Board[c])
        return Board[a];

    return Player.Nobody;
}
```

> Because the `CheckLine` method is so small and is very specific, we make this a nested or local method. It will also keep the main API surface clean. You can read [more about local methods][local-functions] in the docs.

The first real check we do is for the vertical lines, of which there are really three. So, we create a loop in the `OnMakeMove` method:

```csharp
// check vertical for winner
for (var i = 0; i < 3; i++)
{
    var vertWin = CheckLine(i, i + 3, i + 6);
    if (vertWin != Player.Nobody)
        return vertWin;
}
```

The horizontal checks are very similar, except that we increment by three:

```csharp
// check horizontal for winner
for (var i = 0; i < 9; i += 3)
{
    var horizWin = CheckLine(i, i + 1, i + 2);
    if (horizWin != Player.Nobody)
        return horizWin;
}
```

The next two checks are for the diagonals:

```csharp
// check top-left to bottom-right for winner
var diag1Win = CheckLine(0, 4, 8);
if (diag1Win != Player.Nobody)
    return diag1Win;

// check top-right to bottom-left for winner
var diag2Win = CheckLine(2, 4, 6);
if (diag2Win != Player.Nobody)
    return diag2Win;
```

The final check before we return `null` is to make sure that it is not a tie. If there are no winners, and there are no open spaces, then it is a tie:

```csharp
// check tie
if (Board.All(p => p != Player.Nobody))
    return Player.Nobody;
```

### Integrating the endgame detection with the board

We now have the single method that we can use to detect when the game is over. To integrate this will the board, we need to make a few small changes to the `OnMakeMove` method of the view model.

Our current implementation of `OnMakeMove` checks the incoming index, updates the board and then switches the player. What we want to do is replace the player switch with more "complex" logic.

This new logic will check the board for a win or tie, and if there is one, end the game. Otherwise, it will switch the players and continue as normal. We also want to update the current player with `Nobody` when the game is over:

```csharp
var possible = DetectGameOver();
if (possible != null)
{
    // there was a winner or a tie
    Winner = possible.Value;
    State = GameState.GameOver;
    CurrentPlayer = Player.Nobody;
}
else
{
    // we are still going
    CurrentPlayer = CurrentPlayer == Player.X
        ? Player.O
        : Player.X;
}
```

If we play the game now, we can see that as soon as there is a winner or tie, the current player switches to "Nobody" at the bottom of the page.

<p align="center">
<img width="220" src="images/11-first-win.gif" />
<img width="220" src="images/11-first-draw.gif" />
</p>

## Using endgame detection to improve experience

Now that our game can detect when a game is over, we can use this feature to improve other areas of the game. Because we have more information about the state of the game, we can make better choices.

### Improving the "go back" experience

You may have noticed that every time you want to go back to the launcher page, you have to deal with a popup. This is getting annoying, isn't it.

Well, now we are going to do something about this. In a typical system, we want to make sure that the player does not lose any progress. But, we only really need to do this if the player has made some progress. We also don't need a popup if the player is finished the game.

The first thing we are going to do is to update the logic in the `OnMakeMove` method of the view model. What we want to do now is if the game is not over, then we should mark it is in progress. This means that until the player makes the first move, the game is not started.

As soon as a move is made, then we transition to an in progress game. And, when we detect an endgame, we move to the game over state:

```csharp
var possible = DetectGameOver();
if (possible != null)
{
    State = GameState.GameOver;
    // ...
}
else
{
    State = GameState.InProgress;
    // ...
}
```

Now that we have this logic in place, we can go to the code behind of the game page `GamePage.xaml.cs` to add the checks before showing the confirmation popup.

The first ting we need is the view model from the page. We know that we previously set the `BindingContext` of the page in the XAML:

```xaml
<ContentPage.BindingContext>
    <local:GameViewModel />
</ContentPage.BindingContext>
```

This means that we can also access the value in the code behind by using that same property. As this property has a type of `object`, we can add a new private property to the page, in the code behind, to make access to it easier:

```csharp
private GameViewModel ViewModel => BindingContext as GameViewModel;
```

Finally, we can go to the `DoGoBack` method and update it to first check the game state before showing the confirmation popup.

```csharp
var inProgress = ViewModel.State == GameState.InProgress;

if (!inProgress || await DisplayAlert(...))
{
    await Navigation.PopAsync();
}
```

If we run the game now, we can see that the popup only shows if the game has started, but not yet over.

<p align="center">
<img width="220" src="images/11-update-popup.gif" />
</p>

### Improving the board to show the winning moves

One of the last few things to improve in our game is to show everyone which squares make up the winning row, column or diagonal. This is fairly easy to do as we can just modify the endgame detection function to additionally return the winning positions.

In order to display this information, we need a way for each square to show the current player as well as if it is part of a winning line. We could create a new type with multiple properties, but we could also go the simple way and make use of the numeration that we already have.

Currently, the enumeration is basically a single value constant. But, we can convert this into a flags enumeration. This means that the value could be none, one or more values. This is easy to do as we just need to adjust the values so they don't overlap:

```csharp
[Flags]
public enum Player
{
    Nobody = 0,
    X = 1 << 0,
    O = 1 << 1,
    IsWinner = 1 << 2
}
```

We also need to update the `PlayerConverter` to no longer check for exact matches, but whether the square contains a particular flag value using the `HasFlag` method:

```csharp
public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
{
    var player = (Player)value;

    if (player.HasFlag(Player.X))
        return "X";

    if (player.HasFlag(Player.O))
        return "O";

    return string.Empty;
}
```

At this point, nothing has changed in the app that we will notice. But, now we start to implement the logic to return the winning positions. We first need to update the `CheckLine` method in the view model to return a tuple containing the original returned value and an array of the winning positions.

Tuples are lightweight types that we can use to pass multiple, related values around as a single value. In this particular case, we are creating a value that will hold the value of the winning player and the winning positions:

> You can [read more about tuples][tuples] in the docs.

```csharp
(Player Winner, int[] Positions) CheckLine(int a, int b, int c)
{
    if (Board[a] == Board[b] && Board[a] == Board[c])
        return (Board[a], new[] { a, b, c });

    return (Player.Nobody, new int[0]);
}
```

Now that we are returning a new type of value, we have to also update the `DetectGameOver` to also return a tuple, but in this case it is a nullable tuple. And, we will also hav to change the various checks to use the `Winner` field of the tuple value instead of the value directly:

```csharp
private (Player Winner, int[] Positions)? DetectGameOver()
{
    // check vertical for winner
    for (var i = 0; i < 3; i++)
    {
        var vertWin = CheckLine(i, i + 3, i + 6);
        if (vertWin.Winner != Player.Nobody)
            return vertWin;
    }

    // check horizontal for winner
    for (var i = 0; i < 9; i += 3)
    {
        var horizWin = CheckLine(i, i + 1, i + 2);
        if (horizWin.Winner != Player.Nobody)
            return horizWin;
    }

    // check top-left to bottom-right for winner
    var diag1Win = CheckLine(0, 4, 8);
    if (diag1Win.Winner != Player.Nobody)
        return diag1Win;

    // check top-right to bottom-left for winner
    var diag2Win = CheckLine(2, 4, 6);
    if (diag2Win.Winner != Player.Nobody)
        return diag2Win;

    // check tie
    if (Board.All(b => b != Player.Nobody))
        return (Player.Nobody, new int[0]);

    return null;
}
```

The last place to make changes is in the `OnMakeMove` method of the view model. We need to update line that sets the `Winner` property and then we have to update the `Board` array. To update the board, we can just loop through the returned positions and add the new `IsWinner` flag to that array element:

```csharp
var possible = DetectGameOver();
if (possible != null)
{
    // there was a winner or a tie
    Winner = possible.Value.Winner;
    State = GameState.GameOver;
    CurrentPlayer = Player.Nobody;

    // add the result to the board
    foreach (var pos in possible.Value.Positions)
        Board[pos] |= Player.IsWinner;
    OnPropertyChanged(nameof(Board));
}
else
{
    // we are still going
    State = GameState.InProgress;
    CurrentPlayer = CurrentPlayer == Player.X
        ? Player.O
        : Player.X;
}
```

Again, nothing has changed visually in the game, but we are going to get to that now.

### Improving the winning visual experience

The last thing that we need to do to show a win is to update the buttons in the board. To do this, we are just going to change the color of the button's `TextColor` property using data binding and a converter - just like what we did with the `Text` property.

The first thing we need is a converter that can convert from a `Player` value to a color. We first created a new color resource, just like whe did with the `AlmostWhite` and `AlmostBlack` resources in the `App.xaml` file:

```xaml
<Color x:Key="DefaultRed">#B71C1C</Color>
```

Next, we need to create the new converter class that will use that color when a button is in the winning position:

```csharp
public class ColorConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        var player = (Player)value;

        if (player.HasFlag(Player.IsWinner))
            return App.Current.Resources["DefaultRed"];

        return App.Current.Resources["AlmostBlack"];
    }

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        throw new NotSupportedException();
    }
}
```

In this converter, we are accessing XAML resources from the code using the `Resources` property of the current `App` instance. This is one reason to use resources: we can share values in both the XAML and in the code.

We then need to add the converter to the app resources (just like we did with the `PlayerConverter`) so it can be using in data binding:

```xaml
<local:ColorConverter x:Key="ColorConverter" />
```

Finally, we can add the `TextColor` property to all the buttons in the `BoardView.xaml` file. Just like when we bound the `Text` property, we need to use the correct `Board[]` index and the `ColorConverter` converter:

```xaml
<Button TextColor="{Binding Board[0], Converter={StaticResource ColorConverter}}" />

Because the bindings aren't going to be functioning in the previewer as it will never have a pinning board, we can make use of design-time data to set the color. Again, just like we did with the design-time `Text` property value:

```xaml
<Button d:TextColor="{StaticResource DefaultRed}" />
```

If we run the game now, we can see that the color of the buttons change when there is a winner:

<p align="center">
<img width="220" src="images/11-winning-colors.gif" />
<img width="220" src="images/11-tie-colors.gif" />
</p>

[nullable-docs]: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/nullable-types
[local-functions]: https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/local-functions
[tuples]: https://docs.microsoft.com/en-us/dotnet/csharp/tuples
[code]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/11-completing-the-game
[diff]: https://github.com/mattleibow/TicTacToe-Workshops/compare/steps/10-advanced-data-binding...steps/11-completing-the-game
