To facilitate continual textbook contributions for the remainder of the project we will utilize Git branches. Branches will allow us to modularize and define changes being made to the textbook, and ultimately help us to monitor who is doing what and when.  

The textbook is now deployed live on GitHub pages using the repository's `main` branch, so we need to avoid making pull requests directly to that branch so that we can test and debug and new changes before making them publicly viewable. The way we will do that is through a new branch called `develop`. The `develop` branch is now where we will merge any changes submitted through pull requests. Once we have tested the new changes, `develop` will be merged into `main` so that the site will be updated live. 

Your forks currently sync with the `main` branch, and so will need to be switched to the `develop` branch. The easiest way to do that is to delete your current fork, and start fresh with a new fork. 

## Create a new fork
Delete your existing fork by going to **Settings** tab and scrolling to **Danger Zone**. Deleting your fork will also delete any work you've made since you submitted your last pull request.

Once your fork has been deleted, you can create a new fork of the central repository. Your new fork will now have "This branch is even with ubc-geomatics-textbook:develop." just below your tabs.

## Create a new Issue 
Create a new GitHub Issue in the central repository by using the **New/revised chapter content** template. [You can do that here](https://github.com/ubc-geomatics-textbook/geomatics-textbook/issues/new/choose).

## Clone the textbook repository
You (chapter authors) are collaborators of the textbook's GitHub repository, and so you will be able to create new branches as you see fit. 
### Pull new content

## Create a branch for your new Issue

```
git checkout develop
git checkout -b issue_number_and_description
```


## Push your new branch to GitHub

## Push new content to your branch

## Submit a pull request


