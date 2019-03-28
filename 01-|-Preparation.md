We have a quick look at creating a mobile app and hooking it up to CI/CD in
just a few seconds. This is not particularly Xamarin-specific, as it works for
all app types, but looks really cool because CI is producing a green tick
after no work at all!

### Preparing the repository

This section shows you how to create a new repository in the cloud so that CI
can do its job, for source history, and, for backups.

 1. Make sure you have an account on https://github.com/
 1. Create a new GitHub repository
 1. Clone the empty repository to disk
 1. Create a new **Mobile App (Xamarin.Forms)** solution
 1. Commit the solution to the repository and push

### Preparing App Center

This section shows you how to set up the simplest of CI that will build the
app every time you commit code to the repository.

 1. Make sure you have an account on https://appcenter.ms/
 1. Create a new organization, or use the account organization _(optional)_
 1. Create 3 new apps, for Android (Xamarin), iOS (Xamarin) and Windows (UWP)
 1. For each app, connect to the GitHub repository so it starts to build
