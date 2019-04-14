We have a quick look at creating a mobile app and hooking it up to CI/CD in just a few seconds. This is not particularly Xamarin-specific, as it works for all app types, but looks really cool because CI is producing a green tick after no work at all!

> You can view the [code][code] for this step on GitHub.

## Preparing the repository

Before we start any project, we need to create a new repository in the cloud so that CI can do its job, for source history, and, for backups.

 1. Make sure you have an account on [GitHub][github]
 1. Create a new GitHub repository
 1. Clone the empty repository to disk
 1. Create a new **Mobile App (Xamarin.Forms)** solution (or [use the blank app][blank])
 1. Commit the solution to the repository and push

## Preparing App Center

Once we have the repository, we can set up the CI that will build the app every time you commit code to the repository. We will also get App Center to create a testing build that we can use to share with our users and testers.

 1. Make sure you have an account on [App Center][appcenter]
 1. Create a new organization, or use the account organization _(optional)_
 1. Create 3 new apps, for Android (Xamarin), iOS (Xamarin) and Windows (UWP)
 1. For each app, connect to the GitHub repository so it starts to build

> You can [read more about app distribution][dist-docs] in the docs.

### Android

<p align="center">
<img src="images/01-setup-builds-android.gif" />
</p>

### iOS

<p align="center">
<img src="images/01-setup-builds-ios.gif" />
</p>

### UWP

<p align="center">
<img src="images/01-setup-builds-uwp.gif" />
</p>

[github]: https://github.com/
[blank]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/01-preparation
[appcenter]: https://appcenter.ms/
[dist-docs]: https://docs.microsoft.com/en-us/appcenter/distribution
[code]: https://github.com/mattleibow/TicTacToe-Workshops/tree/steps/01-preparation
