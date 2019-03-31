In this section we are going to get started with data binding. The first thing we are going to look at is creating the view model. View models are the code that the view binds to.

## Data binding and view models

Data binding is the technique of linking properties of two objects so that changes in one property are automatically reflected in the other property.

Although there are several ways to achieve this type of linking, we are going to be making use of the MVVM, or Model-View-ViewModel, architecture.

The MVVM architecture separates the view or page from the code using bindings. These bindings are between the view and the view model. When the view makes a change, it will update the view model. When the view model makes a change, it updates the view. The model part of the MVVM is really the backing for the view model.

In most cases, the view part does not do a lot of work, it just renders the view model contents. For actions, the view just passes the event to the view model. This way, the view is free to change without breaking core functionality.

If we take a simple app that displays contacts:

 * **Model** - the device's contact manager
 * **View** - the page with a list for each person
 * **View Model** - the class that reads the contacts and converts them into a format that the view can understand

If we take our tic-tac-toe game:

 * **Model** - the database that tracks the scores
 * **View** - the "scores" page and the "game" page
 * **View Model** - the class that reads the scores and tracks the moves to determine a win or loss

> You can [read more about data binding](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/data-binding) in the docs.

## Adding a view model

A view model is really just a normal class, but with a few extra features that the view or page can use to determine if something has changed.

For our game, we are going to need a few moving parts

> TODO
