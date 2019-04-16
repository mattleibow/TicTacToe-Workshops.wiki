In this section we are going to get started with data binding. The first thing we are going to look at is creating the view model. View models are the code that the view binds to.

> You can view the [code][code] and the [diff][diff] for this step on GitHub.

## Data binding and view models

Data binding is the technique of linking properties of two objects so that changes in one property are automatically reflected in the other property.

Although there are several ways to achieve this type of linking, we are going to be making use of the MVVM, or Model-View-ViewModel, architecture.

The MVVM architecture separates the view or page from the code using bindings. These bindings are between the view and the view model. When the view makes a change, it will update the view model. When the view model makes a change, it updates the view. The model part of the MVVM is really the backing for the view model.

In most cases, the view part does not do a lot of work, it just renders the view model contents. For actions, the view just passes the event to the view model. This way, the view is free to change without breaking core functionality.

If we take a simple app that displays contacts:

 * **Model** - the device's contact manager
 * **View** - the page with a list that contains an item for each person
 * **View Model** - the class that reads the contacts and converts them into a format that the view can understand

If we take our tic-tac-toe game:

 * **Model** - the database that tracks the scores
 * **View** - the "scores" page and the "game" page
 * **View Model** - the class that reads the scores and tracks the moves to determine a win or loss

> You can [read more about data binding][db-docs] in the docs.

## Adding a view model

A view model is really just a normal class, but with a few extra features that the view or page can use to determine if something has changed.

For our game, we are going to need a few moving parts, but mostly just a single class for our view model with a couple of enumerations. This game is has three states:

```csharp
public enum GameState
{
    NotStarted,
    InProgress,
    GameOver
}
```

There are also two players, and another value for no player (or empty square):

```csharp
public enum Player
{
    Nobody,
    X,
    O
}
```

Finally, we want to have the view model with properties that the page is going to hook into:

```csharp
public class GameViewModel
{
    public ICommand MakeMoveCommand { get; }

    public Player[] Board { get; }
    public Player CurrentPlayer { get; set; }
    public Player Winner { get; set; }
    public GameState State { get; set; }
}
```

In this view model, we have one command, `MakeMoveCommand`, and four properties: `Board`, `CurrentPlayer`, `Winner` and `State`. The command uses a special type `ICommand` that the page can use to talk back to the view model.

## Property binding

Once we have our view model created, we can start adding the bindings to the view. The first thing we do is let the page know what view model to use. And, to do this, we set the `BindingContext` property of the page:

```xaml
<ContentPage>
    <ContentPage.BindingContext>
        <local:GameViewModel />
    </ContentPage.BindingContext>
</ContentPage>
```

When we do this, nothing will change just yet. This is because we have just set the context, or the source object. The next step is to create a binding from one control to one property. Let's start by binding the "current player" label's `Text` property to the view model's `CurrentPlayer` property:

```xaml
<Label Text="{Binding Path=CurrentPlayer}" />
```

Data bindings make use of markup extensions to look up the value at runtime and to listen for changes to that property. Like with all markdown extensions, we surround the value with curly braces (`{`, `}`). We then use the `Binding` markup extensions to let the XAML engine know that we want to use the `BindingContext` to find the values. Finally, we set the `Path` property to be `CurrentPlayer`, which is the name of the property on the view model.

We can make an optimization to write less XAML. Because the `Path` property is the default property, we can actually leave the property name out and just leave the view model property name:

```xaml
<Label Text="{Binding CurrentPlayer}" />
```

So, our final label will look like this in our XAML (note that we no longer have the `d:Text` design time property):

```xaml
<Label Text="{Binding CurrentPlayer}"
       Style="{StaticResource FancyFontLabelStyle}"
       FontSize="20"
       HorizontalOptions="Center" />
```

> The previewer will not show any values until we compile the code at least once.

If we run the game now, we will see that it says that the current player is "NOBODY". This is because the default value of the property is the `Nobody` enum value. We can set the first player to `X` in the view model's constructor.

```csharp
public GameViewModel()
{
    CurrentPlayer = Player.X;
}
```

If we run the game again, we can see that we now have the new value of "X".

> We can also just build the project, and then the previewer will also get updated.

<p align="center">
<img width="220" src="images/09-default-binding.png" />
<img width="220" src="images/09-first-binding.png" />
</p>

## Command binding

We can also bind things that are not values, such as commands. Commands are similar to events in that we attach some logic to a property.

