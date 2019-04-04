In this section we will put the finishing touches in the game. This involves making some adjustments to enable the view model to detect when the game is over and show a winner. In addition, we will make a few tweaks to make the experience a little better.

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

> You can [read more about nullable types](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/nullable-types) in the docs.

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

> Because this method is so small and is very specific, we could make this a nested or local method. It will also keep the main API surface clean. You can read [more about local methods](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/local-functions) in the docs.

The first real check we do is for the vertical lines, of which there are really three. So, we create a loop:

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

So, the first thing to do is to add a new state to the game. The "not started yet" state. This is as simple as adding a new enum value to `GameState` as the new default:

```enum
public enum GameState
{
    NotStarted,
    InProgress,
    GameOver
}
```

Next, we must make sure to update the logic in the `OnMakeMove` method of the view model. What we want to do now is if the game is not over, then we should mark it is in progress. This means that until the player makes the first move, the game is not started. As soon as a move is made, then we transition to an in progress game. And, when we detect an endgame, we move to the game over state:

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

The first ting we need is the view model from the page. We know that we set the `BindingContext` of the page in the XAML:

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
