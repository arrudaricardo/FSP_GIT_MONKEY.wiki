## Front-end Routes
Our components are organized as follows:

* Root
* * App
* * * NavBar
* * * (Main Components)
* * * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
* * Index
* `/login`
* * SessionForm
* `/signup`
* * SessionForm
* `/:username`
* * Repositories
* `/profile`
* * UserProfile
* `/:username/:repository_name`
* * Repository
* `/:username/:repository_name/issue/:issue_title`
* * Issues
* `/repo/new`
* * RepoForm
* `/:username/:repository_name/issue/new`
* * IssueForm