Commands typically derive from `ICommand` interface or one of the `Command`/`Command<T>` classes. In our game, we want to bind all the game board buttons to this command so we can process when the player makes a move.

If we go to the `BoardView.xaml` file, we can do a similar binding, but to the `MakeMoveCommand` command on the view model. For each button in the board, add a binding to the `Command` property:

```xaml
<Button Command="{Binding MakeMoveCommand}" />
```

After this, the board view should have nine buttons, each with a binding from the `Command` property to the `MakeMoveCommand` command on the view model.

Running the game will do nothing, because we have not attached any logic to the command. This is easy to do and involves creating a new `Command` object. This command object takes a parameter that is a method or delegate that will run when the command fires.

```csharp
public GameViewModel()
{
    MakeMoveCommand = new Command(OnMakeMove);
}

private void OnMakeMove()
{
    CurrentPlayer = CurrentPlayer == Player.X
        ? Player.O
        : Player.X;
}
```

This bit of logic attaches the new `OnMakeMove` method to the `MakeMoveCommand` command, so that every time the command is fired from the board, the method will run.

> You can [read more about commands][commanding-docs] in the docs.

## Updating the page from the view model

If we run the game now, nothing happens really happens. If we look at the code, we can see we are changing the value of `CurrentPlayer`. If we attach a debugger, we can see that the method _is_ running and a breakpoint will be hit.

This is because even though the view model is changing values, the page has no way of knowing. However, this is expected because we now need to implement the `INotifyPropertyChanged` interface.

This `INotifyPropertyChanged` interface is a special interface that all pages and controls know to look for if they want to listen to updates from the view model. It requires only a single member, a `PropertyChanged` event. This event is what the page will subscribe to for updates, and this event is what we fire when the view model has changed.

```csharp
public class GameViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;
}
```

In order to send updates to the page, we need to fire the event. To do this, we convert our auto properties into full properties and fire the event.

If we have this property:

```csharp
public Player CurrentPlayer { get; set; }
```

We will need to convert it into this property:

```csharp
private Player currentPlayer;
public Player CurrentPlayer
{
    get { return currentPlayer; }
    set
    {
        currentPlayer = value;
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(CurrentPlayer)));
    }
}
```

If we run the game now, we will see that as we tap on the board, the current player changes at the bottom of the screen.

<p align="center">
<img width="220" src="images/09-basic-updates.gif" />
</p>

This would work fine for us, but we can do a little better. Instead of implementing this ourselves, we can use a type that Xamarin.Forms already provides. This type is the `BindableObject` class. It already implements the `INotifyPropertyChanged` interface and gives us a much shorter way to fire the event using a new method named `OnPropertyChanged`.

> This method is a special method that does not require us to pass the name of the property that was changed because it can figure it out automatically by looking at the name of the property it is used in.

So, if we go back and delete the interface and event and then change the view model's base type to `BindableObject`, we can update our property to:

```csharp
private Player currentPlayer;
public Player CurrentPlayer
{
    get { return currentPlayer; }
    set
    {
        currentPlayer = value;
        OnPropertyChanged();
    }
}
```

All we have to do now is add this method to the `Winner` and `State` properties. We also need to initialize the `Board` property to a new array with nine items.

In the end, we should have a nice little view model that we can use to create a cool tic-tac-toe game.

```csharp
public class GameViewModel : BindableObject
{
    private Player currentPlayer;
    private Player winner;
    private GameState state;

    public GameViewModel()
    {
        MakeMoveCommand = new Command(OnMakeMove);
        Board = new Player[9];
        CurrentPlayer = Player.X;
    }

    public ICommand MakeMoveCommand { get; }

    public Player[] Board { get; }

    public Player CurrentPlayer
    {
        get { return currentPlayer; }
        set
        {
            currentPlayer = value;
            OnPropertyChanged();
        }
    }

    public Player Winner
    {
        get { return winner; }
        set
        {
            winner = value;
            OnPropertyChanged();
        }
    }

    public GameState State
    {
        get { return state; }
        set
        {
            state = value;
            OnPropertyChanged();
        }
    }

    private void OnMakeMove()
    {
        CurrentPlayer = CurrentPlayer == Player.X
            ? Player.O
            : Player.X;
    }
}
```

[db-docs]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/data-binding
[commanding-docs]: https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/data-binding/commanding
[code]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/09-data-binding
[diff]: https://github.com/mattleibow/TicTacToe-Workshops/compare/steps/08-animations...steps/09-data-binding
